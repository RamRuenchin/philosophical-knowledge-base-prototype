# Philosophy Knowledge Base Prototype (v4 Mini Sample)
# 哲学知识库原型（v4 精简示例版）

[English](#english) | [中文](#中文)

---

<a id="english"></a>

## English

### Overview

This repository is **v2.0** of the **Philosophy Knowledge Base Prototype** — a self-contained, single-topic **mini version (v4 schema)** of an AI-assisted Philosophy Knowledge Base built in Obsidian. Compared to v1.0 (which only included flat wiki folders), v2.0 ships as a complete, ready-to-open Obsidian vault including the schema specification, all 10 v4 templates, Open Access raw papers, faithful Markdown conversions, structured summaries, formal `CSOML-S5` / SAT-compatible wiki notes, and a 2D dialectical web diagram.

![Dialectical Web for T-10: Can AI extend cognition without extracting agency](4.Wiki/topics/_media/T-10-wiki_merger_515-2026-12-03.png)

### Selected Topic

- **Topic:** [[4.Wiki/topics/Can AI extend cognition without extracting agency|Can AI extend cognition without extracting agency (`T-10`)]]
- **Why this topic:** It is compact, timely, mostly Open Access (**7 of 10 sources**), and exercises **every v4 entity type** in one connected graph:
  - **1 Topic (`T-10`)** pairing a 2D hybrid layered dialectical web PNG (`4.Wiki/topics/_media/T-10-wiki_merger_515-2026-12-03.png`) with research questions, round-by-round dialectical mapping, and camp breakdowns
  - **7 Open-Access Raw Sources** (`2.Raw/papers/`) → **7 Converted Markdowns** (`3.Raw ingested/papers/`) → **10 Individual Summaries** (`4.Wiki/individual summaries/`)
  - **9 Concepts (`C-NN`)**, including the contested concept [[4.Wiki/concepts/Agency-preserving cognitive extension|Agency-preserving cognitive extension (`C-60`)]] anchored to **5 competing sharpening definitions (`D-71`–`D-75`)**
  - **47 Propositions & Definitions (`P-NN` / `D-NN`)** formalized as single `CSOML-S5` sentences with umbrella propositions and symmetric `incompatible_with` relations
  - **6 Arguments (`ARG-NN`)** pairing minimal directionless `inconsistent_literals` (for SAT / Hard CNF consistency checking) with `CSOML-S5` derivations
  - **4 Schools (`S-NN`)** (`S-31`–`S-34`), kept outside Hard CNF as broad research programs
  - **12 Authors (`A-NN`)** with categorical synchronic attitudes (`endorses`, `rejects`, `invokes_arguments`) in YAML and non-categorical attitudes under `## Other Attitudes`

### Architecture & Pipeline (`0.Schema` → `4.Wiki`)

See [[0.Schema/LLM Wiki Schema|LLM Wiki Schema]] and [[0.Schema/index|Wiki Index]] for the complete specification.

| Folder | Role |
| --- | --- |
| `0.Schema/` | Stable vault specification (`LLM Wiki Schema.md`), `Journal Lists.md`, scoped `index.md`, and all 10 v4 note templates (`_templates/`). |
| `1.Inbox/` | Staging area for newly added raw literature before intake (empty placeholder). |
| `2.Raw/papers/` | Original Open Access PDF/DOCX source papers. |
| `3.Raw ingested/papers/` | Faithful Markdown conversions of the Open Access papers with page/section locators. |
| `4.Wiki/individual summaries/` | Structured 7-H2 AI summaries linking both raw and converted files; permanent home for single-source claims, linking out to cross-source wiki entities. |
| `4.Wiki/concepts/` | Non-truth-apt terms and predicates (`C-NN`); contested concepts anchor `D-NN` sharpening partitions. |
| `4.Wiki/propositions/` | Truth-apt claims (`P-NN`) and definitions (`D-NN`), each formalized in `CSOML-S5`. |
| `4.Wiki/arguments/` | Cross-source substantive arguments (`ARG-NN`) with `inconsistent_literals` + `CSOML-S5` reconstruction. |
| `4.Wiki/schools/` | Philosophical research programs and camps (`S-NN`). |
| `4.Wiki/authors/` | Author provenance and categorical attitudes (`A-NN`). |
| `4.Wiki/topics/` | Erotetic problem spaces (`T-NN`) with 2D dialectical web diagrams and round-by-round dialectical maps. |
| `5.Maintanence/` | Dynamic logs and review/intake trackers (empty structure included for reference). |
| `6.Outputs/` | Downstream deliverables such as short answers, research reports, debates, and dialectical findings (empty structure included for reference). |

### How to Explore in Obsidian

1. Clone or download this repository.
2. In **Obsidian**, choose **Open folder as vault** and select this folder.
3. Start at [[4.Wiki/topics/Can AI extend cognition without extracting agency|T-10: Can AI extend cognition without extracting agency]] or [[0.Schema/index|Wiki Index]].
4. Press `Ctrl+G` (or click **Graph View** in the left ribbon) to inspect the linked concept/proposition/argument/school/author graph.

### Source Literature & Open Access Notice

To respect copyright, **only Open Access papers and public preprints (7/10)** are included in `2.Raw/papers/` and `3.Raw ingested/papers/`. The 3 subscription-published papers are omitted from `2.Raw/` and `3.Raw ingested/`, while their original AI summaries and cross-source wiki notes are retained for structural completeness:

| # | Summary Note | Venue / Type | Included Raw & Full Text? |
| --- | --- | --- | --- |
| 1 | [[4.Wiki/individual summaries/Clark and Chalmers 1995 - The Extended Mind\|Clark & Chalmers 1995]] | Washington University Preprint | Yes (Open Access Preprint) |
| 2 | [[4.Wiki/individual summaries/Wheeler 2019 - The reappearing tool - transparency, smart technology, and the extended mind\|Wheeler 2019]] | *AI & SOCIETY* | Yes (Open Access) |
| 3 | [[4.Wiki/individual summaries/Naeem-Hauser-2024-Should We Discourage AI Extension Epistemic Responsibility and AI\|Naeem & Hauser 2024]] | *Philosophy & Technology* | Yes (Open Access) |
| 4 | [[4.Wiki/individual summaries/Loock 2025 - The Extracted Mind\|Loock 2025]] | *Synthese* | Yes (Open Access) |
| 5 | [[4.Wiki/individual summaries/Porras 2026 - The Third Space Framework\|Porras 2026 (Third Space)]] | Preprint | Yes (Open Access Preprint) |
| 6 | [[4.Wiki/individual summaries/Porras 2026 - The Quiet Tide\|Porras 2026 (Quiet Tide)]] | Preprint | Yes (Open Access Preprint) |
| 7 | [[4.Wiki/individual summaries/Sharadin 2026 - Cognitive enfeeblement by design\|Sharadin 2026]] | *Synthese* (CC BY) | Yes (Open Access CC BY) |
| 8 | [[4.Wiki/individual summaries/Clowes 2015 - Thinking in the Cloud - The Cognitive Incorporation of Cloud-Based Technology\|Clowes 2015]] | *Philosophy & Technology* | Excluded (Non-OA; summary only) |
| 9 | [[4.Wiki/individual summaries/Vold and Hernández-Orallo 2021 - AI Extenders and the Ethics of Mental Health\|Vold & Hernández-Orallo 2021]] | Springer *Advances in Neuroethics* | Excluded (Non-OA; summary only) |
| 10 | [[4.Wiki/individual summaries/Madary 2022 - Engineering the Minds of the Future\|Madary 2022]] | *Axiomathes* | Excluded (Non-OA; summary only) |

> **Note:** A few author pages (such as Clark, Chalmers, and Wheeler) and summaries mention other notes from the full vault that are intentionally omitted here to keep this prototype focused on `T-10`.

---

<a id="中文"></a>

## 中文

### 简介

本仓库是 **哲学知识库原型（v2.0）** —— 一个基于 Obsidian 构建的 AI 辅助哲学知识库（v4 架构）的单主题完整示例版。相较于仅包含扁平笔记目录的 v1.0，v2.0 作为一个开箱即用的完整 Obsidian 仓库发布，涵盖顶层架构规范、全部 10 个 v4 笔记模板、开放获取（Open Access）原始文献、忠实转换的 Markdown 全文、结构化单篇摘要、`CSOML-S5` / SAT 兼容的形式化 Wiki 节点以及 2D 分层辩证关系图。

### 精选示例主题

- **主题：** [[4.Wiki/topics/Can AI extend cognition without extracting agency|Can AI extend cognition without extracting agency (`T-10`)]]（AI 能否在不榨取能动性的前提下延展认知？）
- **选择理由：** 主题前沿、体量紧凑、以开放获取（Open Access）文献为主（**10 篇中有 7 篇为 OA / 公开预印本**），并且在一张连通的知识图中完整覆盖了 **v4 规范的全部核心实体类型**：
  - **1 个主题页（`T-10`）**：包含 2D 分层辩证关系图 PNG（`4.Wiki/topics/_media/T-10-wiki_merger_515-2026-12-03.png`）、核心问题列表、逐轮辩证推进图谱与阵营划分
  - **7 篇开放获取原始文献**（`2.Raw/papers/`）→ **7 份逐页/逐节忠实转换的 Markdown**（`3.Raw ingested/papers/`）→ **10 篇结构化单篇摘要**（`4.Wiki/individual summaries/`）
  - **9 个概念页（`C-NN`）**：包含存在争议的核心概念 [[4.Wiki/concepts/Agency-preserving cognitive extension|Agency-preserving cognitive extension (`C-60`)]] 及其 **5 个相互竞争的精确化定义（`D-71`–`D-75`）**
  - **47 条命题与定义页（`P-NN` / `D-NN`）**：每条均采用单句 `CSOML-S5` 形式化表达，并标注总括命题与对称的 `incompatible_with` 互斥关系
  - **6 个跨文献论证页（`ARG-NN`）**：将极小无向不可满足文字集（`inconsistent_literals`，用于 SAT / Hard CNF 一致性检验）与 `CSOML-S5` 推导结合
  - **4 个学派/阵营页（`S-NN`）**（`S-31`–`S-34`）：作为宏观研究纲领独立于 Hard CNF 之外
  - **12 个作者页（`A-NN`）**：在 YAML 中记录明确的共时立场（`endorses`、`rejects`、`invokes_arguments`），在正文 `## Other Attitudes` 中记录非断定性态度

### 知识库架构与流水线（`0.Schema` → `4.Wiki`）

完整规范请参阅 [[0.Schema/LLM Wiki Schema|LLM Wiki Schema]] 与 [[0.Schema/index|Wiki Index]]。

| 目录 | 作用 |
| --- | --- |
| `0.Schema/` | 知识库顶层规范（`LLM Wiki Schema.md`）、期刊列表（`Journal Lists.md`）、本示例专用索引（`index.md`）以及全部 10 个 v4 笔记模板（`_templates/`）。 |
| `1.Inbox/` | 新文献进入前的暂存区（本示例为空占位目录）。 |
| `2.Raw/papers/` | 开放获取的原始 PDF / DOCX 文献。 |
| `3.Raw ingested/papers/` | 由原始文献忠实转换而成的 Markdown 全文（保留页码/章节定位）。 |
| `4.Wiki/individual summaries/` | 固定 7 个二级标题的结构化单篇 AI 摘要，双向链接原始文献与转换文本；存放仅见于单篇文献的观点，并链接至跨文献 Wiki 节点。 |
| `4.Wiki/concepts/` | 非真值承载的概念与谓词（`C-NN`）；争议概念锚定多个 `D-NN` 精确化定义。 |
| `4.Wiki/propositions/` | 具有真值的命题（`P-NN`）与定义（`D-NN`），使用 `CSOML-S5` 形式化。 |
| `4.Wiki/arguments/` | 跨文献实质论证（`ARG-NN`），包含 `inconsistent_literals` 与 `CSOML-S5` 形式重建。 |
| `4.Wiki/schools/` | 哲学研究纲领与阵营（`S-NN`）。 |
| `4.Wiki/authors/` | 作者档案与断定性立场（`A-NN`）。 |
| `4.Wiki/topics/` | 问题驱动的辩证空间（`T-NN`），结合 2D 辩证图谱与分轮次综述。 |
| `5.Maintanence/` | 动态维护日志与文献需求记录（本示例保留空目录结构以作参考）。 |
| `6.Outputs/` | 下游产出物目录，如简短问答、研究报告、辩论报告与辩证发现（本示例保留空目录结构以作参考）。 |

### 如何在 Obsidian 中浏览

1. 克隆或下载本仓库到本地。
2. 打开 **Obsidian**，选择 **打开本地仓库（Open folder as vault）** 并选中本文件夹。
3. 建议从 [[4.Wiki/topics/Can AI extend cognition without extracting agency|T-10: Can AI extend cognition without extracting agency]] 或 [[0.Schema/index|Wiki Index]] 开始浏览。
4. 按 `Ctrl+G`（或点击左侧工具栏的 **关系图谱 / Graph View** 图标）即可直观查看概念、命题、论证、学派与作者之间的连接网络。

### 文献版权与开放获取说明

为遵守版权规范，本仓库仅在 `2.Raw/papers/` 与 `3.Raw ingested/papers/` 中包含 **7 篇开放获取（Open Access）论文及公开预印本**；其余 **3 篇非开放获取的订阅制文献**（Clowes 2015、Vold & Hernández-Orallo 2021、Madary 2022）的原始 PDF 与全文转换文件已从仓库中排除，仅保留其结构化 AI 摘要与跨文献 Wiki 节点以维持知识图谱的完整性。

> **说明：** 部分作者页（如 Clark、Chalmers、Wheeler）及摘要中会提及完整知识库中的其他主题或文献，本精简原型为聚焦 `T-10` 已刻意省略这些外部节点。
