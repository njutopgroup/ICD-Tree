# ICDTree

本仓库是一个纯 JSON Lines（JSONL）数据仓库，用于存放 **WHO ICD-10 2019 国际版**（英文 + 中文）与 **ICD-9-CM v32（CMS FY2015 最终冻结版）** 的疾病分类层级节点索引与规则索引。

设计目标是让医学编码 Agent 能够“顺藤摸瓜”地逐级查找 ICD 编码，而不是一次性记忆全部规则：Agent 在每一级只加载该范围内的规则，从而减少规则过多导致的灾难性遗忘或幻觉。

## 仓库结构

```
ICDTree/
├── icd10_node_index/      # ICD-10 层级节点索引（WHO 2019）
│   ├── level_1.jsonl      # 章（22 章）
│   ├── level_2.jsonl      # 3 位类目
│   ├── level_3.jsonl      # 4 位亚目
│   ├── level_4.jsonl      # 5 位/6 位细分
│   └── merge_path.jsonl   # 末级编码到完整路径的映射
├── icd10_rule_index/      # ICD-10 规则索引
│   ├── chapter_index.jsonl  # 章 → 节（block）范围
│   ├── level_0.jsonl      # 通用编码原则（扁平结构，一条一行）
│   ├── level_1.jsonl      # 章级规则
│   ├── level_2.jsonl      # 类目级规则
│   ├── level_3.jsonl      # 亚目级规则
│   └── level_4.jsonl      # 细分级规则
├── icd9_node_index/       # ICD-9-CM v32 层级节点索引（含 Volume 1 + Volume 3）
│   ├── level_1.jsonl      # 37 章：1–17 + V + E + P0–P16（含 P3A）
│   ├── level_2.jsonl      # 3 位类目（Volume 3 为 2 位类目）
│   ├── level_3.jsonl      # 4 位亚目
│   ├── level_4.jsonl      # 第 5 位细分
│   └── merge_path.jsonl   # 18449 个可编码末级码的路径映射
├── icd9_rule_index/       # ICD-9-CM 规则索引
│   ├── chapter_index.jsonl
│   ├── level_0.jsonl      # 2011 官方编码指南：结构/约定/通用规则（35 条，扁平结构）
│   ├── level_1.jsonl      # 章级规则（含 I.C 节各章专章指南）
│   ├── level_2.jsonl      # 类目级规则
│   ├── level_3.jsonl      # 亚目级规则
│   └── level_4.jsonl      # 第 5 位细分级规则
├── node_index_zh/         # 中文 ICD-10 节点索引（与 icd10 同构）
├── rule_index_zh/         # 中文 ICD-10 规则索引（与 icd10 同构）
└── AGENTS.md              # 字段级 schema 与维护约定（消费/修改前必读）
```

## 索引层级说明

### ICD-10（英文 / 中文同构）

- `level_1`：章；英文版 `chapter` 为罗马数字 `I`–`XXII`，中文版为「第一章」…。
- `level_2`：3 位类目，字段 `sub_chapter`。
- `level_3` / `level_4`：4 位亚目、5/6 位细分，字段 `de_chapter`。
- `merge_path.jsonl`：末级编码到 `章 → 类目 → 亚目 → 细分` 完整路径的快速映射。

### ICD-9-CM

- `level_1`：37 个章 = Volume 1 的 17 个数字章 + `V`（V 码补充章）+ `E`（E 码补充章）+ Volume 3 的 `P0`–`P16`（含 `P3A`，手术/操作码 00–99.99）。
- `level_2`：3 位类目（Volume 3 为 2 位类目），字段 `sub_chapter`。
- `level_3`：4 位亚目，字段 `de_chapter`。
- `level_4`：第 5 位细分，字段 `de_chapter`。
- `merge_path.jsonl`：18449 个可编码（billable）末级码的路径映射 = Volume 1 的 14567 + Volume 3 的 3882。

## 规则索引说明

规则树与节点树同构、逐行对应。每个 `level_N.jsonl` 中的节点带一个规则数组：

- level_1 → `chapter_rules`；level_2 → `category_rules`；level_3 / level_4 → `subcategory_rules`。
- 规则数组为空表示“本级无附加规则”，沿祖先链向上取即可——很多类目本身没有 inclusion/exclusion，属正常情况。

规则对象统一为：

```json
{
  "source": "ICD-9-CM v32 (CMS FY2015)",
  "rule_type": "exclusion",
  "rule_content": "...",
  "abstart_code": ["042"]
}
```

常见 `rule_type`：`inclusion` / `inclusion_term`（纳入）、`exclusion`（排除）、`note`（说明）、`use_additional` / `code_first` / `code_also`（编码提示）、`fifth_digit`（第 5 位定义块，仅 ICD-9-CM）、`guideline`（官方指南条目，仅 ICD-9-CM）等；完整枚举见 `AGENTS.md`。

两个例外文件：

- `chapter_index.jsonl`：章 → 节范围索引，键为 `range` / `name`。
- `level_0.jsonl`：**扁平结构**（一条规则一个对象，无嵌套数组），存放全局通用编码原则；ICD-9-CM 为 2011 版官方编码指南的 Structure / Conventions / General Guidelines 等 35 条。

## 数据格式

所有索引文件均为 **JSON Lines（`.jsonl`）**，UTF-8，每行一个独立 JSON 对象：

```python
import json

with open('icd9_rule_index/level_2.jsonl', encoding='utf-8') as f:
    for line in f:
        row = json.loads(line)
        print(row['sub_chapter'], row['name'], row['category_rules'])
```

## 数据来源

- **ICD-10 英文**：WHO ICD-10 2019（covid-expanded）英文 ClaML。
- **ICD-10 中文**：中文 ICD-10 分类资料整理。
- **ICD-9-CM 码表**：CMS ICD-9-CM v32（FY2015）诊断码表 + Volume 3 手术码表（最终冻结版，2015-10 起不再更新）。
- **ICD-9-CM 规则**：CDC 官方 Tabular List（Volume 1 / Volume 3，FY2012 版面 RTF）中的 Includes / Excludes / Note / Code first / Use additional 等，以及 2011 版 *ICD-9-CM Official Guidelines for Coding and Reporting*。

注意：ICD-9 部分采用美国临床修改版 ICD-9-CM，而非 WHO 1977 国际版；两者码表和规则不同，请勿混用。

## 校验

```bash
python .work/final_validate.py
```

对全部 6 个数据目录做 JSONL 解析、schema 键检查、ICD-9-CM 与 CMS v32 码表全覆盖核对、规则树与节点树一一对应检查；应输出 `TOTAL ERRORS: 0`（详细报告见 `.work/final_validation_report.txt`）。

## 许可证与使用注意

ICD-10 数据内容来自世界卫生组织（WHO）官方出版物，使用时需遵守 WHO 的版权与引用要求；ICD-9-CM 为美国政府公开发布物。本仓库仅做结构化整理，便于编码 Agent 和消费程序使用。
