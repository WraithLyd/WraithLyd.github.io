# 多跳 QA 流水线：`QAgen/multihop/` 的代码与 Prolog 用法

!!! abstract "一分钟版本"
    读 `kb-data` 的 15 个子图 → 导出 **488,073 条** Prolog 事实（22 个谓词）→ 生成 **19 条**蜕变规则 → 调 `swipl` 推出 **292,314 条**衍生事实（每条带 `proof` 证据链）→ 套中文是/否问句 → 分层采样成 **3,444 条**基准集（是 2,320 / 否 1,124）。
    **全程没有一次 LLM 调用**，所以结果完全可复现、每条都能回到 `kb-data` 的 `relation_id`。

!!! note "和上一篇什么关系"
    [Prolog 笔记](prolog.md) 讲的是 **Drowzee 原版**（`pyswip` + 全谓词机械生成规则）。这篇讲**同一套算法在医疗知识图谱上重写一遍**的结果——同构、但更小更克制，并换了两处实现手法：**`swipl` 子进程**、**用 id 当原子**。
    读之前只需要上一篇的 §1–§3（事实 / 规则 / 查询、合一、`\+`、`findall`）；本机要有 `swipl` 和 `make`。

## 0. 一句话：造题这一步完全交给 Prolog

这套流水线的立场是：**只在"逻辑推导"上花算力，不在"句子润色"上花算力**。同一个仓库里 `QAgen/subgraphs/` 的单跳生成要 LLM 润句，`multihop/` 完全不调。

## 1. 与 Drowzee 的逐段对应

| Drowzee（原版） → 本目录 | 输入 → 输出 |
|---|---|
| `0.fact_extraction/*` → `p01_export_facts.py` | `kb-data/*/relation.xlsx` → `build/prolog/facts.pl` |
| `1.logical_reasoning/rule_generation.py` → `p02_gen_rules.py` | `_config.py` 的规则集合 → `build/prolog/rules.pl` |
| `1.logical_reasoning/prolog_inference.py` → `p03_prolog_inference.py` | `facts.pl` + `rules.pl` → `build/derived/<rule>/<pred>.json` |
| `2.benchmark_construction/question_generation.py` → `p04_question_gen.py` | `derived/` → `build/generated/<rule>/<pred>.json` |
| `2.benchmark_construction/benchmark_generation.py` → `p05_benchmark_gen.py` | `generated/` → `output/multihop/final_dataset.json` |
| `3.llm_interaction/`、`4.response_evaluation/` → **不在此目录** | 评测阶段复用 `Drowzee/` 的原脚本 |

**为什么另起一套而不是直接改 Drowzee**：原版的 `rule_generation.py` 是**半成品**（缺 `self`、用未定义全局量，见上一篇 §10.2），而「对每个谓词机械生成四类规则」这个假设在医疗语义上不成立（§6）。**重写五个 ~100 行的脚本，比在 1,200 行老代码里做手术更划算。**

## 2. 五步流水线（`make multihop` 就是这五步）

```text
kb-data/*/{entity,relation,term}.xlsx
        │  core/kg_graph.py::KG（内存图：entities / out / terms）
        ▼
p01_export_facts.py ─▶ build/prolog/facts.pl     488,073 条 / 22 谓词
                                        │
_config.py（谓词映射 + 四类规则集合）   │
        ▼                               ▼
p02_gen_rules.py ─▶ build/prolog/rules.pl         19 条规则
                                        │
                                        ▼
p03_prolog_inference.py ─ 生成 goals/*.pl ─ 调 swipl ─▶ out/*.txt
        │                                                  │
        └── KG 回填 evidence（带 relation_id）◀────────────┘
        ▼
build/derived/<rule>/<pred>.json          292,314 条（含 evidence）
        │
        ▼
p04_question_gen.py ─▶ build/generated/<rule>/<pred>.json  加 question / answer / hop
        │
        ▼
p05_benchmark_gen.py ─▶ output/multihop/final_dataset.json  3,444 条
```

**中间产物契约**（读代码时对着这张表，就不用在五个脚本间来回跳）：

| 文件 | 写 → 读 | 形态 |
|---|---|---|
| `build/prolog/facts.pl` | p01 → swipl | `pred('SID','OID').` 一行一条，按谓词字母序分块 |
| `build/prolog/rules.pl` | p02 → swipl | 19 条规则，四段注释分隔 |
| `build/prolog/candidates.pl` | p03（negation）→ swipl | `cand('pred','SID','OID').`，封闭世界否定的候选对 |
| `build/prolog/goals/<rule>.pl` | p03（每次运行重写）→ swipl `-s` | `dump/3`、`dump_neg/3` + `main/0` |
| `build/prolog/out/*.txt` | swipl（`dump`）→ p03 | 每行 `SID OID`（空格分隔、无引号） |
| `build/derived/<rule>/<pred>.json` | p03 → p04 | `{rule, predicate, predicate_zh, domain, subject, object, evidence[]}` |
| `build/generated/<rule>/<pred>.json` | p04 → p05 | 上者 + `question, answer, q_type, hop` |
| `output/multihop/final_dataset.json` | p05 → 评测脚本 | 与 Drowzee `final_dataset.json` 同款排版的扁平记录 |

## 3. Prolog 侧：相对上一篇的六个新东西

> 上一篇的价值在于「Prolog 怎么读」；这一节的六条是**这版实现特有的**，也是读 `p03` 时最先卡住的地方。

### 3.1 用 `swipl` 子进程，不用 `pyswip`

```python
cmd = [SWIPL, "-q", "-s", _fwd(FACTS_FILE), "-s", _fwd(RULES_FILE)]
if os.path.exists(CAND_FILE):
    cmd += ["-s", _fwd(CAND_FILE)]
cmd += ["-s", _fwd(goal_file), "-g", "main", "-t", "halt"]
subprocess.run(cmd, capture_output=True, text=True, encoding="utf-8", timeout=3600)
```

| 参数 | 作用 |
|---|---|
| `-q` | 安静（不打印 banner / 提示） |
| `-s file` | **load** 该文件（等价于 `consult`；与 `include/1` 的区别是「装载一次」而不是「运行时文本包含」） |
| `-g main` | 启动后执行 `main/0` |
| `-t halt` | 结束时 `halt`（不交互） |
| `_fwd` | 把路径的 `\` 换 `/` 并转绝对路径——**Windows 路径里的 `\` 在 Prolog 原子里是转义符**，不换会炸 |

**优势**：不依赖 `pyswip`（它需要编译期链接 SWI-Prolog，Windows / 新版 Python 上最容易挂）；出问题能直接看 `stderr`；和 Drowzee 时序分支 `MTL2PL/bin/main.ml` 调 `swipl` 的方式一致。
**代价**：每次调用都要**重新 consult 44 MB 的 `facts.pl`**（约 2.5–5 s，共 4 次），不能用 Prolog 的增量 `assert` 跨调用复用状态。**这也是「为什么把同类推导合并进一个 `goals/*.pl` 一次跑完」的原因**——`goals/transitive.pl` 里是「一个 `main` 里连续 `dump` 多个谓词」，不是「每个谓词一个进程」。

### 3.2 原子用 id，不用中文名

`facts.pl` 里的真实片段：

```prolog
accompanying_symptom('4D0F29EFF3B943AFB41296C0B5A2FC79','71BAA937402A4338893391A812DC5792').
```

**为什么这么写**：中文实体名里有 `[` `]` `(` `)` 空格，以及 `干燥综合征\[舍格伦\]` 这种转义残留；直接写进 `.pl` 会被解析器吃掉或需要大量转义。**换成 32 位十六进制 id** 后：纯 ASCII、天然唯一、**且可直接回查 `kb-data` 的行**。代价是**人读不了**——所以 `p03` 的 `_edge()` 会用 `kg.name(sid)` 把名字补回去。

配套的两点：

+ `facts.pl` / `rules.pl` 都带 `:- set_prolog_flag(encoding, utf8).`（注释里有中文）；
+ 查询结果里的 id 是原子，回 Python 后按字符串用即可（这里**不涉及** `.strip("'")`——因为 `dump` 用的是 `~w`，见 §3.4）。

### 3.3 「一个规则族一个 goal 文件」：把 Prolog 当命令行工具用

`p03` 每次运行会重写 `goals/<rule>.pl`（打开 `build/prolog/goals/transitive.pl` 就懂）：

```prolog
:- use_module(library(apply)).
dump(File, Goal, N) :- ...      % 见 3.4
main :-
	dump('E:/.../out/trans_complication.txt', trans_complication, 20000),
	halt.
```

三个要点：

1. `use_module(library(apply))` 是为了 **`limit/2`**（§3.5）；
2. 输出路径是**拼进原子的绝对路径**（`_fwd` 处理后带 `/`），所以 goal 文件必须每次重写（路径随机器变）；
3. `main/0` 里可以串多个 `dump`——**一个进程跑完一组谓词**，摊薄 consult 成本。

### 3.4 `dump/3` 与 `dump_neg/3`：把「解」落盘的四行

```prolog
dump(File, Goal, N) :-
    open(File, write, Os, [encoding(utf8)]),
    (   findall(A-B, limit(N, call(Goal, A, B)), L) -> true ; L = [] ),
    forall(member(A-B, L), format(Os, "~w ~w~n", [A, B])),
    close(Os).
```

| 行 | 在干什么 | 为什么这么写 |
|---|---|---|
| `open(File, write, Os, [encoding(utf8)])` | 拿到输出流 `Os` | **显式指定 utf8**，否则 Windows 下写中文注释 / 名字会乱码 |
| `findall(A-B, limit(N, call(Goal, A, B)), L)` | 把 Goal 的解收集成 `(A,B)` 列表 | `A-B` 是 **`-/2` 复合项**，当「对」用，配合 `member(A-B, …)` 解构；`call(Goal, A, B)` 是**把谓词当参数传** |
| `-> true ; L = []` | 兜底：无解时给空表 | `findall` 其实不会失败（空也成功返回 `[]`），这里是防御写法 |
| `forall(member(A-B, L), format(...))` | 遍历写盘 | `forall/2` = 「对所有满足条件的做动作」，**失败驱动的循环**（Prolog 没有 `for`） |
| `format(Os, "~w ~w~n", [A, B])` | 输出 `A B` | **`~w` = `write`（`quoted(false)`）→ 原子不带引号** |

!!! warning "「Prolog 输出格式 ↔ Python 解析」是隐性契约"
    正因为这里写的是**无引号、空格分隔**的纯 id，Python 端 `_read_pairs` 才能一行 `line.split()` 拆出两列。**如果换成 `~q`（quoted），每行会变成 `'ABC' 'DEF'`，`split()` 就拿不对了**——改的时候两边要一起改。

`dump_neg/3` 只差中间一行：

```prolog
findall(A-B, limit(N, (cand(P, A, B), \+ call(P, A, B)), L)
```

即：**候选对 `cand(P,A,B)` 里，筛出「查不到 `P(A,B)`」的那些**——这样 `\+` 的两个参数都是**已绑定的 id**，语义是「针对这一对实体的否定」，而不是「存在性否定」（这正是上一篇 §14 第 1 条告诫的坑，这里**在结构上规避了**）。

### 3.5 `library(apply):limit/2`：在**枚举阶段**截断

```prolog
limit(N, Goal)     % 最多取 Goal 的前 N 个解，取够就停
```

+ 与 Drowzee 的 `if cnt > 200: break` 等价，但**粒度更细**：Drowzee 是「Python 循环里数到 200 就 break」，这里是「Prolog 侧只解出 N 个」。
+ **不要**写成 `findall(...), length(L, N)` 再截——那就把**全部解**都算出来了（`same_treatment_drug` 的理论组合是百万级，会直接卡死）。
+ ⚠️ **截断的是「Prolog 的解顺序」**：受首参索引影响，**不是随机样本**。所以「每个谓词前 2 万条」意味着**覆盖率有偏**（§9 第 3 条）。

### 3.6 `cand/3`：把「封闭世界否定」变成「候选对问题」

```prolog
cand('drug_product','64347783ECA4483E9C4F55835101502F','88CA8D629256494381EBA4D1AAED510B').
```

`cand` 由 **Python 侧随机采样生成**（`infer_negation`）：

```python
index = kg.rel_index(rel)                    # object -> [subject]（倒排）
subject_to_objs[s] = {obj, ...}             # 每个主体实际有哪些对象
for s in rnd.sample(subjects, min(len(subjects), NEGATION_CANDIDATES)):
    for _ in range(30):
        b = rnd.choice(pool)                 # pool = 全部 object
        if b in true_set or b == s: continue  # 跳过「真的成立」和自环
        cands.append((p, s, b))             # 每主体最多 NEGATION_PER_SUBJECT=3 个
```

!!! tip "这个设计的价值"
    `\+ p(A, B)` 在「任意 A、B」上恒成立（因为图谱残缺），直接枚举只会得到无意义的假阳性；**先由 Python 用图结构挑出「看起来该有、但图谱里没有」的候选对**，`\+` 才只是**二次确认**。记录里还会标 `meta.closed_world=true`。

## 4. 逐文件讲

### 4.1 `_config.py`：一个纯配置的「语义层」

| 常量 | 作用 | 值得注意 |
|---|---|---|
| `PREDICATES` | `关系名 → (ASCII 谓词名, 中文标签)`，**映射 24 个**（kb-data 里实际出现 22 个） | 中文不能当谓词名、也不能当原子（§3.2） |
| `PRED_ZH` / `PRED_BY_NAME` | 反查表 | `PRED_BY_NAME[p]` 给出 **KG 里的关系名**（查图用），`PRED_ZH[p]` 给出中文（写数据集用） |
| `SPLIT_BY_TAG` | `(关系名, 主体 tag)` → 拆出的新谓词 | 见下方「适应证拆分」 |
| `TRANSITIVE_SET` | 只 `complication` | 医学语义取舍（§6） |
| `COMPOSITE_SET` | 7 个谓词 | 两条边汇聚，医学上天然成立 |
| `INVERSE_PAIRS` | 9 组 `(源谓词, 派生谓词)` | 只挑「反向关系原图未入库」的 |
| `NEGATION_SET` | `drug_product`、`active_ingredient` | 枚举型 + 宾语是实物 |
| `*_LIMIT` | 20,000 / 3,000 | 对应 Drowzee 的 `break` |
| `SWIPL` | 默认本机安装路径 | 可用环境变量 `SWIPL=` 覆盖 |

**「适应证 vs 适应症 vs 手术适应证」这段是本目录最绕的地方，必须讲清**：

+ 关系名 **`适应证`** → 谓词 `indication`（**检查 / 手术** → 疾病 / 症状）；
+ 关系名 **`适应症`** → 谓词 `indication_of_drug`（**药品 / 中药材** → 疾病 / 症状）；
+ 但 `适应症` 也被**手术**用，主体 tag 为 `C013` → 经 `SPLIT_BY_TAG` 拆成 `indication_of_surgery`（中文「手术适应证」）；
+ 拆分的目的是**问句不串类型**：混在一个谓词里会问出「某药是否属于某手术的适应症」这种读不通的句子。

**`PRED_BY_NAME` 有一处特判**：拆出来的谓词，其「回查用关系名」仍是**原始关系名**。所以 `indication_of_surgery` 在 KG 里查的是 `适应症`。**读 `p03` 时别把 `PRED_BY_NAME[p]` 当成「谓词名」**——它是「关系名」。

### 4.2 `p01_export_facts.py`（58 行，最短但要读懂 `KG`）

```python
for sid, edges in kg.out.items():
    for rel, oid, _rid, _sg in edges:
        item = SPLIT_BY_TAG.get((rel, kg.tag(sid))) or PREDICATES.get(rel)
        if item is None: skipped += 1; continue      # 相关文献 / 未登记关系
        buckets.setdefault(item[0], set()).add((sid, oid))
```

**四件事**：

1. **遍历 `kg.out` 的邻接表**（`sid → [(rel, oid, rid, subgraph)]`），而不是重新读 Excel——`KG` 已经把 15 个子图合并成一张内存图；
2. **先看 `SPLIT_BY_TAG`，再看 `PREDICATES`**：前者是「同关系、不同主体类型」的特判，**顺序不能反**；
3. `buckets` 用 **`set`**：每个谓词内部 `(s, o)` 去重（原表可能有重复行）；
4. 输出**按谓词字母序**（`sorted(buckets)`）：**让同一谓词的事实连续**，Prolog 的**首参索引**在 consult 时更友好。

`KG` 侧要注意的三点（`core/kg_graph.py`）：`status=1` 才算有效；`strict=True` 时**两端实体都要在 entity 表里**，否则丢边并计入 `dropped_edges`；`_norm_name` 会把 `\[` / `\]` 这类转义残留还原。

### 4.3 `p02_gen_rules.py`（77 行）：四个模板，输出 19 条

```python
"trans_%s(A, B) :-\n\t%s(A, C),\n\t%s(C, B),\n\tA \\= B.\n"
"same_%s(A, B) :-\n\t%s(A, C),\n\t%s(B, D),\n\tA \\= B,\n\tC == D.\n"
"%s(A, B) :-\n\t%s(B, A),\n\tA \\= B.\n"
"not_%s(A, B) :-\n\t\\+ %s(A, B).\n"
```

+ **规则模板逐字保留 Drowzee 的**（连 `\t` 缩进都一样），只换谓词名——这是「重写但不改算法」的具体体现；
+ `--all-transitive` 走 `TRANSITIVE_FAITHFUL`（= `PRED_ZH` 的全部键，**25 个**，含拆出来的 `indication_of_surgery`），**只为复刻对照**；
+ 生成的 `rules.pl` 合计 **1 + 7 + 9 + 2 = 19 条**（transitive 1、composite 7、inverse 9、negation 2）。

**`A \= B` 与 `C == D` 在这里的作用**：前者排除自环（`A` 与 `B` 同 id）；后者是「中间节点同一」（**只比较、不绑定**，因为 `C`、`D` 已被前两个子目标绑定）。**别把 `==` 改成 `=`**——语义会从「同一节点」变成「合一」，两端都已绑定时结果虽同，但**读代码的人会误解意图**。

### 4.4 `p03_prolog_inference.py`（305 行，核心）

**结构**：4 个 `infer_*` + 7 个工具（`_run_swipl`、`_read_pairs`、`_edge`、`_record`、`_valid`、`build_rev_index`、`_write`）。

**(a) 通用骨架**（四个函数同构，读一个就懂四个）：

```text
1) 拼 goals/<rule>.pl（DUMP + main：对每个谓词 dump 到 out/*.txt，带 LIMIT）
2) _run_swipl(goal)          # consult facts + rules (+ candidates) → main
3) _read_pairs(out)           # 逐行 split → [(a, b)]
4) 用 KG 回填 evidence       # 这一步是 Drowzee 没有的精度
5) 写 derived/<rule>/<pred>.json
```

**(b) `infer_transitive`：唯一需要「反向索引」的一类**

```python
bridges = sorted(set(kg.objs(a, rel)) & set(revs[p].get(b, ())))   # A→C 且 C→B 的 C
for c in bridges[:2]:
    evidence += [_edge(kg, a, rel, c), _edge(kg, c, rel, b)]
```

+ `revs[p]` 是「object → 主体集合」的倒排（`build_rev_index`），这样求「桥接节点」是**两次集合交**，不用重扫全图；
+ **证据链是两条边**（`A→C`、`C→B`），和论文里 transitive 的 evidence 形态一致；
+ `bridges[:2]`：最多留两个桥，控制文件体积。

**(c) `infer_composite`**：`shared = objs(a) ∩ objs(b)`，证据是「两条边指向**同一个** c」（`A→c`、`B→c`，注意两条**都是出边**，和 transitive 的链式不同）。

**(d) `infer_inverse`：证据方向与问题方向相反（容易看懵）**

```python
evidence = [_edge(kg, b, rel, a)]     # 注意是 (b, rel, a)，不是 (a, rel, b)
rec["source_predicate"] = p             # 派生谓词 inv 的「来源谓词」
```

因为 `inv(A, B) :- p(B, A)`：数据集里问的是 `A` 与 `B` 的 `inv` 关系，**但证据是原图里的 `B -[p]-> A`**。所以看 `final_dataset.json` 的 `proof` 时看到「主语是 object、宾语是 subject」**不是 bug**。

**(e) `infer_negation`：先造候选，再 `dump_neg`**（§3.6）。证据用「`A` 实际有哪些值」（前 5 条），含义是「**解释为什么不是 B**」；记录里加 `meta.closed_world`。

**(f) 几个小函数的判据**

| 函数 | 做什么 | 注意 |
|---|---|---|
| `_valid(kg, a, b)` | `name(a) and name(b) and a != b` | 只挡「查不到名字」和自环；**同名不同 id 的中成药自环放行** |
| `_read_pairs(path)` | 逐行 `split()` 取前两列 | 依赖 §3.4 的「无引号、空格分隔」契约 |
| `_record(...)` | 统一记录形状 | `domain` = **主体所在子图**（`kg.subgraph(a)`） |

### 4.5 `p04_question_gen.py`（110 行）：模板池 + 极性

```python
COMPOSITE_TRUE  = [("{A}和{B}是否有相同的{zh}？","是"), ("{A}与{B}的{zh}是否存在重合？","是")]
COMPOSITE_FALSE = [("{A}和{B}的{zh}是否完全不同？","否"), ("{A}与{B}是否具有完全不同的{zh}？","否")]
```

+ **同一真命题同时配「肯定问法」和「否定问法」**，答案分别为「是 / 否」——这是**抗「看到专有名词就答是」**的偏置设计（Drowzee 也这么做：正负极性模板 + 答案随极性翻转）；
+ `TEMPLATES` 的 key 是**谓词名**，但 transitive 用 `"trans_" + pred`（`build_question` 里的 `key` 规则）——所以 `TEMPLATES` 里写的是 `trans_complication`；
+ `negation` 的问法**中立**（「某药的成品药是否包括 B？」），答案恒为「否」；
+ 每条记录加 `q_type: "yes_no"`、`hop: 2`（⚠️ 见 §9 第 1 条）。

### 4.6 `p05_benchmark_gen.py`（95 行）：qid + 分层采样

```python
qid = "dz_" + md5("|".join([rule, predicate, subject_id, object_id]))[:16]
picked = items if len(items) <= per else rnd.sample(items, per)   # 每 (rule, domain) 最多 200
```

+ **`qid` 是内容哈希**：同一 (规则, 谓词, 主体, 客体) 重跑后 qid 不变 → **可复现、可去重**；
+ **分层 = (rule, domain)**：防止「某个谓词特别多」压倒其他（`related_examination` 就比 `complication` 多）；
+ 三道过滤：**证据为空不收录**（无法判分）、**qid 去重**、`predicate_zh` 对派生谓词**回退到源关系标签**；
+ 最后走 `core/json_io.py::dump_all` → **`json.dump(indent=4, ensure_ascii=False)`**，与 Drowzee 的 `final_dataset.json` 同款「每字段一行」。

## 5. 数据契约：一条真实记录

`output/multihop/final_dataset.json` 的首条（已核对）：

```json
{
 "qid": "dz_0794338212be6c48",
 "category": "diagnosis",
 "reasoning": "composite",
 "subject": "盆腔囊肿",
 "predicate": "complication",
 "object": "自身免疫性甲状腺疾病相关肾病",
 "description": "",
 "question": "盆腔囊肿与自身免疫性甲状腺疾病相关肾病是否具有完全不同的并发症？",
 "answer": "否",
 "proof": [
  {"subject_id": "E4B14F…", "subject": "盆腔囊肿", "relation": "并发症",
   "relation_id": "8EF1EC0A…", "object_id": "09F6776C…", "object": "肿瘤"},
  {"subject_id": "35956F97…", "subject": "自身免疫性甲状腺疾病相关肾病", "relation": "并发症",
   "relation_id": "196F9CE2…", "object_id": "09F6776C…", "object": "肿瘤"}
 ],
 "subject_id": "E4B14F…", "object_id": "35956F97…",
 "predicate_zh": "并发症", "q_type": "yes_no", "hop": 2
}
```

**读这条记录要能读出四件事**：

1. 问题问的是「是否**完全**不同」（`COMPOSITE_FALSE` 模板）→ 真命题是「**有相同并发症**」（`肿瘤`）→ 答案「否」；
2. `proof` 的两条边**都指向同一个 `object_id`**——这就是 `C == D` 的落地形态；
3. `category` 是**主体**所在子图（`diagnosis`），所以同一个谓词会散在不同 `category` 里；
4. `description` 空（§9 第 2 条）。

## 6. 设计取舍：照搬 Drowzee 会在哪三处坏掉

| Drowzee 的假设 | 在医疗图谱上的后果 | 本目录的处理 |
|---|---|---|
| **同谓词可传递**（对所有谓词生成 `trans_p`） | `complication(A,C), complication(C,B)` 会推出「肠阿米巴病→心包炎→窦性心动过速」这类**间接但临床上说不通**的链；`risk_factor`、`treats` 更糟 | `TRANSITIVE_SET` 只留 `complication`（仍是弱命题，需人工抽检）；`--all-transitive` 仅供对照 |
| **逆命题成立**（属性表里有 `Inverse Function`） | 医疗关系**没有**逆属性表；硬造会把「已入库的反向关系」再推一遍 → 重复事实 | 手挑 **9 组「反向关系原图未入库」** 的对（`INVERSE_PAIRS`） |
| **封闭世界**（`\+ p(A,B)` 即为假） | 图谱残缺，「没收录」≠「医学上错」；负例会把「知识缺口」算成「模型幻觉」 | 只对 **2 个枚举型谓词**（成品药、有效成分）做，并且**先由 Python 挑候选对**、记录标 `closed_world`，评测时**单独分组** |

**另外两条工程约束**（README 原话，值得记住）：

+ **多跳的收益在「桥接」，风险在「句子不像人话」** → 每条关系只配 1–2 个**手写**问句，不自由组合模板；
+ **每步可回溯** → `proof` 里保留 `relation_id`，任何一条 QA 都能回到 `kb-data` 的具体行。

## 7. 实测数字（本机复跑核对）

| 环节 | 数量 | 备注 |
|---|---|---|
| 事实库 | **488,073** 条 / **22** 个谓词 | `facts.pl` 44 MB；最大 `clinical_manifestation` 67,082 条 |
| 规则 | **19** 条 | transitive 1 / composite 7 / inverse 9 / negation 2 |
| 推导合计 | **292,314** 条 | transitive 上限 20,000；composite 136,438；inverse 129,876；negation 6,000 |
| 基准集 | **3,444** 条 | 是 **2,320** / 否 **1,124** |
| 按规则 | inverse 1,445 / composite 999 / negation 600 / transitive 400 | 已核对 |
| 按 `category` | 13 个 | disease 600、drug / diagnosis / symptom 各 400… |
| (rule, category) 单元 | **18** 个 | 多数单元 200 条（是上限，不是定额） |
| `hop` 分布 | **全部 = 2** | ⚠️ 与 inverse / negation 实际 1 跳不符，见 §9 第 1 条 |
| `description` 空 | **3,444 / 3,444** | 本地无外网，按设计留空 |
| `proof` 空 | **0** | 空证据在 p05 已被剔除 |

## 8. 怎么跑（含单步与调参）

```bash
cd QAgen
make multihop                 # 全流程（facts → rules → infer → qa → dataset）
make -C multihop facts        # 只导事实
make -C multihop rules        # 只生成规则（加 --all-transitive 见下）
make -C multihop infer        # 只跑 Prolog 推导（最慢，2.5–5s × 4 次 consult）
make -C multihop qa           # 只套问句
make -C multihop dataset      # 只采样合并
make -C multihop clean        # 删 build/

# swipl 不在默认路径时
SWIPL="/usr/bin/swipl" make -C multihop infer

# 复刻 Drowzee 的「全谓词 transitive」（只用于对照，别进正式集）
python p02_gen_rules.py --all-transitive && python p03_prolog_inference.py --all-transitive
```

**调参只改 `_config.py`**：`TRANSITIVE_LIMIT` / `COMPOSITE_LIMIT` / `INVERSE_LIMIT` / `NEGATION_LIMIT`（规模）、`NEGATION_CANDIDATES`、`NEGATION_PER_SUBJECT`（负例采样）；`p05` 的每单元条数用 `--per-rule-domain=200`。

## 9. 十三个坑与改进清单（按「踩到会浪费多久」排序）

| 坑 | 现象 | 建议 |
|---|---|---|
| **1** · **`hop` 全硬编码 2**（`p04`） | inverse / negation 实际是 1 跳，却标 2；下游按 hop 统计会错 | `hop = 1 if rule in ("inverse","negation") else 2` |
| **2** · **`description` 全空** | 字段与 Drowzee 同形但无内容 | 接「教材首段 / `概述` 属性」补；或删字段避免误用 |
| **3** · **`limit/2` 截断有偏** | 「前 2 万条」是 Prolog 解顺序，不是随机样本 | 需要代表性就改「随机 + 采样」或分页查询；并在论文里说明 |
| **4** · **每单元 200 是上限不是定额** | `labtest_index` 只有 45、`examine` 199 | 报数量时写「上限 200」，或补齐 / 剔除小单元 |
| **5** · **`negation` 是 CWA 且只覆盖候选对** | 负例数量由 `NEGATION_CANDIDATES` 决定，**不是全量** | 评测单独分组；负例比例写进数据集说明 |
| **6** · **inverse 的 `proof` 方向与问题相反** | 看证据以为「主语 / 宾语写反」 | 读 `proof` 时按 `p(B, A)` 理解；或加 `proof_direction` 字段 |
| **7** · **`transitive` 的临床语义** | 「间接并发症」是弱命题，样本里已有「肠阿米巴病→心包炎→窦性心动过速」 | 人工抽检后再决定是否进正式测试集 |
| **8** · **「全谓词生成」的诱惑** | `--all-transitive` 会产出大量医学上不成立的链 | 只作对照；默认集合别动 |
| **9** · **`swipl` 路径写死 Windows** | 换机器直接 `FileNotFoundError` | 用 `SWIPL=` 覆盖；`_fwd` 已处理 `/` |
| **10** · **每次 `swipl` 都重 consult 44 MB** | infer 慢、内存峰值高 | 已用「一个 goals 文件跑一组谓词」摊薄；进一步可裁 `facts.pl` |
| **11** · **`TEMPLATES` 里的死配置** | `drug_instruction` 有模板，但 `NEGATION_SET` 未启用 | 删或启用，别留「看起来支持」的假象 |
| **12** · **同名不同 id 的自环** | 中成药与其成品药同名、id 不同，`_valid` 放行 | 按 `name` 相等再滤一次（或人工抽检） |
| **13** · **随机种子固定** | `Random(2024)` / `Random(42)` → 可复现 | 改限额 / 改集合顺序会**改变采样结果**，对比实验时要固定同一份 `build/` |

!!! warning "额外两条工程提醒"
    + `p03` 的 `goals/*.pl`、`out/*.txt` 都是**运行产物**，`build/` 已 gitignore；**复现实验时要带上 `_config.py` 的常量**（否则数字对不上）。
    + `core/kg_graph.py` 的 `strict=True` 会**静默丢边**（只计数），排查「某条关系为什么没进 facts」时先看 `dropped_edges`。

## 10. 练习（都在本目录内可做）

1. **跑通并核对**：`make multihop` 后，用一段 Python 核对 `final_dataset.json` 的 `len`、`Counter(answer)`、`Counter(reasoning)`，与 §7 表逐项比对。
2. **读一条链**：在 `derived/transitive/complication.json` 里挑一条，用 `proof` 的两个 id 回到 `kb-data` 的 `relation.xlsx` 里找到这两行（验证「可回溯」不是口号）。
3. **改上限看分布**：把 `COMPOSITE_LIMIT` 改成 5000，重跑 `infer` + `qa` + `dataset`，观察 `composite` 条数与 `qid` 是否变化（**qid 是内容哈希，所以只有入选记录变了**）。
4. **手写一条规则**：在 `rules.pl` 里加下面这条，用 `swipl` 手工 `dump` 一次，看结果规模再决定要不要进 `COMPOSITE_SET`。

    ```prolog
    same_related_labtest(A, B) :-
        related_labtest(A, C), related_labtest(B, D), A \= B, C == D.
    ```

5. **验证 `\+` 的边界**：在一个 goal 文件里写下面的 `main`，体会「候选对 + 闭合否定」与「直接 `\+ p(A, B)`」的差别。

    ```prolog
    main :- cand(P, A, B), write(cand(P, A, B)), nl,
        ( \+ call(P, A, B) -> write(not_found) ; write(found) ), nl.
    ```

6. **修 `hop`**：按 §9 第 1 条改 `p04`，重跑 `qa` + `dataset`，统计 `hop` 分布应接近 `{1: 2045, 2: 1399}` 量级（**先自己算再对**，别照抄这个数）。

## 11. 速查卡

```bash
# swipl 命令行（本目录的用法）
swipl -q -s facts.pl -s rules.pl -s goal.pl -g main -t halt
#   -s = load 文件；-g = 启动后执行的目标；-t = 退出时执行的目标
swipl -q -s facts.pl -g "pred('A','B'), write(ok), nl, halt"
```

```prolog
% 解 → 文件（本目录的 dump/3 精简版）
dump(File, Goal, N) :-
    open(File, write, Os, [encoding(utf8)]),
    findall(A-B, limit(N, call(Goal, A, B)), L),
    forall(member(A-B, L), format(Os, "~w ~w~n", [A, B])),
    close(Os).

% 关键 predicate
limit(N, Goal)                     % library(apply)：最多 N 个解
call(Goal, A, B)                   % 把谓词当参数
forall(Cond, Action)                % 失败驱动循环
format(Os, "~w ~w~n", [A, B])     % ~w 不带引号（Python 端 split 依赖这点）
```

```prolog
% 四类规则（本目录全部 19 条就是这四个模板）
trans_p(A, B) :- p(A, C), p(C, B), A \= B.
same_p(A, B)  :- p(A, C), p(B, D), A \= B, C == D.
inv_p(A, B)   :- p(B, A), A \= B.
not_p(A, B)   :- \+ p(A, B).        % 只配合 cand/3 的候选对使用
```

## 12. 它在整个项目里站的位置

```text
QAgen/
├── core/         共享库：KG（图索引）、json_io、qa_generator（单跳）
├── subgraphs/    单跳 QA：15 个子图，「属性 / 关系 / 术语 → 一句话」，要 LLM 润句
├── multihop/     本目录：多跳 QA，纯 Prolog 推导，不调 LLM
└── output/
    ├── <subgraph>/   单跳结果
    └── multihop/     多跳基准（本目录产出）
```

**与 Drowzee 的关系**：算法同构（五条蜕变关系 → 造题 → oracle 判题），**差异在数据源与语义取舍**。
**与 `subgraphs/` 的关系**：一个测「看得见的单条事实」，一个测「需要桥接才能推出的关系」——**两者互补，别互相替代**。
