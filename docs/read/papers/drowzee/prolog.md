# Prolog 笔记：从语法到推理代码

!!! abstract "一分钟版本"
    Prolog 是**声明式**语言：你写「世界是什么样」（事实 + 规则），再**提问**；「怎么找到答案」由引擎（合一 + 回溯）负责。你不写循环、不写搜索。
    所以「错」常常不是报错，而是**返回空**。读懂「这里为什么是空」，比读懂语法更重要。

!!! note "这篇笔记怎么组织"
    + **§1–§7：语言本身**。只学读懂仓库里 `.pl` 真正用到的部分，两小时能过完，但务必动手敲。
    + **§8–§13：Drowzee 的三块 Prolog 代码**——规则的自动生成、`prolog_inference.py`、`MTL2PL`（时间逻辑 → Prolog 编译器）。
    + **§14 坑、§15 练习、§16 速查卡** 是回头查的部分。
    + 同一套算法在医疗知识图谱上的重写版，见 [多跳 QA 流水线](multihop.md)（`swipl` 子进程、id 当原子、只留 19 条规则）。

!!! tip "前置"
    要装 SWI-Prolog（`apt install swi-prolog` / `brew install swipl` / Windows 官方安装包），Python 侧 `pip install pyswip`。
    `pyswip` 是**壳**：本机没有 `swipl` 时它会直接报错——这是新手第一个坑。

## 0. 先跑起来

```bash
swipl --version
swipl
```

进入交互环境（`?-` 是提示符）：

```prolog
?- X is 2 + 3.
X = 5.

?- [family].              % 加载 family.pl（不写引号、不写扩展名）
true.

?- make.                 % 改过源文件后重新加载
?- listing(parent).       % 看看当前加载了什么子句
?- halt.                  % 退出
```

也可以一次跑完，脚本化调用（`MTL2PL` 就是这么干的）：

```bash
swipl -s family.pl -g "ancestor(tom, X), writeln(X)" -t halt
swipl -q -t "consult('generated/xxx.pl'), check_query(), nl, halt."
```

`-q` 安静模式、`-t Goal` 启动后执行 Goal、`-g Goal` 执行 Goal、`halt` 退出。
`consult` 里的路径是**相对当前工作目录**的——这一条后面会反复咬人（§14 第 6 坑）。

## 1. Prolog 是什么：一句话与一张对照表

| | Python（过程式） | Prolog（声明式） |
|---|---|---|
| 你写什么 | 先做什么、再做什么 | 什么是真的、什么条件下什么成立 |
| 循环 | `for` / `while` | 不写；引擎自动枚举解 |
| 搜索 | 手写递归 / BFS / DFS | 不写；引擎自动回溯 |
| 返回值 | `return` | 「成立 / 不成立」，或「变量的绑定」 |
| 出错方式 | 抛异常 | 失败后**静默回溯**，常常「查不到就是空列表」 |

三件套（本项目的三种都用到了）：

```prolog
% ① 事实：陈述「真的」，小写开头（atom）
father(zhangsan, xiaozhang).

% ② 规则：头部 :- 体，读作「头部成立，如果体成立」
grandfather(X, Z) :- father(X, Y), father(Y, Z).

% ③ 查询：大写开头是变量，问出来 X 是多少
?- grandfather(zhangsan, X).
X = xiaoxiao.
```

## 2. 语法最小集

!!! tip "可以不学的部分"
    IO、模块系统、DCG、约束库都可以先跳过。§2 这些足够读懂仓库里 99% 的 `.pl`。

### 2.1 项（term）：什么能当参数

| 形式 | 例子 | 说明 |
|---|---|---|
| 原子 atom | `father`、`'heart'`、`'is_part_of'` | 小写/下划线开头可直接写，**其它情况必须加单引号** |
| 变量 | `X`、`Entity_A`、`_` | **大写或下划线开头**；`_` 是匿名变量，每个 `_` 互不相同 |
| 数 | `1909`、`-1` | 本项目里大量当「年份」「区间端点」用 |
| 复合项 | `begin('ev', 1, 3, 1933)`、`f(g(X))` | 谓词名 + 括号参数，靠「名字 / 参数个数」区分 |
| 表 list | `[]`、`[1, 2]`、`[H … T]` | 头 + 尾的模式匹配，见 §2.5 |
| 「元组」（其实是复合项） | `(Start, End)` | **Prolog 没有真正的元组**，`(a, b)` 就是 `','(a, b)`；本项目当区间、点对用 |

!!! question "为什么事实都写成 `risk_factor('diabetes', 'maternal_smoking').` 这种加引号的样子？"
    实体名来自 Wikidata / 维基标题，清洗时只保留 `[a-zA-Z0-9]`，**但仍可能以数字开头、或与关键字冲突**。统一加单引号最稳，而且 `'...'` 里什么字符都能放。

### 2.2 操作符（本项目实际出现的全部）

| 符号 | 含义 | 本项目里的样子 |
|---|---|---|
| `:-` | 规则定义（「如果」） | `trans_father(A, B) :- ...` |
| `,` | 合取（与），**从左到右**求值 | 规则体里一串子目标 |
| `;` | 析取（或） | `(Cond -> A ; B)` |
| `->` | if-then | `(check(...) -> write(true) ; write(false))` |
| `\+` | 否定（否定即失败，见 §3.4） | `not_X(A, B) :- \+ X(A, B).` |
| `=` | **合一**，不是赋值 | `Res = Res1` |
| `\=` | 不可合一（本项目用来「排除自己」） | `Entity_A \= Entity_B` |
| `==` | **同一性比较**，不做绑定 | `Entity_C == Entity_D` |
| `is` | 算术求值并赋值 | `Start1 is Start - 1` |
| `=<` `>=` `<` `>` | 数值比较（注意是 **`=<`**，不是 `<=`） | `Start =< End` |
| `!` | 剪枝 cut，本项目基本不用（§4） | 见到即可 |

### 2.3 `=` / `\=` / `==`：三者完全不同

```prolog
?- X = 1.            % 成功，X 绑定为 1
?- 1 == 1.           % 成功（比较身份）
?- X == 1.            % 失败：X 未绑定，`==` 不做绑定
?- X = Y, X == Y.     % 失败：两个未绑定变量不是「同一个」项
?- X = Y, X = 1.     % 成功，X、Y 都成为 1
?- 1 = 1.0.          % 失败：整数与浮点不统合
?- X \= 2.            % 失败：X 可以与 2 统合
```

本项目里两种用法都在：`Composite` 规则用 `==`（两个中间节点已被前面的子目标绑定，比身份就够）；`Res = Res1` 用 `=`（要**把值传出去**）。都对，但含义不同。

### 2.4 算术：只有 `is` 会求值

```prolog
?- X is 2 + 3 * 4.
X = 14.

?- 2 + 3 =:= 5.      % 数值相等
true.

?- 2 == 2.0.         % 同一性：不同
false.
```

运算符 `+ - * / // mod rem **`；比较 `=:=` `=\=` `<` `>` `=<` `>=`。

!!! danger "三个经典坑"
    1. `X is X + 1` 永远失败——右边有未绑定的 `X`，`is` 不猜。
    2. `1 + 2 = 1 + 2` **成立**，但那只是统合了两个复合项，**没有算**。
    3. 用 `=` 代替 `is`：`X = 2 + 3` 得到的是项 `2+3`，不是 `5`。

### 2.5 表与递归：`database.pl` 里的活样本

```prolog
append1([], L, L).                     % 基例
append1([H|T], L2, [H|R]) :-          % 递归：拆头、递、拼回
    append1(T, L2, R).

overlap_aux(_, [], []).
overlap_aux((S1, E1), [(S2, E2)|Tail], Res) :-
    overlap((S1, E1), (S2, E2), Res0),
    overlap_aux((S1, E1), Tail, Res1),
    append1(Res0, Res1, Res).
```

`[H|T]` 是「头 + 尾」：`H` 绑第一个元素，`T` 绑剩下的表。`[a, b]` 其实等于 `'.'(a, '.'(b, []))` 的语法糖。

`overlap_aux` 的读法：对列表第二参**逐个处理**，把每段重叠 `Res0` 与剩余结果 `Res1` 拼起来。**没有循环变量、没有下标**——这就是 Prolog 表达「遍历」的标准方式。

!!! tip "写递归谓词的三段式"
    1. **基准**：`p([], ...)` 直接给答案，不再递归
    2. **递归**：`p([H|T], ...) :- ..., p(T, ...)`
    3. **参数方向**：先想清楚哪个参数「进」、哪个「出」。同一谓词往往能多方向用（`append/3` 既能拼接也能拆分）

注释用 `%`（单行）和 `/* ... */`（多行）。

## 3. 执行模型：只要记住四个词

### 3.1 合一（unification）

「让两个项相等」的**双向匹配**：变量可以被绑定，已绑定的变量会被代入。

```prolog
?- father(X, Y) = father(zhangsan, xiaozhang).
X = zhangsan, Y = xiaozhang.

?- f(X, 2) = f(1, Y).
X = 1, Y = 2.
```

读代码时它的用处：`Entity_A \= Entity_B` 正是在**合一失败**时成功——这条子目标排在规则体最后，就是「前面都匹配上了，再排除 A 等于 B 的自环」。

### 3.2 回溯（backtracking）

一个子目标有多个解时，Prolog 会**记住选择点**；后面的目标失败，就回来要下一个解。

```prolog
father(a, b).
father(a, c).

?- father(a, X), X == c.
X = c.        % 先试 b，后续失败，回溯，得到 c
```

本项目里的后果：`trans_father` 是**非确定性**的，同一个 `Entity_A` 可能对应很多 `Entity_B`；`pyswip` 的 `prolog.query()` 是**生成器**，`list()` 才把所有解取出来。代码里有时**故意**只取一部分（`if cnt > 200: break`）。

### 3.3 确定性与「函数式」用法

Prolog 谓词可以当函数用：**输出参数放在最后**。

```prolog
?- checkvalidity(1909, [(1900, 1950)], Res).
Res = true.
```

`checkvalidity/3` 是本项目判题的核心——输入「年份 + 区间表」，输出 true/false。这种「多一个输出参数」的写法，是 Prolog 里最常用的「函数」模拟法。

### 3.4 否定即失败（negation as failure）

```prolog
not_p(X) :- \+ p(X).
```

语义不是「证明 p 为假」，而是**「尝试证明 p，失败了，于是 `\+ p` 成立」**。三个必须知道的后果：

1. `\+` 作用于**未绑定变量**时，语义依赖**闭世界假设**（没写下来的就是假的）；
2. **信息缺失会被当成否定**——`not_located_in(A, B)` 对根本不相关的 A、B 也成立，因为查不到；
3. 与 `!` / `->` 混用时行为会变；本项目在 `compute_negatedintervals` 里用 `->` 显式分支，反而更安全。

!!! warning "这一条是本项目最值得警惕的地方"
    §14 第 1 坑、医学场景迁移的风险点都在这。一句话记住：**「查不到」不等于「假」**。

## 4. 切割 `!` 与 if-then-else

```prolog
% 子句互斥：A >= B 时直接用第一句，不再试第二句
max(A, B, A) :- A >= B, !.
max(_, B, B).
```

`!` 会**丢弃「当前位置到调用点之间」的选择点**。它让谓词的可回溯行为依赖调用顺序，也会让「本该失败」的检查留下变量绑定。经验法则：**只在「子句互斥」和「确定的 if-else」里用**，别拿它当性能开关。

要表达 if-then-else，`->` 通常比手写切割干净：

```prolog
sign(X, S) :-
    ( X > 0 -> S = positive
    ; X < 0 -> S = negative
    ;           S = zero
    ).
```

## 5. 收齐所有解：`findall` / `bagof` / `setof`

```prolog
?- findall(C, parent(bob, C), Cs).     % 收集，不去重，保持出现顺序
?- bagof(C, parent(P, C), Cs).          % 按自由变量 P 分组
?- setof(C, parent(P, C), Cs).          % 分组 + 去重 + 排序
```

```prolog
?- setof(C, P^parent(P, C), Cs).        % `^` 说「P 不参与分组」
?- aggregate_all(count, parent(_, _), N). % library(aggregate)：计数
```

**这三个就是本项目时间逻辑部分的核心工具链**：`findall` 收集区间 → `assert` 生成新事实 → `setof` 取出来交给 `checkvalidity` 判题（§12）。

## 6. 动态子句：把数据库当状态用

```prolog
:- dynamic counter/1.
counter(0).

inc :-
    retract(counter(N)),
    N1 is N + 1,
    assertz(counter(N1)).
```

| 谓词 | 作用 |
|---|---|
| `asserta/1` / `assertz/1` | 加到最前 / 最后 |
| `retract/1` | 删掉一条匹配的 |
| `retractall/1` | 删掉全部匹配的 |
| `abolish/1` | 删掉整个谓词的定义，**必须给谓词指示符**（`abolish(f/2)`） |

它破坏了逻辑纯粹性（同一查询跑两次结果可能不同），做计数器、缓存、简单状态机很方便。本项目用它「生成新事实」，代价见 §12 与 §14 第 4 坑。

## 7. 调试与常用内置

```prolog
?- trace.            % 单步：creep / skip / redo / fail / exit
?- spy(parent/2).    % 只观察这个谓词
?- gtrace.           % 图形化（需要 GUI）
```

| 谓词 | 作用 |
|---|---|
| `length/2` | 表长（也能反过来生成指定长度的表） |
| `nth0/3` `nth1/3` | 按下标取元素（0 / 1 开始） |
| `msort/2` `sort/2` `reverse/2` | 排序、去重排序、反转 |
| `between/3` `numlist/3` | 整数枚举 |
| `maplist/2..` `foldl/4` `include/3` `exclude/3` | 高阶：逐元素应用、折叠、过滤 |
| `atom_string/2` `atom_number/2` | 类型转换 |
| `format/2` `writeln/1` | 输出（`~w` 项、`~q` 加引号、`~a` 原子、`~n` 换行） |

调试口诀：**该成立的失败了** → `trace` / `spy` 看哪一步统合不上，把子目标单独拎出来查；**该失败的多给了答案** → 多是切割位置不对，或 `\+` 用在了未绑定变量上。

---

## 8. 本项目里 Prolog 的三处用途

先建立地图，再读代码：

```text
            ┌─── 用途 A：静态规则扩增（non-temporal）
Wikipedia ──┤  wiki/pl_files/{domain}.pl    事实，131 万条
或教科书    │  prolog_rules/*.pl           规则，自动生成
            │  → prolog_inference.py       查询 → 新事实 JSON
            └───
            ┌─── 用途 B：时间逻辑编译（MTL2PL）
Wikidata ───┤  pycode/data/facts.pl          begin/end(事件, 日, 月, 年)
P580/P582   │  queries.txt                   MTL 公式，mtl_generator 生成
            │  OCaml: parser.mly → ast_utility.ml (mtl2Prolog)
            │  → generated/*.pl             每个查询一个 Prolog 程序
            └───
              用途 C：自动判题
              swipl 跑 check_query() → output.txt（Res = true/false）
```

!!! warning "很容易混的一件事"
    论文里那两个 **oracle（Jaccard 相似度）是 Python** 写的，**不在 Prolog 里**。Prolog 只负责「造出可判定的静态题 / 时间题」；判 LLM 回答对错是 `4.response_evaluation/` 的 Python 活。跟别人讲这套方法时，别把这两件事说成一件。

**代码与论文五条规则的对应**：

| 论文规则 | 规则文件 | 新谓词形态 |
|---|---|---|
| Transitive | `transitive_rules.pl` | `trans_*` |
| Inverse | `inverse_rules.pl` | 属性表里的「逆属性」名 |
| Negation | `negation_rules.pl` | `not_*` |
| Composite | `composite_rules.pl` | `same_*` |
| Symmetric | 无独立文件（只作 Composite 的构件） | — |
| 时间逻辑（扩展） | `generated/*.pl` | `finally_*`、`globally_*`、`next_*`、`neg_*` |

## 9. 代码地图

| 文件 | 作用 |
|---|---|
| `rule_generation.py` | 按属性表**批量生成**四类规则与「谓词 → 查询」字典；输入 `utils/wiki_property_cat_v1.xlsx`，输出 `prolog_rules/*.pl` + `*_problem_dict.json`（`non-temporal/1.logical_reasoning/`） |
| `prolog_rules/*.pl` | 规则库（生成物）：trans 128 / inverse 115 / negation 122 / composite 2272 条 |
| `problem_dict.json` | 「谓词 → 查询串」字典：`{"属性名": "查询串(Entity_A, Entity_B)"}` |
| `prolog_inference.py` | 跑查询、还原实体名、补 description / evidence、限流采样；输入事实 + 规则 + `backup` / `log`，输出 `data/derived/{rule}/{domain}_new_facts.json` |
| `pl_files/{domain}.pl` | 事实文件（Wikidata 三元组），如 `risk_factor('diabetes','maternal_smoking').` |
| `bin/*.ml*` | `lexer.mll` / `parser.mly` / `ast_utility.ml` / `main.ml`：MTL → Prolog 编译器，并逐个跑 `swipl`；输出 `generated/*.pl`（4025 个）+ `output.txt` |
| `database.pl` | 运行时库：`include('facts.pl')`、`checkvalidity`、`overlap*`、`append1`、`compute_negatedintervals` |
| `facts_generator.py` | 用 Wikidata SPARQL（P580/P582）生成 `pycode/data/facts.pl`：`begin/end(事件, 日, 月, 年)` |
| `mtl_generator.py` | 由事件列表随机生成 MTL 公式 + 查询年份 → `queries.txt` |
| `generate_question_json.py` | 把英文题面 / Query / Res 解析成 `qa/qa_original.json`（`output.txt` + `backup.json`） |
| `question_generation.py` | 按规则类型套英文问句模板（不涉及 Prolog）：新事实 JSON → Q&A 对（`non-temporal/2.benchmark_construction/`） |

## 10. 代码详解 A：规则的自动生成（`rule_generation.py`）

### 10.1 它在干什么

把 `wiki_property_cat_v1.xlsx` 里列的 **Wikidata 属性**当成「谓词」，为每个谓词**批量打印**成 Prolog 规则文本，同时产出「谓词 → 查询串」字典，供 `prolog_inference.py` 用。核心就四个字符串模板：

```python
# 传递：同一条关系走两跳
f"trans_{P}(Entity_A, Entity_B) :- "
f"\n\t{P}(Entity_A, Entity_C),"
f"\n\t{P}(Entity_C, Entity_B),"
f"\n\tEntity_A \\= Entity_B.\n"

# 组合：两个实体共享同一个中间节点
f"same_{P}(Entity_A, Entity_B) :- "
f"\n\t{P}(Entity_A, Entity_C),"
f"\n\t{P}(Entity_B, Entity_D),"
f"\n\tEntity_A \\= Entity_B,"
f"\n\tEntity_C == Entity_D.\n"

# 逆向：用属性表里的「逆属性」名当新谓词
f"{P_inv}(Entity_A, Entity_B) :- "
f"\n\t{P}(Entity_B, Entity_A),"
f"\n\tEntity_A \\= Entity_B.\n"

# 否定（Python 里要写 `\\+`，文件里才是 `\+`）
f"not_{P}(Entity_A, Entity_B) :- "
f"\n\t\\+ {P}(Entity_A, Entity_B).\n"
```

### 10.2 读代码时会愣住的几处

1. **`generate_predicate_name`**：`re.sub(r'\W+', '_', prop.lower())`——属性名转谓词名（空格、标点变下划线、转小写）。所以 `place of birth` → `place_of_birth`，事实文件里的实体走同一套清洗（`replace_special_characters`）。
2. **`problem_dict[predicate] = rule.split('\n')[0].split(':-')[0].strip()`**：从规则第一行切出头部 `trans_father(Entity_A, Entity_B)`，**这就是后面要被查询的模板**。`prolog_inference.py` 里的 `problem` 长这样，来源就是这一行。
3. **negation 只给被动语态生成**（`if property_type == 'passive verb phrase'`），所以 negation 只有 122 条，比 transitive 的 128 少；主动语态不生成否定规则。
4. **composite 有 2272 条**，远多于其它：它对**每个**属性都生成；而 inverse 依赖属性表里是否填了「逆属性」（`pd.isna(row["Inverse Function"])` 时才跳过）。
5. **`inverse_name` 可能未定义**：`Inverse Function` 是 NaN 又没被 `if` 拦住时，会把上一轮的值带进来。这是该文件的**真实缺陷**，别当成「高级技巧」。
6. 该文件用了**未定义的全局量**（`transitive_rules`、`problem_dict`、`extract_predicates` 少 `self`）——它更像「规则模板的示例脚本 / 半成品」，不是能直接跑通的成品。**仓库里的 `prolog_rules/*.pl` 已经是它的产物**：复现时以现成 `.pl` 为准；迁移到医学谓词时，**照模板另写生成器**比修它更快。

### 10.3 生成物长什么样

`transitive_rules.pl`（128 条）：

```prolog
trans_father(Entity_A, Entity_B) :-
	father(Entity_A, Entity_C),
	father(Entity_C, Entity_B),
	Entity_A \= Entity_B.
```

`inverse_rules.pl`（115 条；新谓词来自属性表的「逆属性」）：

```prolog
be_the_patient_zero_of(Entity_A, Entity_B) :-
	has_index_case(Entity_B, Entity_A),
	Entity_A \= Entity_B.
```

`negation_rules.pl`（122 条）：

```prolog
not_located_in_the_present_day_administrative_territorial_entity(Entity_A, Entity_B) :-
	\+ located_in_the_present_day_administrative_territorial_entity(Entity_A, Entity_B).
```

`composite_rules.pl`（2272 条；「共用同一个 C 的两兄弟」）：

```prolog
same_head_of_government(Entity_A, Entity_B) :-
	head_of_government(Entity_A, Entity_C),
	head_of_government(Entity_B, Entity_D),
	Entity_A \= Entity_B,
	Entity_C == Entity_D.
```

### 10.4 一句话读一条规则

+ `trans_P`：**同一条关系走两跳**，真正意义上的 multi-hop（论文里触发幻觉最多的一类）。
+ `same_P`：**两个实体共享同一个中间节点**（同一个出生地、同一个政府首脑），考「两个实体是否经由同一属性相连」。
+ `inv_P`：**反向关系**——`P(B, A)` 成立则 `P'(A, B)` 成立，考关系方向的理解。
+ `not_P`：**否定**——考「会不会把不存在当存在」，语义最脆（§14 第 1 坑）。

## 11. 代码详解 B：`prolog_inference.py`

### 11.1 结构：四个函数，一个模板

| 函数 | 规则（`*_rules.pl`） | 查询形态 / 采样上限 | 备注 |
|---|---|---|---|
| `inverse_prolog_inference` | `inverse` | 开放查询（一次拿全部解），上限 200 | 入口函数；还多调了 `abolish(all)`（无效调用，§14 第 9 坑） |
| `composite_prolog_inference` | `composite` | 开放查询，**带 `break`**，每属性 10 条 | 逐解处理，命中即停 |
| `negation_prolog_inference` | `negation` | 代入实体后的**闭合查询**，上限 300 | 双层实体遍历，最慢 |
| `transitive_prolog_inference` | `transitive` | 开放查询 → 先收集去重 → 再补证据，上限 200 | 唯一用 `soln_set` 去重的 |

四个函数的骨架几乎一样，读一个就懂四个：

```text
1) prolog = Prolog(); consult(事实文件); consult(规则文件)
2) 读 problem_dict（谓词 → 查询模板）、backup（改写名 → 原名）、log（实体/属性元数据）
3) 对每个 problem：
     a. 预筛：该谓词是否真的出现在「规则文件」和「事实文件」里（字符串包含判断）
     b. 查 Prolog（开放查询 或 代入实体后的闭合查询）
     c. 对每个解：还原原名 → 查 Wikidata 拿维基摘要 → 组织 evidence
     d. 组装 new_fact（category / reasoning / description / subject / predicate / object / evidence）
4) 采样上限 break；写 ../data/derived/{rule}/{domain}_new_facts.json
```

### 11.2 关键的十处

**(1) 引擎与加载**

```python
prolog = Prolog()                    # 每次 new 一个独立的 SWI 引擎
prolog.consult(prolog_fact_file)      # wiki/pl_files/{domain}.pl，几十万行
prolog.consult(prolog_query_file)     # prolog_rules/{rule}_rules.pl
```

`consult` 只读一次；`include`（`database.pl` 用的）是**文本级包含、运行时再读**，便于切数据文件。⚠️ 事实文件很大（`health.pl` 到 1.1 MB 级别），**每个 domain 都要重新 consult**——想加速可以复用同一个 `Prolog()`，本项目没做。

**(2) 开放查询 vs 闭合查询**

```python
# 开放：变量未绑定 → 枚举所有解（生成器）
for soln in prolog.query(problem):     # problem = "trans_father(Entity_A, Entity_B)"
    ...

# 闭合：两个参数都代入具体实体 → 只回答 true/false
new_problem = problem.replace('Entity_A', entitya)
new_problem = new_problem.replace('Entity_B', entityb)
if len(list(prolog.query(new_problem))) == 0:   # 空 ⇒ 不成立
    continue
```

**negation 必须用闭合查询**：`\+` 在变量未绑定时是「存在性否定」，枚举出来的是**补集**，不是你想问的那一对实体。

**(3) 结果里的字符：为什么到处 `.strip("'")`**

`pyswip` 把结果放进 dict，key 是变量名字符串，value 是绑定值；遇到带引号的原子可能拿到 `"'heart'"` 或 `Atom('heart')`（看版本写法），所以代码到处剥引号。自己写时统一 `str(v).strip("'")` 最省事。

**(4) 名字有两套：`backup.json` 的「原名 ↔ 改写名」**

```python
# 人类可读名（含空格 / 大写）↔ 进 Prolog 的清洗名
original_name_list = list(backup_dict.keys())
modified_name_list = [n.lower() for n in backup_dict.values()]
subject = original_name_list[modified_name_list.index(soln_a.strip("'"))]
```

Prolog 里存的是**清洗过的小写名**（`new_york_city`），写进数据集要的是**原始标签**（`New York City`）；`backup.json` 就是这张对照表。**这两个名字错位，是本项目最常见的 bug 来源**——报告里「6 条 → 2363 条」那次关键修复，就是同一类实体名格式对不上。

**(5) 过滤「裸 Q-id」**

```python
def is_q_followed_by_digits(s):
    return bool(re.match(r'^q\d+$', s)) and s != '_'
```

`q12345` 这类实体没有可读标签，会污染问句，两种名都要滤掉。

**(6) 预筛：这个谓词到底有没有规则和事实**

```python
key = key_list[idx] + '(Entity_A,'
has_rule = key in query_content                    # 规则文件里有 P(Entity_A,
has_fact = ('\n' + key_list[idx] + '(') in fact_content   # 事实文件里有行首 P(
if not (has_rule and has_fact):
    continue
```

前半句：规则文件里要有 `P(Entity_A,`，说明该属性真的生成了规则；后半句：事实文件里要有**行首**的 `P(`（`'\n'` 是为了防止 `trans_father` 误匹配 `father` 的行）。这是**字符串层面的廉价预筛**，能省掉大量空查询——日志里大批谓词被跳过就是这个原因。

**(7) transitive 的「先收集、再去重、后补证据」**

```python
soln_set = set()
for problem in query_list:
    for soln in list(prolog.query(problem)):
        a, b = soln['Entity_A'], soln['Entity_B']
        soln_set.add((a, problem.split('(')[0], b))
# 每个 (A, 新谓词, B) 只处理一次，再补 description / evidence
```

`evidence` 用**两条原始事实**（`A→C`、`C→B`）拼成证据链（`log` 里按 `subjectValue` / `anotherObjectValue` 匹配）。

**(8) 采样上限是硬编码的**

```python
if all_cnt > 200: break      # inverse / transitive
if cnt > 10: break           # composite 每个属性最多 10 条
```

这是「为了跑得快」的**人为截断**——**复现论文规模时要把它调大**，否则只能得到几百条，而不是论文的 7,200 条量级。

**(9) 异常处理很粗**

```python
except Exception as e:
    with open('error_log.txt', 'a') as f:
        f.write(...)
```

**所有异常都被吞掉**，只留日志。结果「变少」时**第一件事是看 `error_log.txt`**。

**(10) 入口是写死的**

```python
if __name__ == '__main__':
    domain_list = ['culture', 'geography', 'health', 'history', 'math',
                   'nature', 'people', 'religion', 'society', 'tech']
    prolog_query_file = 'prolog_rules/inverse_rules.pl'   # ← 默认只跑 inverse
```

要跑其它三类，得把这几行换成对应规则和函数。

### 11.3 不用 Prolog 会怎么写（帮助理解它省了什么）

```python
# 伪代码：实现 trans_P
for (a, c) in facts[p]:
    for (c2, b) in facts[p]:
        if c == c2 and a != b:
            yield (a, b)
```

Prolog 版替你省掉的是**索引、递归、去重、任意条规则复用**。代价是**你不再掌控「怎么搜」**：遇到慢或爆炸，只能改规则写法或加限制（本项目就是「采样 + break」）。

## 12. 代码详解 C：`MTL2PL`（时间逻辑 → Prolog）

> 对应扩展论文《Detecting LLM Fact-conflicting Hallucinations Enhanced by Temporal-logic-based Reasoning》。**非时序部分只能问「静态关系」**，问不了「某年某事件是否发生、是否持续、是否在某事件之前」。

### 12.1 MTL 公式的语法（`parser.mly`）

```text
mtl ::= Atom(p) | Next(mtl) | Until[a,b](mtl, mtl)
      | Globally[a,b](mtl) | Finally[a,b](mtl)
      | Neg(mtl) | Conj(mtl, mtl) | Disj(mtl, mtl)

queries.txt: "<formula>, <year>;"     例：Conj(Atom(Annoying_Orange), Atom(Numbers)), 2009;
```

### 12.2 语义：把「事件」建模成区间

**这是整个实现最关键的选择**：事件 = 区间 `[Start, End]`，于是所有时序算子都变成整数区间运算。

| 公式 | 直觉 | 本实现的区间运算 |
|---|---|---|
| `Atom(e)` | e 发生过 | `e(S, E) :- begin(...), end(...)` |
| `Finally[a,b](e)` | 某时刻后第 a~b 年内最终发生 | 区间**左移**：`Start = S1-b, End = E1-a` |
| `Globally[a,b](e)` | 整个 a~b 窗口内都成立 | 区间**两端各减**：`Start = S1-a, End = E1-b`（并要求 `S =< E`） |
| `Next(e)` | e 在下一年发生 | 区间整体 `-1` |
| `Until[a,b](e1,e2)` | e1 持续到 e2 开始 | 生成 helper：`e1_last_till_a_b` + `overlap` + `max/min` |
| `Conj(e1,e2)` | 两者同时成立 | 两边 `findall` 区间 → `overlap_two_li`（求交）→ `assert` |
| `Disj(e1,e2)` | 至少一个成立 | 两边区间 `append1`（并）→ `assert` |
| `Neg(e)` | e 不成立 | 求**时间补集** `compute_negatedintervals` → `assert` |
| `Imply(e1,e2)` | 蕴含 | 改写成 `Disj(Neg(e1), e2)`（`ast_utility.ml` 里一行） |

「事件 = 区间」为什么妙：Prolog 只需算术比较（`is`、`=<`）。这也是你读 `ast_utility.ml` 时看到大量 `Minus` / `Plus` / `max` / `min` 的原因。

### 12.3 事实层：`begin` / `end` 与运行时库

`pycode/data/facts.pl`（由 `facts_generator.py` 生成）：

```prolog
begin('deutsche_mark', 1, 1, 1948).
begin('nazi_book_burnings', 1, 3, 1933).
end('granada_war', 11, 1, 1492).
```

即 `begin(事件名, 日, 月, 年)` / `end(...)`；事件名是清洗后的小写名。`facts_generator.py` 用 Wikidata 的 **P580 / P582** 生成，只保留 `sitelinks > 30` 的实体。

`database.pl`（`include('facts.pl')`）提供这些：

```prolog
checkvalidity(N, [], false).
checkvalidity(N, [(Start, End)|_], true) :- N >= Start, N =< End.
checkvalidity(N, [_|Tail], Res) :- checkvalidity(N, Tail, Res).

compute_negatedintervals(N, [], Res) :-
    ( N =< 2024 -> Res = [(N, 2024)] ; Res = [] ).
compute_negatedintervals(N, [(Start, End)|Tail], Res) :-
    Start1 is Start - 1, End1 is End + 1,
    compute_negatedintervals(End1, Tail, NegatedIntervals),
    ( N =< Start1 -> Res = [(N, Start1)|NegatedIntervals] ; Res = NegatedIntervals ).

overlap((S1, E1), (S2, E2), []) :- S1 > E2.
overlap((S1, E1), (S2, E2), []) :- S2 > E1.
overlap((S1, E1), (S2, E2), [(OS, OE)]) :-
    S1 =< E2, S2 =< E1,
    OS is max(S1, S2), OE is min(E1, E2).
```

三条读法：

1. `checkvalidity`：**「查询年份 N 是否落在任一区间内」**——这就是判题。
2. `compute_negatedintervals`：把「已有区间表」变成「**未被覆盖的区间表**」。`Start-1` / `End+1` 是**闭区间**下的补集算法：`[3,5]` 的补集从 `[..,2]` 和 `[6,..]` 接上。
3. `overlap`：**双闭区间**求交，`max` / `min` 是交集端点；两个空表子句处理「不相交」。

!!! warning "闭区间假设贯穿全程"
    `compute_negatedintervals` 的 `±1`、`Finally` 的 `End = E1-a` 都依赖「端点可取」。改实现时先确认这一点，否则会差一年。

### 12.4 编译：`mtl2Prolog`

核心是**递归翻译 + 名字生成**。`Atom` 的落地：

```ocaml
| Atom _ ->
    let name = name4MTL mtl in
    (name, [ ((name, [Start; End]),
             [ Pos(begin, [Basic(BSTR name); ANY; ANY; Start]);
               Pos(end,   [Basic(BSTR name); ANY; ANY; End]);
               defaultConstrint ]) ])        (* Start =< End *)
```

即生成：

```prolog
adventure_time(Start, End) :-
    begin('adventure_time', _, _, Start),
    end('adventure_time', _, _, End),
    Start =< End.
```

算子逐个翻译（`ast_utility.ml` 的注释里就写着目标程序）：

```prolog
% Finally[10,12](iraq_war)
finally_iraq_war_10_12(Start, End) :- iraq_war(S1, E1), Start is S1 - 12, End is E1 - 10.

% Next(iraq_war)
next_iraq_war(Start, End) :- iraq_war(S1, E1), Start is S1 - 1, End is E1 - 1.

% Until[10,35](ev1, ev2)：生成三个 helper
ev1_last_till_10_35(Start, End) :- ev1(S1, E1), E1 - S1 >= 10, Start is S1 + 10, End is E1 + 1.
ev1_until_ev2_10_35_overlap(Start, End) :-
    ev1_last_till_10_35(S1, E1), ev2(S2, E2),
    Start is max(S1, S2), End is min(E1, E2), Start < End.
ev1_until_ev2_10_35(Start, End) :-
    ev1(W1, _), ev1_until_ev2_10_35_overlap(S1, E1),
    Start is max(S1 - 35, W1), End is E1 - 10.
```

`Conj` / `Disj` / `Neg` 用的是同一个「三步落地」手法：`findall` 取子公式全部区间 → 库谓词做区间运算（`overlap_two_li` / `append1` / 补集）→ `assert` 写成新事实：

```prolog
adventure_time_AND_jessie_aux() :-
    findall((Start, End), adventure_time(Start, End), Interval1),
    findall((Start, End), jessie(Start, End), Interval2),
    overlap_two_li(Interval1, Interval2, Interval),
    generate_facts_adventure_time_AND_jessie(Interval).

generate_facts_adventure_time_AND_jessie([]) :- assert(adventure_time_AND_jessie(-1, -1)).
generate_facts_adventure_time_AND_jessie([(Start, End)|Tail]) :-
    assert(adventure_time_AND_jessie(Start, End)),
    generate_facts_adventure_time_AND_jessie(Tail).
```

!!! danger "两个「实现味」很重的细节"
    + **`(-1,-1)` 是空集哨兵**：列表为空时也 `assert` 一条 `(-1,-1)`——因为 **Prolog 谓词不能「存在但不成立」**（没有子句时查询直接失败，「空结果」与「没定义」无法区分）。所以生成的事实里有假区间，下游统计要滤掉。
    + **`assert` 是往运行期数据库里加子句**：`_aux()` 每跑一次就再 `assert` 一遍，同一进程跑两次会重复。本实现靠「每个查询独立进程」规避。

`name4MTL` 的命名规则：`Conj` → `A_AND_B`；`Disj` → `A_OR_B`；`Finally[a,b]` → `finally_A_during_a_b`；`Until` → `A_until_B_during_a_b`；`Neg` → `neg_A`。`output.txt` 里 `Query = ...` 就是这么来的。

### 12.5 一个生成文件的全貌

真实文件 `generated/adventure_time_AND_jessie_at_1909.pl`：

```prolog
:- include('database.pl').
adventure_time(Start, End) :- begin('adventure_time', _, _, Start), end('adventure_time', _, _, End), Start =< End.
jessie(Start, End) :- begin('jessie', _, _, Start), end('jessie', _, _, End), Start =< End.

generate_facts_adventure_time_AND_jessie([]) :- assert(adventure_time_AND_jessie(-1, -1)).
generate_facts_adventure_time_AND_jessie([(Start, End)|Tail]) :-
    assert(adventure_time_AND_jessie(Start, End)),
    generate_facts_adventure_time_AND_jessie(Tail).

adventure_time_AND_jessie_aux() :-
    findall((Start, End), adventure_time(Start, End), Interval1),
    findall((Start, End), jessie(Start, End), Interval2,
    overlap_two_li(Interval1, Interval2, Interval),
    generate_facts_adventure_time_AND_jessie(Interval).

adventure_time_AND_jessie_at_1909(Res) :-
    setof((Start, End), adventure_time_AND_jessie(Start, End), AllIntervals),
    checkvalidity(1909, AllIntervals, Res).

check_query() :-
    write('Query = adventure_time_AND_jessie_at_1909'),
    ( adventure_time_AND_jessie_at_1909(true) -> write('\nRes   = true')
    ;                                        write('\nRes   = false') ).

?- adventure_time_AND_jessie_aux().
```

逐块读：

| 块 | 作用 | 关键点 |
|---|---|---|
| `:- include('database.pl').` | 载入运行时库 + `facts.pl` | **相对路径**，必须在 `MTL2PL/` 下跑 |
| `adventure_time/2`、`jessie/2` | Atom 的落地：从 `begin` / `end` 取区间 | `_` 忽略日 / 月，只留年（时间粒度是**年**） |
| `generate_facts_*` ×2 | 把区间列表写进数据库 | 空表哨兵 `(-1, -1)` |
| `*_aux()` | 真正干活：求交 → `assert` | `findall` + `overlap_two_li` |
| `*_at_1909(Res)` | 判题：`setof` 取全部区间 → `checkvalidity` | `setof` 排序去重 |
| `check_query()` | 打印 `Query = …` 与 `Res = true/false` | 供 `output.txt` 被解析 |
| `?- *_aux().` | **文件内的初始化查询** | `swipl consult` 时就先执行它，把事实 `assert` 好 |

调用方式（`main.ml` 生成并执行）：

```bash
swipl -q -t "consult('generated/adventure_time_AND_jessie_at_1909.pl'), check_query(), nl, halt." 2>/dev/null
```

**顺序很重要**：先 `consult`（触发 `?- *_aux().` 完成 `assert`），再 `check_query()`。换目录跑 `include('database.pl')` 就找不到——必须 `cd src/MTL2PL`。

### 12.6 从 Prolog 结果回到题面

`output.txt` 每个查询三行：

```text
At year 2009, did Event1 happen and Event2 also happen; where Event1 is Annoying_Orange happen and Event2 is Numbers happen?
Query = annoying_orange_AND_numbers_at_2009
Res   = true
```

`main.ml` 的 `mtl2NL` 生成第一行英文题面，`generate_question_json.py` 把它切成 `{"question", "query", "res"}` 并**把清洗名换回原始标签**（`backup.json` 的逆映射、去掉 `ev_` 前缀）。

!!! note "值得一提的一句"
    题面的自然度**是模板拼出来的，不是 LLM 生成的**。这一步是把「机器可读的 Prolog 结果」变回「人 / LLM 可读的问题」的关键。

## 13. 三块串起来：一次完整的数据流

```text
[静态题]
wiki_property_cat_v1.xlsx ──rule_generation.py──▶ prolog_rules/*.pl
                                                 + *_problem_dict.json
wiki/pl_files/{domain}.pl  (事实) ─┐
                                   ├─ prolog_inference.py ─▶ new_facts.json
prolog_rules/{rule}_rules.pl ──────┘         │
                                             ▼
                      question_generation.py（套模板 → question/answer）
                                             │
                                             ▼
                                     final_dataset.json
                                             │
                                             ▼
                       3.llm_interaction → 4.response_evaluation（判分）

[时间题]
Wikidata P580/P582 ──facts_generator.py──▶ pycode/data/facts.pl
mtl_generator.py ──▶ queries.txt
        │
        ▼
MTL2PL (OCaml) ──mtl2Prolog──▶ generated/*.pl ──swipl──▶ output.txt
        │
        └── generate_question_json.py ──▶ qa/qa_original.json
```

## 14. 这本项目 Prolog 代码的十个坑

| # | 坑 | 现象 | 应对 |
|---|---|---|---|
| 1 | **`\+` 的闭世界语义** | `not_P(A, B)` 对无关实体也成立，否定题答案大面积「正确」 | 只对**已知进入过该关系**的实体取反；或改「存在性检查 + 三值逻辑」（医学迁移必做） |
| 2 | **名字两套（清洗名 / 原名）** | 结果里查不到、`index()` 抛 `ValueError` | 始终走 `backup.json` 映射，实体匹配用统一清洗函数（报告里 6→2363 条就是这条） |
| 3 | **`\=` 的原子比较** | 带引号名与不带引号名被判「不等」 | 生成规则与事实时统一加引号（本项目已统一） |
| 4 | **`assert` 的副作用** | 同进程重复跑 → 事实翻倍 | 一个查询一个进程；或 `assertz` + 结束时 `retractall` |
| 5 | **`findall` 的爆炸** | composite 2272 条规则 × 大事实 → 极慢 | 先做预筛（§11.2(6)）+ 采样上限；必要时 `setof` + `once` |
| 6 | **`include` 的相对路径** | 换目录跑 → file not found | `cd src/MTL2PL` 再跑；或绝对路径 / `file_search_path` |
| 7 | **`(-1,-1)` 空集哨兵** | 统计时多出假区间 | 过滤 `Start = -1` 的记录 |
| 8 | **`swipl` 输出污染** | 交互提示、警告混进 `output.txt` | `-q` + `2>/dev/null` |
| 9 | **`abolish(all)` 无效** | 不报错，但什么都不做 | `abolish/1` 要谓词指示符（`abolish(f/2)`）；这行可直接删 |
| 10 | **规则生成脚本本身不完整**（`rule_generation.py`） | 直接跑会 `NameError` | 以现成 `prolog_rules/*.pl` 为准，迁移时照模板重写生成器 |

!!! warning "额外一条（项目层面）"
    `prolog_inference.py` 里有大量硬编码上限（200 / 300 / 10）和「逐个实体查维基摘要」的网络调用——**它跑出来的条数不是论文的 7,200**。复现前先对齐「要不要全量」，再谈数字。

## 15. 练习（都在仓库真实数据上可做）

1. **热身**：`consult` 事实文件，查 `?- risk_factor('diabetes', X).` 有几个解？再对比 `?- \+ risk_factor('diabetes', 'smoking').` 与不加 `\+` 的结果。
2. **两跳**：`consult` 事实 + `transitive_rules.pl`，查 `?- trans_father(X, Y).`（`father` 不在事实里就换一个确实出现两次的谓词）。用 `findall` 自己写 `trans_manual/3`，把中间节点 C 也记下来。
3. **对比 `=` 与 `==`**：跑 `?- X = Y.`、`?- X == Y.`、`?- X = 3, Y = 3, X == Y.`，解释差异。
4. **修 NAF**：写下面这条，再想清楚它和 `not_risk_factor(A, B) :- \+ risk_factor(A, B).` 的区别。

    ```prolog
    not_risk_factor_safe(A, B) :-
        risk_factor(A, C), risk_factor(B, C), A \= B,
        \+ risk_factor(A, B).
    ```
5. **时间题**：`cd src/MTL2PL` 后跑下面这条，再把年份改成 1900 / 2030 重跑，用 `checkvalidity` 手工验算 `Res`。

    ```bash
    swipl -q -t "consult('generated/adventure_time_AND_jessie_at_1909.pl'),
    check_query(), nl, halt."
    ```
6. **读一个 `Neg` 程序**：在 `generated/` 里找 `neg_*.pl`，抄出「区间补集」的三段规则，用 `facts.pl` 里某事件的真实区间手算一遍补集。

!!! success "答案要点"
    1. `findall` 看解数。`\+` 成功只说明**库里没有**，不等于「事实为假」。
    2. 中间节点就是 `Entity_C`；`\=` 排除自环。
    3. `=` 会绑定，`==` 只比较。
    4. 前者把反例限定在**共享同一中间节点**的实体对上，避免「任意无关对都成立」的假阳性。
    5. 年份落在事件区间内才 `true`；`setof` 会先排序去重。
    6. `compute_negatedintervals` 用 `Start-1` / `End+1` 在**闭区间**下取补，最后一段补到 2024。

## 16. 速查卡

```prolog
% ── 基本形状 ────────────────────────────
p(a, b).                          % 事实
h(X) :- b1(X), b2(X).            % 规则
?- h(a).                          % 查询

% ── 常用符号 ────────────────────────────
X = Y        合一（可绑定）          X == Y       同一性比较（不绑定）
X \= Y       不可合一                X is 3 + 4  算术求值 → 7
N =< 2024    数值比较（不是 <=）     \+ G         否定即失败
G1 -> G2 ; G3   if-then-else

% ── 表与递归 ────────────────────────────
[H|T]            头尾拆解            []           空表
findall(T, G, L) 收集所有解          setof(T, G, L)  收集 + 排序 + 去重
append1(A, B, C) 拼接（本项目自带）

% ── 运行期数据库 ────────────────────────
assert(p(a))      加事实              retract(p(a))    删事实
consult('f.pl')   载入文件            include('f.pl')  文本包含（运行时读）
abolish(p/2)     删谓词（要给指示符）

% ── 启动 ────────────────────────────────
swipl -q -t "consult('x.pl'), check_query(), nl, halt."
```

!!! quote "一句话备忘"
    Prolog 里**「查不到」不等于「假」**，`\+` 只是「证不出来」。本项目所有「否定 / 补集」结论都要带着这句话去读。

## 17. 参考（仓库内）

文件列里，非时序部分都在 `src/non-temporal/1.logical_reasoning/`，时间逻辑部分都在 `src/MTL2PL/`，下表省略了这两段前缀。

| 文件 | 看什么 |
|---|---|
| `rule_generation.py` | 四个规则模板、`problem_dict` 的来源 |
| `prolog_rules/*.pl` | 生成物：trans 128 / inverse 115 / negation 122 / composite 2272 |
| `prolog_inference.py` | 查询、预筛、名字还原、evidence |
| `MTL2PL/database.pl` | 运行时库：`checkvalidity`、`overlap*`、区间补集 |
| `bin/*.mly` / `*.ml` | MTL 语法、翻译规则、`swipl` 调用 |
| `MTL2PL/generated/*.pl` | 4025 个真实生成程序（挑三个不同算子看） |
| `pycode/*.py` | 事实、查询、题面三段流水线 |
