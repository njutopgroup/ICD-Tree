# AGENTS.md

本文件是 ICDTree 仓库的机器可读约定说明，供编码 Agent 与维护脚本遵循。仓库为纯 JSON Lines（`.jsonl`）数据仓库，无代码逻辑。

## 1. 仓库用途

让医学编码 Agent 沿「章 → 类目 → 亚目 → 细分」逐级定位 ICD 编码，并在每一级**只加载该级范围内的规则**，而不是一次性读取全部规则，以减少规则过多导致的灾难性遗忘或幻觉。

- `*_node_index/`：纯层级树（编码 + 名称 + 子节点列表）。
- `*_rule_index/`：与节点树同构，每个节点挂规则数组。
- 消费方式：先用 node_index 顺藤摸瓜定位候选编码，再按路径取 rule_index 对应节点的规则做校验/决策。

## 2. 目录结构与版本来源

| 目录 | 内容 | 来源版本 |
|---|---|---|
| `icd10_node_index/` `icd10_rule_index/` | ICD-10 英文 | WHO ICD-10 2019（covid-expanded）英文 ClaML |
| `node_index_zh/` `rule_index_zh/` | ICD-10 中文 | 中文 ICD-10（与 icd10 同构，章节粒度略粗） |
| `icd9_node_index/` `icd9_rule_index/` | ICD-9-CM 英文 | **ICD-9-CM v32（CMS FY2015，最终冻结版）**，含 Volume 1 疾病码与 Volume 3 手术/操作码；规则取自 CDC 官方 Tabular（Dtab12/Ptab12，FY2012 版面）与 2011 版官方编码指南 |

注意：ICD-9 部分**不是** WHO 1977 国际版，而是美国临床修改版 ICD-9-CM（v32 为 CMS 发布的最后一个版本，2015-10 起冻结，不再更新）。

## 3. 通用约定

- 所有文件为 JSONL：每行一个完整 JSON 对象，UTF-8 编码。
- **字段名（键）一律使用英文**；值按目录语种为英文或中文。
- 层级字段命名：
  - `chapter`：章标识（level_1）。
  - `sub_chapter`：3 位类目（level_2）。
  - `de_chapter`：亚目/细分（level_3、level_4）。
- 节点树中子节点列表字段为 `sub_code: [{code, name}, ...]`；叶节点 `sub_code` 为 `[]`。
- 规则节点与节点树一一对应：rule_index 的每个 `level_N.jsonl` 与 node_index 同名文件行数、编码集合完全一致（`level_0.jsonl` 与 `chapter_index.jsonl` 除外）。
- **空规则数组语义**：某节点规则数组为空（`[]`）表示「本级无附加规则」，沿祖先链向上取规则即可，**不要**假设每级必有规则。

## 4. 文件级 Schema

### 4.1 `chapter_index.jsonl`（仅 rule_index）

每行：`{"chapter": <章标识>, "sub_codes": [{"range": "001-009", "name": "..."}, ...]}`

- `chapter`：ICD-10 用罗马数字（`I`–`XXII`）；中文版用「第一章」…；ICD-9-CM 见 §5。
- `sub_codes[].range`：该章内 block（节）的编码范围；单个编码时 `range` 为单值（如 `"042"`）。
- 键名统一为 `range` / `name`（中文版同样使用英文键名）。

### 4.2 `level_0.jsonl`（仅 rule_index）

**扁平结构，一条规则一个对象**，与其他层级的嵌套结构不同：

```json
{"source": "...", "rule_type": "...", "rule_content": "...", "abstart_code": []}
```

- 存放全局通用编码原则（ICD-9-CM 为官方指南的 Structure/Conventions/General Guidelines 等；ICD-10 为通用编码原则）。
- `abstart_code` 为 `[]` 表示全局适用。
- 消费方需单独处理此文件的扁平结构（无 `chapter_rules` 等嵌套数组）。

### 4.3 `level_1.jsonl` ~ `level_4.jsonl`

节点树（node_index）：

```json
{"chapter": "1", "name": "Infectious and Parasitic Diseases", "sub_code": [{"code": "001", "name": "Cholera"}, ...]}
```

规则树（rule_index）同名字段外，规则数组字段按层级命名：

- level_1 → `chapter_rules`
- level_2 → `category_rules`
- level_3 / level_4 → `subcategory_rules`

规则对象：

```json
{"source": "ICD-9-CM v32 (CMS FY2015)", "rule_type": "exclusion", "rule_content": "...", "abstart_code": ["042"]}
```

- `abstart_code`：规则作用范围的起始编码列表。章级规则通常为该章标识本身；类目/亚目级为所属类目码。
- `rule_content` 可能含多行文本（`\n` 分隔多条目）。
- 中文版规则对象额外带 `rule_id`（数值，为源文档引用序号，**不保证唯一**，勿用作主键）。

### 4.4 `merge_path.jsonl`（仅 node_index）

每行一个**可编码末级码**（billable code）到完整路径的映射：

```json
{"code": "001.0", "name": "...", "first_chapter": "1 Infectious and Parasitic Diseases", "second_chapter": "001 Cholera", "third_chapter": "001.0 Due to Vibrio cholerae"}
```

- 路径字段最多 `first_chapter` ~ `fourth_chapter`，按该码实际深度出现；每段为 `"编码 名称"` 拼成的字符串。
- ICD-9-CM 中第 5 位细分的 `fourth_chapter` 指向其父级 4 位码标题（第 5 位在分类表中通过 fifth-digit 块定义）。

## 5. ICD-9-CM 专约定

- **章标识**（`chapter`，共 37 个）：`1`–`17`（Volume 1 疾病章）、`V`（V 码补充章）、`E`（E 码补充章）、`P0`–`P16` 及 `P3A`（Volume 3 手术/操作章，码段 00–99.99）。
- 层级：level_2 = 3 位类目（Volume 3 为 2 位类目）；level_3 = 4 位亚目；level_4 = 第 5 位细分。
- 节点总数：level_1=37，level_2=1334，level_3=8363，level_4=12507；merge_path=18449（Volume 1 可编码 14567 + Volume 3 可编码 3882）。
- `icd9_rule_index/level_0.jsonl`：35 条扁平规则，来自 2011 版 ICD-9-CM 官方编码指南（`structure` / `convention*` / `general*` / `principal_diagnosis` / `additional_diagnoses` / `outpatient` / `poa_appendix`）。
- 章级规则中 `rule_type` 为 `guideline` 的 19 条是指南第 I.C 节各章专章指南。

### rule_type 枚举

ICD-9-CM：`inclusion`（Includes 正文）、`inclusion_term`（纳入术语/同义词）、`exclusion`（Excludes）、`note`（Note/说明）、`bracket`（方括号 slanted brackets 交叉引用）、`use_additional`（Use additional code）、`code_first`（Code first underlying disease）、`code_also`（Code also）、`fifth_digit`（第 5 位细分定义块）、`guideline`（官方指南条目）、以及 level_0 的 `structure` / `convention` / `convention_intro` / `general` / `general_intro` / `principal_diagnosis` / `additional_diagnoses` / `outpatient` / `poa_appendix`。

ICD-10（英文/中文同）：`inclusion`、`exclusion`、`definition`、`note`、`coding-hint`（含 Use additional / Code first 类提示）、`introduction`、`footnote`、`chapter`、`dagger_asterisk`、`priority`、`supplementary`、`covid19`。

## 6. 校验

```bash
python .work/final_validate.py
```

对全部 6 个数据目录做解析、schema 键、ICD-9-CM 与 CMS v32 码表全覆盖、rule/node 一一对应等检查；报告写入 `.work/final_validation_report.txt`，有错时以非零码退出。修改数据后必须重跑并保证 `TOTAL ERRORS: 0`。

## 7. 维护注意

- `.work/` 为构建/校验工作目录，**不入库**（已在 `.gitignore` 排除）；其中保留源码表、解析器与中间产物，供重建使用。
- 修改任何 `*.jsonl` 后：重跑校验 → 同步更新本文件与 `README.md` 中受影响的数量/约定。
- 不要把 WHO ICD-9（1977）国际版内容混入 ICD-9-CM 目录；两者码表与规则均不同。
