# 医疗知识图谱多跳问答（Drowzee 风格）代码逐行详解指南

---

## 0. 新手前置知识（先看懂整体在干什么）

在逐行看代码之前，先花 2 分钟理解这套项目的核心概念：

1. **知识图谱（Knowledge Graph, KG）**：
    本质上是一张巨大的“关系网”，由无数条 **`(主体, 关系, 客体)`** 组成（也叫三元组）。

    * 例如：`(糖尿病, 并发症, 糖尿病肾病)`。

2. **单跳 vs 多跳（Multi-hop）**：
    * **单跳**：直接查表就能回答，比如“糖尿病的并发症是什么？”。
    * **多跳**：需要拐弯推理才能回答，比如已知 `A 的并发症是 C`，`C 的并发症是 B`，推导出 `A 可能间接并发 B`。

3. **Prolog 是什么？**
    一种**逻辑编程语言**。你只需要给它喂两样东西：

    * **事实（Facts）**：比如 `complication('id_A', 'id_C').`（表示 A 的并发症是 C）。
    * **规则（Rules）**：比如 `trans_complication(A, B) :- complication(A, C), complication(C, B).`（`:-` 读作“如果”，逗号读作“并且”）。
    * 然后你问 Prolog：“有哪些满足 `trans_complication` 的 `(A, B)`？”，它会自动帮你把所有符合逻辑的组合全部推算出来。

4. **整体流水线（7 个文件的分工）**：
    * **基础工具层**：
        * `kg_graph.py`：把本地的 Excel 医疗数据读进内存，变成一张方便查询的图。
        * `json_io.py`：负责把最终结果漂亮地保存成 `.json` 文件。
    * **配置中心**：
        * `_config.py`：存放所有路径、中英文关系映射表、推理规则清单和数量上限。
    * **执行流水线（按顺序运行）**：
        * `p01_export_facts_2.py`（Step 0）：把图谱里的关系导出成 Prolog 事实库 `facts.pl`。
        * `p02_gen_rules.py`（Step 1-a）：自动生成 Prolog 推理规则文件 `rules.pl`。
        * `p03_prolog_inference.py`（Step 1-b）：调用 SWI-Prolog 软件跑推理，并把推理出来的证据链补全，存成 JSON。
        * `p04_question_gen.py`（Step 2-a）：用中文模板把推理结果包装成“是/否”问答题。
        * `p05_benchmark_gen.py`（Step 2-b）：按领域和规则均匀抽样、去重，打包成最终的评测数据集 `final_dataset.json`。

---

## 1. `kg_graph.py` —— 知识图谱内存加载器

这个文件负责把 `kb-data` 文件夹下 15 个子图里的 Excel 表格（`entity.xlsx` 实体表、`term.xlsx` 别名表、`relation.xlsx` 关系表）全部读入内存，封装成一个 `KG` 类供后续脚本调用。

### 1.1 导入模块与全局常量（第 1–26 行）

```python
# -*- coding: utf-8 -*-
import os
import openpyxl

DEFAULT_KB_ROOT = os.path.abspath(
    os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", "..", "..", "kb-data", "kb-data")
)
VALID_STATUS = "1"
```

* **`import os`**：Python 内置模块，用于处理文件路径和文件夹操作。
* **`import openpyxl`**：第三方库，专门用来读取 `.xlsx` 格式的 Excel 文件。
* **`DEFAULT_KB_ROOT`**：计算默认的数据根目录。`__file__` 是当前脚本路径，`os.path.dirname` 取它所在的文件夹，连续三个 `".."` 表示往上退三级目录，再进入 `kb-data/kb-data`，最后用 `os.path.abspath` 转成绝对路径。
* **`VALID_STATUS = "1"`**：约定 Excel 表里 `status` 列等于 `"1"` 的行才是有效数据（丢弃草稿或已删除数据）。

### 1.2 辅助函数（第 29–54 行）

```python
def _rows(path):
    wb = openpyxl.load_workbook(path, read_only=True, data_only=True)
    try:
        ws = wb[wb.sheetnames[0]]
        it = ws.iter_rows(values_only=True)
        header = [str(c).strip() if c is not None else "" for c in next(it)]
        for row in it:
            yield dict(zip(header, row))
    finally:
        wb.close()
```

* **`_rows(path)`**：一个**生成器函数**（因为用了 `yield`），用来一行一行地读取 Excel，省内存。
    * `read_only=True`：只读模式，读大 Excel 速度极快且不占内存；`data_only=True`：如果单元格是公式，只取计算后的值。
    * `ws = wb[wb.sheetnames[0]]`：选中 Excel 的第一个工作表（Sheet）。
    * `it = ws.iter_rows(values_only=True)`：创建一个按行遍历的迭代器，只返回单元格的值。
    * `header = [...]`：用 `next(it)` 取出第一行作为表头，把每个列名转成字符串并去掉前后空格（`.strip()`）。
    * `yield dict(zip(header, row))`：把表头和当前行的数据两两配对成字典（例如 `{"entity_id": "001", "entity_name": "感冒"}`），每次吐出一行。
    * `finally: wb.close()`：无论中途是否报错或提前结束，最后一定关闭 Excel 文件，防止内存泄漏。

```python
def _s(value):
    return "" if value is None else str(value).strip()

def _norm_name(value):
    name = _s(value)
    if "\\" not in name:
        return name
    for raw, fixed in (("\\[", "["), ("\\]", "]"), ("\\,", ","), ("\\_", "_")):
        name = name.replace(raw, fixed)
    return name.replace("\\", "").strip()
```

* **`_s(value)`**：安全转字符串工具。如果单元格是空的（`None`），返回空字符串 `""`；否则转字符串并去空格。
* **`_norm_name(value)`**：清洗实体名称。原始表里有些名字带反斜杠转义符（如 `干燥综合征\[舍格伦\]`），这里把 `\[` 替换回 `[` 等，最后删掉多余的反斜杠。

### 1.3 `KG` 类的初始化与数据加载（第 57–125 行）

```python
class KG:
    def __init__(self, kb_root=DEFAULT_KB_ROOT, subgraphs=None, strict=True, verbose=True):
        self.kb_root = os.path.abspath(kb_root)
        self.entities = {}        # 存实体：eid -> (名字, 类型标签, 所属子图)
        self.out = {}             # 存出边：sid -> [(关系名, oid, 关系id, 所属子图), ...]
        self.terms = {}           # 存别名：eid -> [别名1, 别名2, ...]
        self._entities_by_tag = {} # 缓存：按类型标签分组的实体
        self._rel_index = {}      # 缓存：倒排索引（客体 -> 主体列表）
        self.dropped_edges = 0    # 记录被丢弃的无效边数量
        self.edge_count = 0       # 记录有效边总数
        self._load(subgraphs, strict, verbose)
```

* **`__init__`**：构造函数，初始化各种空字典后，立刻调用 `self._load(...)` 开始读表。

**`_load` 方法分三轮遍历所有子图文件夹：**

1. **第一轮：读 `entity.xlsx`**
    * 检查 `status == "1"` 且 `entity_id` 不为空。
    * 存入 `self.entities[eid] = (清洗后的名字, entity_tag, 子图名)`。

2. **第二轮：读 `term.xlsx`**（同义词/别名）
    * 如果别名不为空且和主名不同，就用 `self.terms.setdefault(eid, [])` 放进列表里（并去重）。

3. **第三轮：读 `relation.xlsx`**（核心关系边）
    * 取出主体 `sid`、客体 `oid`、关系名 `rel`。
    * **`if strict and (sid not in self.entities or oid not in self.entities):`**：严格模式下，如果一条边的起点或终点在实体表里找不到，就丢弃它（`dropped_edges += 1`），保证图谱里没有“悬空”的节点。
    * 存入邻接表 `self.out.setdefault(sid, []).append((rel, oid, rid, sg))`。

4. **打印统计信息**：如果 `verbose=True`，在终端打印加载了多少实体、关系、别名。

### 1.4 `KG` 类的查询方法（第 128–173 行）

* **`name(eid)` / `tag(eid)` / `subgraph(eid)`**：根据实体 ID，分别从 `self.entities` 中查出它的名称、类型标签（如 `C013` 代表手术）、所属子图（如 `disease` 疾病子图）。
* **`out_edges(eid)`**：返回从 `eid` 出发的所有边。
* **`objs(eid, rel)`**：**一跳查询**。找出所有满足 `eid --[rel]--> obj` 的客体 ID，保持原顺序并去重。
* **`objs_multi(eid, rels)`**：同时查多个关系的客体并合并去重。
* **`relation_ids(sid, rel, oid)`**：查出某条具体边在原 Excel 里的 `relation_id`，用于后续生成**可溯源的证据链**。
* **`rel_index(rel, root_tag=None)`**：**懒加载倒排索引**。平时不建，第一次调用时才构建 `客体 -> [主体列表]` 的字典并缓存到 `self._rel_index` 里，方便反向查找。
* **`entities_by_tag(tag)`**：同样是懒加载缓存，返回所有属于某个类型标签的实体 ID 集合。

---

## 2. `json_io.py` —— JSON 文件写出工具

这个文件把 Python 的列表/字典写成人类容易阅读的 `.json` 文件（每条数据缩进 4 空格，中文不转义成 `\u4e2d\u6587`）。

### 2.1 路径工具（第 22–34 行）

* **`_ensure_dir(path)`**：取出文件所在的文件夹路径，如果文件夹不存在就自动创建（`os.makedirs(..., exist_ok=True)`）。
* **`_base(path)`**：把路径末尾的 `.jsonl` 或 `.json` 去掉，方便统一拼上 `.json` 后缀。

### 2.2 `JsonArrayWriter` 类（第 37–69 行）
这是一个**流式写入器**（适合写入几十万条数据而不爆内存）：

* **`__init__`**：打开文件，先写一个开头的 `[\n`，记录 `self._first = True`（标记是不是第一条数据）。
* **`write(record)`**：
    * `json.dumps(record, ensure_ascii=False, indent=self.indent)`：把一条字典转成带缩进的 JSON 字符串。
    * `block.split("\n")`：给每一行前面再整体加上 4 个空格缩进（注释特别提醒：不能用 `splitlines()`，因为特殊 Unicode 换行符会破坏 JSON 结构）。
    * 如果不是第一条数据，先写一个逗号和换行 `,\n`，再写入当前数据块。

* **`close()`**：写入结尾的 `\n]\n` 并关闭文件。
* **`__enter__` / `__exit__`**：Python 上下文管理器协议，让你能用 `with JsonArrayWriter(...) as w:` 语法，离开 `with` 块时自动调用 `close()`。

### 2.3 一次性写入函数（第 73–83 行）

* **`dump_json(records, path, indent=4)`**：数据量不大时，直接用标准库 `json.dump` 一次性把整个列表写进文件。
* **`dump_all(records, base_path, indent=4)`**：给 `base_path` 加上 `.json` 后缀，调用 `dump_json` 并返回文件路径列表。

---

## 3. `_config.py` —— 全局配置与规则字典

这是整个多跳项目的“总控台”。

### 3.1 路径配置（第 18–31 行）
```python
KB_ROOT = "../../kb-data/kb-data"
BASE = os.path.dirname(os.path.abspath(__file__))
BUILD_DIR = os.path.join(BASE, "build")
PROLOG_DIR = os.path.join(BUILD_DIR, "prolog")
FACTS_FILE = os.path.join(PROLOG_DIR, "facts.pl")
...
DATASET_DIR = os.path.abspath(os.path.join(BASE, "..", "output", "multihop"))
```

* 所有中间产物（Prolog 文件、推理中间 JSON、生成的未抽样问题）都统一放在 `build/` 目录下，保持代码目录整洁。
* 最终交付的基准集放在上一级目录的 `output/multihop` 里。

### 3.2 关系名 → Prolog 谓词映射（第 35–76 行）

* **`PREDICATES`**：字典。因为 Prolog 不支持直接用中文当谓词名，这里把中文关系（如 `"并发症"`）映射成纯英文的 `(ASCII谓词名, 中文标签)`，如 `("complication", "并发症")`。
* **`PRED_ZH` 和 `PRED_BY_NAME`**：用字典推导式生成的反向查找表：
    * `PRED_ZH["complication"]` -> `"并发症"`
    * `PRED_BY_NAME["complication"]` -> `"并发症"`

* **`SPLIT_BY_TAG`**：特殊拆分规则。
    * 同样叫 `"适应症"`，如果主体是药品，它是“药品适应症”；如果主体是手术（标签 `C013`），这里把它单独拆成谓词 `indication_of_surgery`（手术适应证），防止后面生成问句时牛头不对马嘴。
    * 后面的 `for` 循环把拆出来的新谓词也补充注册进 `PRED_ZH` 和 `PRED_BY_NAME`。

### 3.3 四大逻辑推理规则集合（第 78–123 行）
这里定义了 Drowzee 论文中的 4 种**蜕变关系（Metamorphic Relations）**：

1. **`TRANSITIVE_SET`（传递性）**：`A->C` 且 `C->B` 推出 `A->B`。
    * 默认只保留 `["complication"]`（间接并发症），因为医学上大多数关系不能随便传递。
    * `TRANSITIVE_FAITHFUL` 包含了所有谓词，供命令行传 `--all-transitive` 时复刻原论文用。

2. **`COMPOSITE_SET`（汇聚性/共同点）**：`A->C` 且 `B->C` 推出 `A 和 B 有相同的 C`。
    * 包含并发症、典型症状、治疗药品等 7 个关系（例如两种病有相同的典型症状）。

3. **`INVERSE_PAIRS`（反向关系）**：已知 `B->A`，反过来问 `A->B`。
    * 例如原图有 `疾病 -[治疗药品]-> 药品`，这里定义反向谓词 `treated_by_drug`（注意代码中元组是 `(原谓词, 新反向谓词)`）。

4. **`NEGATION_SET`（否定/封闭世界假设）**：图谱里查不到 `A->B`，就认为“A 不包含 B”。
    * 只对 `["drug_product", "active_ingredient"]`（成品药、有效成分）启用，因为这两类数据相对完整，“没写”大概率是真的“没有”。

### 3.4 规模控制与 SWI-Prolog 路径（第 125–134 行）

* **`*_LIMIT`**：防止 Prolog 推理出几百万条结果把硬盘撑爆，每种规则设了上限（如 20000 条、3000 条）。
* **`SWIPL`**：优先读取系统环境变量 `SWIPL`，没设置就默认使用 Windows 下的安装路径 `D:\Program Files (x86)\swipl\bin\swipl.exe`。

---

## 4. `p01_export_facts_2.py` —— Step 0 导出 Prolog 事实库

**作用**：把 `KG` 里的所有有效边，写成 Prolog 能看懂的 `facts.pl`。

```python
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__), '..')))
from core import KG
from _config import FACTS_FILE, KB_ROOT, PREDICATES, SPLIT_BY_TAG
```

* **`sys.path.append(...)`**：把上一级目录加入 Python 搜索路径，这样才能 `from core import KG`。

```python
def export(kg, facts_file):
    buckets = {}   # 字典：谓词名 -> set((主体id, 客体id))
    skipped = 0
    for sid, edges in kg.out.items():
        for rel, oid, _rid, _sg in edges:
            item = SPLIT_BY_TAG.get((rel, kg.tag(sid))) or PREDICATES.get(rel)
            if item is None:
                skipped += 1
                continue
            pred = item[0]
            buckets.setdefault(pred, set()).add((sid, oid))
```

* 遍历图谱里每个节点 `sid` 的所有出边 `edges`。
* 优先查 `SPLIT_BY_TAG`（看是否需要按主体类型拆分谓词），查不到再查通用表 `PREDICATES`。
* 如果都没查到（比如“相关文献”），`skipped += 1` 跳过。
* 用 `set()` 集合存放 `(sid, oid)`，自动去重。

```python
    os.makedirs(os.path.dirname(facts_file), exist_ok=True)
    total = 0
    with open(facts_file, "w", encoding="utf-8") as f:
        f.write("%% kb-data 关系表导出，供 Prolog 推导使用（%s）\n" % os.path.basename(KB_ROOT))
        f.write(":- set_prolog_flag(encoding, utf8).\n\n")
        for pred in sorted(buckets):
            facts = buckets[pred]
            f.write("%% %s : %d facts\n" % (pred, len(facts)))
            for sid, oid in facts:
                f.write("%s('%s','%s').\n" % (pred, sid, oid))
            f.write("\n")
            total += len(facts)
```

* 打开 `facts.pl`，先写注释（Prolog 用 `%` 注释，Python 格式化字符串里 `%%` 会输出一个 `%`）和 UTF-8 编码声明。
* `sorted(buckets)` 按谓词字母序遍历（Prolog 要求同名谓词必须写在一起，不能分散）。
* 每条边写成 `谓词('主体id','客体id').` 的标准 Prolog 事实格式。
* 最后打印总条数和排名前 10 的谓词统计。

---

## 5. `p02_gen_rules.py` —— Step 1-a 生成 Prolog 推理规则

**作用**：根据 `_config.py` 里的配置，批量生成 Prolog 规则文件 `rules.pl`。

```python
def build_rules(all_transitive=False):
    transitive = TRANSITIVE_FAITHFUL if all_transitive else TRANSITIVE_SET
    blocks = []
```

* **`blocks`**：列表，用来收集一段段拼接好的 Prolog 规则文本。
* **四类规则模板生成**：
    1. **transitive**：
     ```prolog
     trans_complication(A, B) :-
         complication(A, C),
         complication(C, B),
         A \= B.
     ```
     含义：如果 A 有并发症 C，C 有并发症 B，且 A 不等于 B（`\=`），那么 A 间接并发 B。

    2. **composite**：
     ```prolog
     same_typical_symptom(A, B) :-
         typical_symptom(A, C),
         typical_symptom(B, D),
         A \= B,
         C == D.
     ```
     含义：A 有症状 C，B 有症状 D，A≠B 且 C 完全等于 D（`==`），那么 A 和 B 有相同症状。

    3. **inverse**：
     ```prolog
     treated_by_drug(A, B) :-
         treatment_drug(B, A),
         A \= B.
     ```
     含义：把 `B->A` 颠倒成 `A->B`。

    4. **negation**：
     ```prolog
     not_drug_product(A, B) :-
         \+ drug_product(A, B).
     ```
     含义：`\+` 在 Prolog 里表示“证明不了（查不到）”。
* **`main(all_transitive=False)`**：加上文件头后写入 `rules.pl`，并在终端打印各类规则的数量。
* **`if __name__ == "__main__":`**：检查命令行参数里有没有 `--all-transitive`，有就传 `True`。

---

## 6. `p03_prolog_inference.py` —— Step 1-b 调用 Prolog 推理并回填证据链

这是整个项目最核心、代码最长的脚本。它的工作流是：**写一个 Prolog 查询脚本 → 调用电脑上的 `swipl` 程序执行 → 读取输出的实体 ID 对 → 用 Python 里的 `KG` 查出中间节点和原表 `relation_id` 作为证据链 → 存成 JSON**。

### 6.1 Prolog 导出模板 `DUMP`（第 42–53 行）
```prolog
dump(File, Goal, N) :-
    open(File, write, Os, [encoding(utf8)]),
    (   findall(A-B, limit(N, call(Goal, A, B)), L) -> true ; L = [] ),
    forall(member(A-B, L), format(Os, "~w ~w~n", [A, B])),
    close(Os).
```

* 这是一段嵌入在 Python 字符串里的 Prolog 代码：
    * `call(Goal, A, B)`：执行规则查询。
    * `limit(N, ...)`：最多只取前 `N` 条结果就停手。
    * `findall(A-B, ..., L)`：把所有找到的 `(A, B)` 收集到列表 `L` 中。
    * `forall(...)`：把列表里的每一对 `A B` 按行写进输出文件 `File`。

* `dump_neg` 类似，专门用于否定推理：先从候选池 `cand(P, A, B)` 里取一对 `(A, B)`，再验证 `\+ call(P, A, B)`（确实查不到）。

### 6.2 基础工具函数（第 57–115 行）

* **`_fwd(path)`**：把 Windows 路径里的反斜杠 `\` 换成正斜杠 `/`，因为 Prolog 字符串里反斜杠会被当成转义符。
* **`_run_swipl(goal_file)`**：用 `subprocess.run` 像在命令行敲命令一样启动 `swipl`，加载 `facts.pl`、`rules.pl`、（可选的 `candidates.pl`）和查询脚本 `goal_file`，执行 `main` 并退出（`-t halt`），超时时间设为 3600 秒（1 小时）。
* **`_read_pairs(path)`**：读取 Prolog 导出的 `.txt` 文件，每行按空格拆分成 `(A, B)` 元组列表。
* **`_edge(kg, sid, rel, oid)`**：把一条边打包成字典，包含主体/客体的 ID、名字、关系名和原表 `relation_id`。
* **`_record(...)`**：把一条推理结果组装成标准 JSON 字典（包含规则类型、谓词、领域、主体、客体、证据链）。
* **`_valid(kg, a, b)`**：校验 A 和 B 都有名字且不是同一个实体。
* **`build_rev_index(kg, rel)`**：建一个反向字典 `客体 -> {主体集合}`，用来快速找传递推理的“中间桥梁 C”。

### 6.3 四类推理函数（第 119–266 行）

1. **`infer_transitive`（传递推理）**：
    * 动态生成 `goals/transitive.pl` 并运行 `swipl`。
    * 读回 `(a, b)` 后，用集合交集 `set(kg.objs(a, rel)) & set(revs[p].get(b, ()))` 找出所有满足 `a -> c -> b` 的中间节点 `c`（最多取 2 个桥梁作为证据链）。
    * 存成 `derived/transitive/<pred>.json`。

2. **`infer_composite`（汇聚推理）**：
    * 跑完 `swipl` 读回 `(a, b)` 后，用 `set(kg.objs(a, rel)) & set(kg.objs(b, rel))` 找出 A 和 B 共同指向的中间节点 `c`（最多取 3 个作为证据链）。

3. **`infer_inverse`（反向推理）**：
    * 证据链很简单，就是原图里的那条反向边 `_edge(kg, b, rel, a)`，同时额外记录原谓词 `source_predicate`。

4. **`infer_negation`（否定推理）**：
    * **为什么要先造候选对？** 因为如果让 Prolog 自己去算“所有不存在关系的实体对”，组合数量是天文数字。
    * 所以这里先用固定随机种子 `random.Random(2024)`，对每个主体随机挑最多 3 个它**没有**的客体，写成 `candidates.pl`（格式 `cand('pred','s','b').`）。
    * 再让 Prolog 用 `dump_neg` 验证这些候选对确实不在事实库里。
    * **证据链**：把 A **实际拥有**的前 5 个客体列出来，用来佐证“A 只有这些，所以不包含 B”。

---

## 7. `p04_question_gen.py` —— Step 2-a 模板生成中文是非问句

**作用**：把 `p03` 算出来的结构化推理结果，套进中文问句模板里，变成可以考大模型的“是/否”题。

### 7.1 问句模板池（第 20–56 行）

* **`TEMPLATES`**：字典。键是规则/谓词名，值是 `[(问题模板, 标准答案), ...]`。
    * `{A}` 会被替换成主体名，`{B}` 替换成客体名，`{zh}` 替换成关系中文名。
    * 例如 `("{A}的并发症是否可能继续并发{B}？", "是")`。
    * 注意 `negation` 类（如 `drug_product`）的问法是中立的（`{A}的成品药是否包括{B}？`），但答案恒为 `"否"`。

* **`COMPOSITE_TRUE` 与 `COMPOSITE_FALSE`**：
    * 对于汇聚推理（A 和 B 确实有相同症状），既准备了正面问法（“是否有相同的…？”→答“是”），也准备了反面问法（“是否完全不同？”→答“否”）。
    * **目的**：防止大模型偷懒，看到医学专有名词就无脑蒙“是”。

### 7.2 生成逻辑（第 59–99 行）

* **`build_question(record, rnd)`**：
    * 如果是 `composite`，从正面+反面模板池里随机抽一个。
    * 如果是 `transitive`，把键拼成 `trans_<pred>`；其他直接用 `<pred>` 去 `TEMPLATES` 里查。
    * 用 `.format(A=a, B=b, zh=zh)` 填入实体名，返回 `(问题, 答案)`。

* **`main(seed=42)`**：
    * 遍历 `derived/` 下的所有规则文件夹和 JSON 文件。
    * 给每条记录加上 `question`（问题）、`answer`（答案）、`q_type="yes_no"`、`hop=2`（两跳），保存到 `generated/` 目录。

---

## 8. `p05_benchmark_gen.py` —— Step 2-b 分层采样生成最终基准集

**作用**：不同疾病领域、不同推理规则生成的问题数量差异极大（有的几万条，有的几百条）。这个脚本负责**均匀抽样、去重、对齐格式**，产出最终的 `final_dataset.json`。

### 8.1 唯一 ID 生成（第 20–22 行）
```python
def _qid(*parts):
    raw = "|".join(str(p) for p in parts)
    return "dz_" + hashlib.md5(raw.encode("utf-8")).hexdigest()[:16]
```

* 把 `(规则, 谓词, 主体ID, 客体ID)` 用 `|` 拼起来，算一个 MD5 哈希值并截取前 16 位，加上前缀 `dz_`。这样只要四个要素相同，生成的 `qid` 就完全一样，天然可以用来去重。

### 8.2 分层采样与组装（第 25–83 行）

1. **分桶**：遍历 `generated/` 下的所有 JSON，按 `(rule, domain)`（例如 `("composite", "disease")`）分进 `buckets` 字典。
2. **抽样**：每个桶最多随机抽 `per_rule_domain` 条（默认 200 条），防止某个大类霸榜。
3. **过滤与去重**：
    * `if not rec.get("evidence"): continue`：没有证据链的不要。
    * `if qid in seen_qid: continue`：重复的不要。

4. **字段对齐**：
    * 上半部分字段（`qid`, `category`, `reasoning`, `subject`, `predicate`, `object`, `description`, `question`, `answer`）完全对齐 Drowzee 原论文的数据集格式。
    * 下半部分字段（`proof`, `subject_id`, `object_id`, `predicate_zh`, `q_type`, `hop`）是本项目额外保留的溯源信息。

5. **保存与统计**：
    * 调用 `json_io.py` 里的 `dump_all` 写出 `output/multihop/final_dataset.json`。
    * 在终端打印文件大小（MB）、每个 `(rule, domain)` 的条数，以及最终“是/否”答案的分布比例。

### 8.3 命令行参数支持（第 86–91 行）
```python
if __name__ == "__main__":
    per = 200
    for arg in sys.argv[1:]:
        if arg.startswith("--per-rule-domain="):
            per = int(arg.split("=", 1)[1])
    main(per_rule_domain=per)
```

* 支持在运行时自定义每个分组抽多少条，例如：`python p05_benchmark_gen.py --per-rule-domain=100`。

---

## 9. 完整运行顺序参考

如果你要在本地从头跑通这套代码，只需在终端按顺序执行以下 5 条命令：

```bash
# 1. 导出 Prolog 事实库 (build/prolog/facts.pl)
python p01_export_facts_2.py

# 2. 生成 Prolog 推理规则 (build/prolog/rules.pl)
python p02_gen_rules.py

# 3. 调用 SWI-Prolog 执行推理并回填证据链 (build/derived/)
python p03_prolog_inference.py

# 4. 套用模板生成中文是非问句 (build/generated/)
python p04_question_gen.py

# 5. 分层采样合并成最终基准集 (../output/multihop/final_dataset.json)
python p05_benchmark_gen.py --per-rule-domain=200
```
