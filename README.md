# 客群画像分析 · Customer Persona Analysis

> 引导客户一步步推导出真实目标客群，对账"以为的主力"与证据，输出带置信度的画像与可落地的营销建议。
> Guide customers to derive their real target segment step by step, reconcile assumptions with evidence, and output a confidence-labeled persona with actionable marketing recommendations.

---

## 简介 / Overview

这是一个选择式引导分析 Skill：先用一句大白话三选项确认有无销售数据、是否愿意提供；无数据/不愿提供时，先确认产品，再用八阶段选择题让客户自己拼出客群画像（含使用场景与核心痛点）；有数据时上传后走五步分析识别真实主力客群。全程每轮反思并播报剩余进度，最终输出带置信度标签的画像、结合具体产品的营销建议实例，以及带脱敏要求的复诊动作。

A choice-based guided analysis skill: a plain three-option question first checks whether sales data exists and can be provided. Without data (or if unwilling), it confirms the product, then uses an eight-stage multiple-choice chain to let the customer assemble the persona themselves (including usage scenarios and core pain points). With data, a five-step analysis after upload identifies the real core segment. Every round includes reflection and progress reporting, ending with a confidence-labeled persona, product-specific marketing examples, and follow-up actions with desensitization requirements.

## 两种语言版本 / Two language versions

本仓库提供同一 Skill 的中文与英文两个完整版本，功能一致，仅语言不同：

| 语言 | 目录 | Language | Directory |
|---|---|---|---|
| 中文 | [`skill/zh/`](skill/zh/) | English | [`skill/en/`](skill/en/) |

两版 `name` 均为 `customer-profile-analysis`、结构逐项对应，可按语言任选其一安装，不会产生两个独立 skill。固定中文标签（如 `[数据支撑]`、`待补`）在两版中保留原文，以保证输出一致性。

Both versions share the same `name` (`customer-profile-analysis`) and corresponding structure; install whichever language you need. Fixed Chinese tokens (e.g. `[数据支撑]`, `待补`) are kept verbatim in both for output consistency.

## 目录结构 / Structure

```
skill/zh/   中文版 Skill（SKILL.md + preferences.md + references/ + 商用说明.md）
skill/en/   English version (identical structure)
storefront/ 门面与说明 / storefront and documentation
```

## 能做什么 / What it does

- **通俗分流**：一个问题、三个选项，不暴露内部类型术语。
- **产品先行**：任何客户提问前先确认卖什么，产品选项只依据本次对话亲口所说的线索生成，杜绝预设污染。
- **八阶段引导链**：锚点取客户基本盘而非最近一单，显式采集使用场景与核心痛点。
- **校准反问**：八类校准把"为主/感觉/两三成"逼成数字与反例；按产品类型判别客群真伪（消耗品查复购、耐用品查持续性/转介绍/投入度/使用强度）。
- **五步数据分析**（B2）：数据概览 → 客群分层 → 主力识别 → 与预期对比 → 跑偏归因。
- **置信度标签**：A/B1/B2 各档严格标注，不混用。
- **营销建议 + 复诊**：四块营销建议含具体实例，复诊动作带最小必要字段与脱敏要求。

## 安装 / Installation

复制下方整段文字到你的 AI Agent（WorkBuddy / Claude / Codex 等）对话中发送，即可安装：

```
请安装本地 Skill 目录：<仓库路径>/skill/zh（中文）或 <仓库路径>/skill/en（英文）。
读取其中的 SKILL.md 并按说明使用。
```

Copy the block below into your AI Agent conversation to install:

```
Please install the local skill directory: <repo-path>/skill/en (English) or <repo-path>/skill/zh (Chinese).
Read its SKILL.md and follow the instructions.
```

## 署名与许可 / Credit & license

可商用、可二次修改、可翻译，须保留署名。/ Commercial use, secondary modification and translation permitted with attribution retained.

> 作者：迟青（NMO_chiqing） / Author: 迟青 (NMO_chiqing)
>
> 详见两版内的 `商用说明.md` / See `商用说明.md` in each version.
