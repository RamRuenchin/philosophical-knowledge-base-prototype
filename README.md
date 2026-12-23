# Philosophy Knowledge Base Prototype (v2.0 — v4 Formal Architecture)
# 哲学知识库原型（v2.0 —— v4 形式化架构精简版）

[English](#english) | [中文](#中文)

> **Companion Building Skills / 配套知识库构建技能：**
> Want to build your own Philosophy Knowledge Base with this architecture? Get the full suite of AI agent skills, subagent profiles, v4 templates, and verification scripts (with optional RAG) at **[`RamRuenchin/philosophy-knowledge-base-building`](https://github.com/RamRuenchin/philosophy-knowledge-base-building)**.
> 想用这套架构搭建自己的哲学知识库？请前往配套仓库获取完整的 AI Agent 技能、子代理配置、v4 模板与校验脚本（支持可选 RAG）：**[`RamRuenchin/philosophy-knowledge-base-building`](https://github.com/RamRuenchin/philosophy-knowledge-base-building)**。

---

<a id="english"></a>

## English

### Overview

This repository is **v2.0** of the **Philosophy Knowledge Base Prototype** — a self-contained, single-topic **mini version (v4 schema)** of an AI-assisted Philosophy Knowledge Base built in Obsidian. Compared to v1.0 (which only included flat wiki folders), v2.0 ships as a complete, ready-to-open Obsidian vault containing the schema specification, all 10 v4 note templates, Open Access raw papers, faithful Markdown conversions, structured summaries, machine-verified `CSOML-S5` formal arguments, and a 2D dialectical web diagram. To build and update your own vault using this workflow, see the companion skills repository: **[Philosophy Knowledge Base Building Skills](https://github.com/RamRuenchin/philosophy-knowledge-base-building)** (works out of the box with local search; RAG is optional).

![Dialectical Web for T-10: Can AI extend cognition without extracting agency](4.Wiki/topics/_media/T-10-wiki_merger_515-2026-12-03.png)

![Obsidian Graph View of the Philosophy Knowledge Base](docs/graph-view-preview.jpg)

---

### Core Design: Formal Argument Writing (`CSOML-S5` + Deterministic Proof Checking)

A central problem in AI-assisted philosophy wikis is that ordinary prose summaries silently blur distinctions, smuggle in unstated premises, or treat loosely similar claims across papers as identical. This knowledge base addresses that by making **formal argument reconstruction** a first-class, machine-checked contract across every summary, proposition, and cross-source argument:

1. **Unified Formal System (`CSOML-S5`):**
   Every standalone proposition (`P-NN` / `D-NN`) and argument (`ARG-NN`) is formulated in **Classical Second-Order Modal Logic with Identity and S5** (`CSOML-S5`). Every displayed formula is closed, substitution is capture-free, moving a quantifier across a modality requires an explicit Barcan / converse-Barcan premise, and instantiating a predicate quantifier with a complex open formula requires explicit comprehension.
2. **Substitution-Validity Test:**
   Validity is tested strictly by structure: replace every non-logical clause, name, and predicate with an uninterpreted symbol, and the inference must *still* follow. Whole clauses stay atomic whenever possible; internal quantificational or modal structure is exposed only where the inference requires it.
3. **Positive Atomic Lexicon & Standalone Proposition Rule:**
   - Every atom and predicate is assigned **one affirmative, connective-free English clause or template**, reused verbatim across steps. Denial is expressed strictly via `¬(φ)` — never by lexical negation (e.g. "lacks R" cannot silently do the work of `¬(has R)`), and subtle wording shifts require an explicit bridging premise.
   - Every top-level step and every `P-NN`/`D-NN` note must be **truth-apt in isolation**: dangling anaphora ("this extender", "the proposed view") are replaced with explicit subjects or bound variables.
4. **Bijective Surface Realization:**
   Arguments remain readable in English while mapping 1-to-1 to their formal syntax tree: Unicode operators (`∧`, `∨`, `→`, `↔`, `¬`, `□`, `◇`, `∀`, `∃`, `⊥`, `=`) wrap operands unambiguously in parentheses, and temporary assumptions live in indented `Assume:` subproofs with explicit discharge ranges.
5. **Deterministic Verification (`formal_arg.py`) & Reducing All Disputes to Premises:**
   Every derivation is compiled via `formal_arg.py render` and deterministically verified via `formal_arg.py check` (checking `PL`, `S5`, `Nec`, natural deduction, identity, `RAA`, and second-order rules with side conditions). Crucially, **even an initially invalid prose argument is transformed into a deductively valid one by explicitly adding the bridging premises required for validity**, marked `(implicit)` and kept strictly separate from `Source:`-cited claims. Because every reconstructed argument is deductively valid, **all philosophical disputes are systematically reduced to disputes about premises** — rejecting a conclusion always pinpoints at least one explicit (or surfaced implicit) premise that must be contested.
6. **Directionless Inconsistency Core vs. Dialectical Usage (SAT / Hard CNF Boundary):**
   The logical core of an argument (`ARG-NN`) is **not** a one-way derivation, but a strictly minimal, **directionless set of mutually inconsistent propositions** (stored as `inconsistent_literals` in YAML, e.g. `¬(P-298 ∧ P-299 ∧ P-300 ∧ ¬P-301)` in [[4.Wiki/arguments/Personal disintegration argument for extracted cognition|ARG-62]]). This logical core is kept strictly separate from **how philosophers use that inconsistency** (recorded under `## Usage in Literature`): one philosopher may deploy the set to argue for a conclusion, while another may accept the negated conclusion and run the exact same inconsistency in reverse as a *reductio* to reject a premise. Together, cross-source `propositions/` (`P-NN`/`D-NN`), directionless `arguments/` (`ARG-NN`), and categorical author attitudes (`endorses` / `rejects`) compile into **Hard CNF** for automated SAT consistency checking — while broad research programs (`schools/`), `plausibility`, and `## Other Attitudes` remain outside Hard CNF.

---

### How the Vault Is Updated: The Staged Multi-Agent Pipeline

In the full knowledge base, new literature enters through a strict, staged update workflow designed to prevent hallucination, terminology drift, and concurrent merge conflicts:

1. **Intake & Deduplication (`1.Inbox/` → `2.Raw/`):**
   Incoming files are hashed (`sha256`), inspected only via identifying pages/metadata, checked against the canonical Source Registry in `0.Schema/index.md` to catch duplicates, canonically renamed (`Author-Year-Title-Venue.ext`), and routed into `papers/`, `books/`, `collections of paper/`, `classics/`, or `raw encyclopedia and research/`.
2. **Faithful One-Time Conversion (`2.Raw/` → `3.Raw ingested/`):**
   Each non-duplicate source is converted once into faithful, page/section-anchored Markdown (`3.Raw ingested/`). Downstream workers never re-OCR or re-parse raw PDFs; every summary preserves dual provenance links (`source_pdf` and `converted_markdown`).
3. **Draft in Isolation (`4.Wiki/individual summaries/`):**
   A dedicated source worker summarizes each work **in complete isolation**, reading *only* the assigned converted source. This prevents existing vault terminology from distorting the author's actual claims. Every argument in `## Arguments` is compiled and verified with `formal_arg.py` before the worker ever looks at `4.Wiki/`.
4. **Semantic Alignment & Candidate Drafting (`4.Wiki/`):**
   Only *after* the isolated summary passes validation does the worker search `4.Wiki/` via semantic/keyword RAG (`philosophy-rag`). Formal entries are aligned **only when truth conditions are identical and theoretical terms are compatible**; author-specific strength, scope, or terminology is preserved as single-source material or as a distinct sharpening definition (`D-NN`). Cross-source proposals (bridging ≥ 2 sources or completing a sharpening partition) are written to isolated candidate bundles and checked with `formal_arg.py check`.
5. **Sequential FIFO Wiki Merge & Final Reconciliation:**
   While source workers run in parallel, **only one sequential merger** edits live cross-source pages in `4.Wiki/` (applying validated candidate bundles in FIFO order), preventing ID collisions and graph drift. Finally, a reconciliation pass links `## Relevant Literature` across summaries, runs whole-vault structural validation (`kb_engine.py --v4-only`) and `formal_arg.py check`, updates `0.Schema/index.md` and `5.Maintanence/log/`, and refreshes semantic search embeddings.

---

### Selected Sample Topic (`T-10`)

- **Topic:** [[4.Wiki/topics/Can AI extend cognition without extracting agency|Can AI extend cognition without extracting agency (`T-10`)]]
- **What's inside this mini vault:**
  - **1 Topic (`T-10`)** + 2D hybrid layered dialectical web PNG (`4.Wiki/topics/_media/T-10-wiki_merger_515-2026-12-03.png`)
  - **4 CC BY 4.0 Open-Access Raw Sources** (`2.Raw/papers/`) → **4 Converted Markdowns** (`3.Raw ingested/papers/`) → **10 Individual Summaries** (`4.Wiki/individual summaries/`, with publisher/archive links replacing raw & converted files for the 6 non-CC-licensed works)
  - **9 Concepts (`C-NN`)**, including contested concept [[4.Wiki/concepts/Agency-preserving cognitive extension|Agency-preserving cognitive extension (`C-60`)]] with **5 competing sharpening definitions (`D-71`–`D-75`)**
  - **47 Propositions & Definitions (`P-NN` / `D-NN`)** in `CSOML-S5`
  - **6 Cross-Source Arguments (`ARG-NN`)** (`ARG-62`–`ARG-66`, `ARG-1724`) with `inconsistent_literals` + `CSOML-S5` proofs
  - **4 Schools (`S-NN`)** (`S-31`–`S-34`) & **12 Authors (`A-NN`)**
  - **Full Schema & Templates:** [[0.Schema/LLM Wiki Schema|LLM Wiki Schema]], [[0.Schema/Journal Lists|Journal Lists]], scoped [[0.Schema/index|Wiki Index]], and all 10 v4 templates in `0.Schema/_templates/`

### Folder Map

| Folder | Role |
| --- | --- |
| `0.Schema/` | Stable vault schema (`LLM Wiki Schema.md`), `Journal Lists.md`, scoped `index.md`, and all 10 v4 note templates (`_templates/`). |
| `1.Inbox/` | Staging area for newly added raw literature before intake (empty placeholder). |
| `2.Raw/papers/` | Original Open Access PDF/DOCX source papers. |
| `3.Raw ingested/papers/` | Faithful Markdown conversions of the Open Access papers with page/section locators. |
| `4.Wiki/individual summaries/` | Structured 7-H2 summaries linking raw & converted files; home for single-source claims and `CSOML-S5` reconstructions. |
| `4.Wiki/concepts/` | Non-truth-apt terms/predicates (`C-NN`); contested concepts anchor `D-NN` sharpening partitions. |
| `4.Wiki/propositions/` | Truth-apt claims (`P-NN`) and definitions (`D-NN`), each one closed `CSOML-S5` sentence. |
| `4.Wiki/arguments/` | Cross-source arguments (`ARG-NN`) pairing `inconsistent_literals` with `CSOML-S5` derivations. |
| `4.Wiki/schools/` | Philosophical research programs and camps (`S-NN`, outside Hard CNF). |
| `4.Wiki/authors/` | Author provenance and categorical synchronic attitudes (`A-NN`). |
| `4.Wiki/topics/` | Erotetic problem spaces (`T-NN`) with 2D dialectical web diagrams and round-by-round dialectical maps. |
| `5.Maintanence/` | Dynamic logs and review/intake trackers (empty structure included for reference). |
| `6.Outputs/` | Downstream deliverables such as short answers, research reports, debates, and dialectical findings (empty structure included for reference). |

### How to Explore in Obsidian

1. Clone or download this repository.
2. Open **Obsidian** → **Open folder as vault** → select this folder.
3. Start at [[4.Wiki/topics/Can AI extend cognition without extracting agency|T-10: Can AI extend cognition without extracting agency]] or [[0.Schema/index|Wiki Index]].
4. Inspect [[4.Wiki/arguments/Personal disintegration argument for extracted cognition|ARG-62]] to see a complete `CSOML-S5` formal argument with `inconsistent_literals` and premise-rejection replies.
5. Press `Ctrl+G` (or click **Graph View** in the left ribbon) to explore the linked knowledge graph.

### Source Literature, CC BY 4.0 Attribution & Publisher Links

To strictly respect copyright and licensing terms, `2.Raw/papers/` and `3.Raw ingested/papers/` include **only the 4 articles published under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** (note: files in `3.Raw ingested/papers/` are Markdown format conversions/adaptations of the original CC BY 4.0 PDFs).

For the remaining **6 works** (3 subscription-published works + 3 preprints without an explicit CC redistribution license), the raw files and converted Markdowns are omitted and replaced with direct links to the publisher or official archive page, while their original AI summaries and cross-source wiki notes are retained for structural completeness:

| # | Summary Note | Venue / License | Full Text in Repo / Official Link |
| --- | --- | --- | --- |
| 1 | [[4.Wiki/individual summaries/Wheeler 2019 - The reappearing tool - transparency, smart technology, and the extended mind\|Wheeler 2019]] | *AI & SOCIETY* — **CC BY 4.0** | Included (`2.Raw/` + `3.Raw ingested/` Markdown conversion) · [DOI](https://doi.org/10.1007/s00146-018-0824-x) |
| 2 | [[4.Wiki/individual summaries/Naeem-Hauser-2024-Should We Discourage AI Extension Epistemic Responsibility and AI\|Naeem & Hauser 2024]] | *Philosophy & Technology* — **CC BY 4.0** | Included (`2.Raw/` + `3.Raw ingested/` Markdown conversion) |
| 3 | [[4.Wiki/individual summaries/Loock 2025 - The Extracted Mind\|Loock 2025]] | *Synthese* — **CC BY 4.0** | Included (`2.Raw/` + `3.Raw ingested/` Markdown conversion) |
| 4 | [[4.Wiki/individual summaries/Sharadin 2026 - Cognitive enfeeblement by design\|Sharadin 2026]] | *Synthese* — **CC BY 4.0** | Included (`2.Raw/` + `3.Raw ingested/` Markdown conversion) |
| 5 | [[4.Wiki/individual summaries/Clark and Chalmers 1995 - The Extended Mind\|Clark & Chalmers 1995/1998]] | *Analysis* (OUP) / Preprint (no CC license) | Omitted — [Publisher Page (DOI: 10.1093/analys/58.1.7)](https://doi.org/10.1093/analys/58.1.7) |
| 6 | [[4.Wiki/individual summaries/Porras 2026 - The Third Space Framework\|Porras 2026 (Third Space)]] | PhilPapers Preprint (no CC license) | Omitted — [Official Archive Page (PORTTS-3)](https://philpapers.org/rec/PORTTS-3) |
| 7 | [[4.Wiki/individual summaries/Porras 2026 - The Quiet Tide\|Porras 2026 (Quiet Tide)]] | PhilPapers Preprint (no CC license) | Omitted — [Official Archive Page (PORTQT-2)](https://philpapers.org/rec/PORTQT-2) |
| 8 | [[4.Wiki/individual summaries/Clowes 2015 - Thinking in the Cloud - The Cognitive Incorporation of Cloud-Based Technology\|Clowes 2015]] | *Philosophy & Technology* (Springer, Non-OA) | Omitted — [Publisher Page (DOI: 10.1007/s13347-014-0153-z)](https://doi.org/10.1007/s13347-014-0153-z) |
| 9 | [[4.Wiki/individual summaries/Vold and Hernández-Orallo 2021 - AI Extenders and the Ethics of Mental Health\|Vold & Hernández-Orallo 2021]] | Springer *Advances in Neuroethics* (Non-OA) | Omitted — [Publisher Page (DOI: 10.1007/978-3-030-74188-4_12)](https://doi.org/10.1007/978-3-030-74188-4_12) |
| 10 | [[4.Wiki/individual summaries/Madary 2022 - Engineering the Minds of the Future\|Madary 2022]] | *Axiomathes* (Springer, Non-OA) | Omitted — [Publisher Page (DOI: 10.1007/s10516-021-09580-5)](https://doi.org/10.1007/s10516-021-09580-5) |

> **Note:** A few author pages (such as Clark, Chalmers, and Wheeler) and summaries mention other notes from the full vault that are intentionally omitted here to keep this prototype focused on `T-10`.

---

<a id="中文"></a>

## 中文

### 简介

本仓库是 **哲学知识库原型（v2.0）** —— 一个基于 Obsidian 构建的 AI 辅助哲学知识库（v4 架构）的单主题完整示例版。相较于仅包含扁平笔记目录的 v1.0，v2.0 作为一个开箱即用的完整 Obsidian 仓库发布，涵盖顶层架构规范、全部 10 个 v4 笔记模板、开放获取（Open Access）原始文献、忠实转换的 Markdown 全文、结构化单篇摘要、经过确定性机器校验的 `CSOML-S5` 形式化论证，以及 2D 分层辩证关系图。 如需使用这套工作流自行搭建和更新知识库，请查看配套技能仓库：**[哲学知识库构建技能（philosophy-knowledge-base-building）](https://github.com/RamRuenchin/philosophy-knowledge-base-building)**（默认本地检索即可运行，RAG 为可选项）。
![Dialectical Web for T-10: Can AI extend cognition without extracting agency](4.Wiki/topics/_media/T-10-wiki_merger_515-2026-12-03.png)

![Obsidian 关系图谱示例（Graph View）](docs/graph-view-preview.jpg)

---

### 核心设计：形式化论证重建（`CSOML-S5` 与确定性证明校验）

用 AI 整理哲学文献时，最常见的问题是自然语言摘要容易悄然偷换概念、省略隐含前提，或者把不同论文中貌合神离的命题混为一谈。本知识库通过将 **形式化论证写作（Formal Argument Writing）** 设为贯穿单篇摘要、命题页与跨文献论证页的强制契约来解决这一问题：

1. **统一形式逻辑系统（`CSOML-S5`）：**
   所有独立命题（`P-NN` / `D-NN`）与论证（`ARG-NN`）均采用 **带等词与 S5 模态的经典二阶模态逻辑（`CSOML-S5`）** 重建。所有公式必须闭合、替换无捕获；量词跨越模态算子必须显式声明 Barcan / converse-Barcan 前提；以复合开公式实例化谓词量词时必须显式给出概括公理（Comprehension）。
2. **代入有效性检验（Substitution-Validity Test）：**
   将论证中所有非逻辑子句、个体常项与谓词全部替换为无解释符号后，推理在形式上仍必须严格有效。尽量将完整子句保持为原子，仅在推理有效性必需时才展开内部量词或模态结构。
3. **肯定原子词表与独立命题规则：**
   - 每个原子与谓词只分配**唯一一句肯定的、不含逻辑联结词的英文子句或模板**并逐字复用；否定只能用 `¬(φ)` 表达，禁止用词汇否定（如用“缺乏 R”暗中充当 `¬(具有 R)`）；任何措辞强度的微妙变化都必须通过显式桥接前提说明。
   - 每条顶层步骤以及每个 `P-NN` / `D-NN` 节点都必须在脱离上下文后**独立承载真值**（禁止残留“该延展器”“上述观点”等悬空回指，必须替换为明确主语或约束变量）。
4. **双射表层实现（Bijective Surface Realization）：**
   论证既保持人类可读的受控英文，又与形式语法树严格一一对应：使用 Unicode 逻辑算子（`∧`、`∨`、`→`、`↔`、`¬`、`□`、`◇`、`∀`、`∃`、`⊥`、`=`）并对运算对象加圆括号消歧；临时假设置于缩进的 `Assume:` 子证明块中，并在块外显式注明释放（discharge）范围。
5. **确定性机器校验（`formal_arg.py`）与“一切争论归结为前提之争”：**
   每段论证都由 `formal_arg.py render` 编译并经 `formal_arg.py check` 确定性校验（覆盖 `PL`、`S5`、`Nec`、自然演绎、等词、归谬 `RAA` 及二阶量词规则及其边条件）。更重要的是，**即便原文中的论证在形式上原本无效，形式化论证写作也会通过显式补入维持有效性所需的桥接前提，将其转化为演绎有效的论证**（补入的前提一律标注 `(implicit)`，与带有精确页码的 `Source:` 文献前提严格区分）。正因每一条重建后的论证都严格有效，**所有哲学争论最终都会转化为关于前提的争论**——只要拒斥结论，就必然明确指向至少一条需要被质疑的显性或隐含前提。
6. **论证核心（无向不一致命题集）与哲学家用法的分离（SAT / Hard CNF 边界）：**
   一个跨文献论证（`ARG-NN`）的逻辑核心并非单向推导，而是一个极小的、**无方向的相互不一致命题集合**（在 YAML 中以 `inconsistent_literals` 记录，例如 [[4.Wiki/arguments/Personal disintegration argument for extracted cognition|ARG-62]] 中的 `¬(P-298 ∧ P-299 ∧ P-300 ∧ ¬P-301)`）。本架构将这一纯粹的逻辑不一致核心与**哲学家如何使用这一不一致性**（记录在正文 `## Usage in Literature` 中）严格分离：同一组不一致命题，一位哲学家可以将其正向用作推出结论的论证，另一位哲学家则可以坚持结论的否定并将其反向用作归谬（*reductio*）以拒斥某条前提。跨文献的 `propositions/`（`P-NN` / `D-NN`）、无向的 `arguments/`（`ARG-NN`）以及作者的断定性立场（`endorses` / `rejects`）共同编译为 **Hard CNF** 以支持自动化 SAT 一致性检测；而宏观研究纲领（`schools/`）、`plausibility` 与 `## Other Attitudes` 则保留在 Hard CNF 之外。

---

### 知识库更新机制：分阶段多智能体流水线

在完整知识库中，新文献通过一套严格分阶段的更新流程（`philosophy-update`）进入仓库，以避免幻觉、术语污染和并发写入冲突：

1. **入库与查重（`1.Inbox/` → `2.Raw/`）：**
   对新文件计算 `sha256` 哈希、仅检查标题页/目录等识别信息，对照 `0.Schema/index.md` 中的权威 Source Registry 查重，按统一格式重命名（`Author-Year-Title-Venue.ext`），并分类归档至 `papers/`、`books/`、`collections of paper/`、`classics/` 或 `raw encyclopedia and research/`。
2. **一次性忠实转换（`2.Raw/` → `3.Raw ingested/`）：**
   每份非重复文献只转换一次，生成带页码/章节定位的忠实 Markdown（`3.Raw ingested/`）。下游环节不再重复 OCR 或解析 PDF，每篇摘要同时保留原始文件（`source_pdf`）与转换文本（`converted_markdown`）的双重溯源链接。
3. **隔离起草（`4.Wiki/individual summaries/`）：**
   独立的文献工作智能体在**完全隔离**的状态下仅依据当前文献撰写结构化单篇摘要，防止既有知识库术语倒灌并扭曲原作者的立场与限定范围。`## Arguments` 中的每条论证都必须在接触 `4.Wiki/` 之前先通过 `formal_arg.py` 编译与校验。
4. **语义对齐与候选草稿（`4.Wiki/`）：**
   只有在隔离摘要通过校验之后，工作智能体才会调用语义/关键词检索（`philosophy-rag`）检索 `4.Wiki/`。形式化条目**仅在真值条件完全一致且理论术语兼容时**才进行对齐；作者特有的强度、作用域与术语则保留为单篇内容或独立的精确化定义（`D-NN`）。跨文献变更（连接 ≥ 2 篇文献或补全定义划分）先写入独立的候选包并经 `formal_arg.py check` 校验。
5. **串行 FIFO 合并与最终核对：**
   文献工作智能体可并行处理，但全库始终只有**唯一一个串行合并者（sequential merger）**按 FIFO 顺序将通过校验的候选包合并到 `4.Wiki/`，从源头杜绝 ID 冲突与图谱漂移。最后由协调者执行全局核对：补全摘要间的 `## Relevant Literature` 互链、运行全库结构校验（`kb_engine.py --v4-only`）与 `formal_arg.py check`、同步 `0.Schema/index.md` 与 `5.Maintanence/log/`，并更新语义检索向量索引。

---

### 精选示例主题（`T-10`）

- **主题：** [[4.Wiki/topics/Can AI extend cognition without extracting agency|Can AI extend cognition without extracting agency (`T-10`)]]（AI 能否在不榨取能动性的前提下延展认知？）
- **本精简仓库包含内容：**
  - **1 个主题页（`T-10`）** + 2D 分层辩证图谱 PNG（`4.Wiki/topics/_media/T-10-wiki_merger_515-2026-12-03.png`）
  - **4 篇 CC BY 4.0 开放获取原始文献**（`2.Raw/papers/`）→ **4 份忠实转换 Markdown**（`3.Raw ingested/papers/`）→ **10 篇结构化单篇摘要**（`4.Wiki/individual summaries/`，其余 6 篇非 CC 许可文献已替换为出版社/官方存档链接）
  - **9 个概念页（`C-NN`）**：含争议概念 [[4.Wiki/concepts/Agency-preserving cognitive extension|Agency-preserving cognitive extension (`C-60`)]] 及其 **5 个竞争性精确化定义（`D-71`–`D-75`）**
  - **47 条 `CSOML-S5` 命题与定义页（`P-NN` / `D-NN`）**
  - **6 个跨文献论证页（`ARG-NN`）**（`ARG-62`–`ARG-66`、`ARG-1724`），均含 `inconsistent_literals` 与 `CSOML-S5` 推导
  - **4 个学派页（`S-NN`）**（`S-31`–`S-34`）与 **12 个作者页（`A-NN`）**
  - **完整规范与模板：** [[0.Schema/LLM Wiki Schema|LLM Wiki Schema]]、[[0.Schema/Journal Lists|Journal Lists]]、本示例专用 [[0.Schema/index|Wiki Index]] 及 `0.Schema/_templates/` 下的全部 10 个 v4 模板

### 目录结构

| 目录 | 作用 |
| --- | --- |
| `0.Schema/` | 知识库顶层规范（`LLM Wiki Schema.md`）、期刊列表（`Journal Lists.md`）、本示例专用索引（`index.md`）以及全部 10 个 v4 笔记模板（`_templates/`）。 |
| `1.Inbox/` | 新文献进入前的暂存区（本示例为空占位目录）。 |
| `2.Raw/papers/` | 开放获取的原始 PDF / DOCX 文献。 |
| `3.Raw ingested/papers/` | 由原始文献忠实转换而成的 Markdown 全文（保留页码/章节定位）。 |
| `4.Wiki/individual summaries/` | 固定 7 个二级标题的结构化单篇摘要，双向链接原始文献与转换文本，并包含单篇 `CSOML-S5` 论证重建。 |
| `4.Wiki/concepts/` | 非真值承载的概念与谓词（`C-NN`）；争议概念锚定多个 `D-NN` 精确化定义。 |
| `4.Wiki/propositions/` | 具有真值的命题（`P-NN`）与定义（`D-NN`），每条均为闭合 `CSOML-S5` 语句。 |
| `4.Wiki/arguments/` | 跨文献实质论证（`ARG-NN`），结合 `inconsistent_literals` 与 `CSOML-S5` 形式推导。 |
| `4.Wiki/schools/` | 哲学研究纲领与阵营（`S-NN`，位于 Hard CNF 之外）。 |
| `4.Wiki/authors/` | 作者档案与共时断定性立场（`A-NN`）。 |
| `4.Wiki/topics/` | 问题驱动的辩证空间（`T-NN`），结合 2D 辩证图谱与分轮次综述。 |
| `5.Maintanence/` | 动态维护日志与文献需求记录（本示例保留空目录结构以作参考）。 |
| `6.Outputs/` | 下游产出物目录，如简短问答、研究报告、辩论报告与辩证发现（本示例保留空目录结构以作参考）。 |

### 如何在 Obsidian 中浏览

1. 克隆或下载本仓库到本地。
2. 打开 **Obsidian** → 选择 **打开本地仓库（Open folder as vault）** → 选中本文件夹。
3. 建议从 [[4.Wiki/topics/Can AI extend cognition without extracting agency|T-10: Can AI extend cognition without extracting agency]] 或 [[0.Schema/index|Wiki Index]] 开始浏览。
4. 打开 [[4.Wiki/arguments/Personal disintegration argument for extracted cognition|ARG-62]] 可直观查看包含 `inconsistent_literals`、`CSOML-S5` 推导与前提反驳的完整形式论证页。
5. 按 `Ctrl+G`（或点击左侧工具栏的 **关系图谱 / Graph View** 图标）即可查看知识网络。

### 文献版权、CC BY 4.0 署名与出版社链接说明

为严格遵守版权与许可条款，本仓库的 `2.Raw/papers/` 与 `3.Raw ingested/papers/` **仅包含 4 篇明确采用 [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) 许可发表的开放获取论文**（Wheeler 2019、Naeem & Hauser 2024、Loock 2025、Sharadin 2026；`3.Raw ingested/papers/` 中的文件为对应 CC BY 4.0 原文的 Markdown 格式转换版本）。

其余 **6 篇文献**（3 篇订阅制文献：Clowes 2015、Vold & Hernández-Orallo 2021、Madary 2022；以及 3 篇未附带明确 CC 再分发许可的预印本：Clark & Chalmers 1995/1998、Porras 2026 两篇）的原始文件与 Markdown 全文均已从仓库中移除，并在对应单篇摘要与上方表格中替换为**出版社或官方存档页面链接**，仅保留结构化 AI 摘要与跨文献 Wiki 节点以维持知识图谱完整性。

> **说明：** 部分作者页（如 Clark、Chalmers、Wheeler）及摘要中会提及完整知识库中的其他主题或文献，本精简原型为聚焦 `T-10` 已刻意省略这些外部节点。
