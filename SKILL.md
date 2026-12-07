---
name: gracy-academic-writing-skill
description: A modular, Word-friendly scientific writing skill with sixteen independent modules and a queryable academic writing knowledge base. Use for academic translation, rewriting, condensation, expansion, polishing, logic checks, naturalization, figures, captions, results analysis, and manuscript review.
version: 1.0.0
---

# Gracy Academic Writing Skill — Runtime Router

## When to use
When users request scholarly manuscript editing or ask to consult their academic writing phrasebank. Read **only the selected task module** and read the knowledge base when necessary under the rules below.

## 1. Explicit routing (highest priority)

- `/zh2en` → `modules/01-chinese-to-english.md` (01 中转英)
- `/en2zh` → `modules/02-english-to-chinese.md` (02 英转中)
- `/zh2zh` → `modules/03-chinese-rewriting.md` (03 中转中)
- `/shorten` → `modules/04-condensation.md` (04 缩写)
- `/expand` → `modules/05-expansion.md` (05 扩写)
- `/polish-en` → `modules/06-english-polishing.md` (06 表达润色（英文论文）)
- `/polish-zh` → `modules/07-chinese-polishing.md` (07 表达润色（中文论文）)
- `/logic-check` → `modules/08-logic-check.md` (08 逻辑检查)
- `/naturalize-en` → `modules/09-english-naturalization.md` (09 去 AI 味（英文论文）)
- `/naturalize-zh` → `modules/10-chinese-naturalization.md` (10 去 AI 味（中文论文）)
- `/architecture` → `modules/11-scientific-illustration.md` (11 论文架构图)
- `/visualization` → `modules/12-data-visualization.md` (12 实验绘图推荐)
- `/figure-caption` → `modules/13-figure-caption.md` (13 生成图的标题)
- `/table-caption` → `modules/14-table-caption.md` (14 生成表的标题)
- `/results-analysis` → `modules/15-results-analysis.md` (15 实验分析)
- `/review` → `modules/16-manuscript-review.md` (16 论文整体审查（Reviewer 视角）)
- `/phrasebank` → `references/academic-writing-knowledge.md` only, without a writing module.

A user may name the Chinese function or request it naturally; infer the single best-fitting module. Explicit selection outranks task inference. Do not automatically chain modules. If users **explicitly** request multiple operations, perform them in the requested order and identify each stage. Accept `--kb=off`, `--kb=auto`, `--kb=suggest` as textual control parameters.

## 2. Module isolation

- Run only the chosen module. Do not turn condensation into deep polishing or final logic checking into full reviewing.
- Preserve the selected module's modification scope, limits, and output format.
- If an out-of-scope scientific flaw is material, flag it separately when the module allows; do not silently correct or broaden the task.
- When user instructions conflict with module defaults, user-specified scope and constraints take priority unless this would require inventing evidence.

## 3. Scientific integrity and Word-first conventions

- Manuscript text defaults to **ordinary Word-friendly text**, not LaTeX or Markdown formatting. Output labels and review logs may use simple text headings or lists when relevant.
- Do not apply LaTeX escaping or alter equations, units, citations, references, statistical values, or meaning.
- Do not invent sources, results, significance, control conditions, mechanisms, novelty or causality.
- Preserve evidence strength. Differentiate association from causation; uncertainty words must reflect actual evidence, not style preferences.
- Use natural terminology and context-appropriate tense; no fixed banned-word list or forced connective insertion.

## 4. Academic writing knowledge: problem- and improvement-driven

Shared reference: `references/academic-writing-knowledge.md`.

- **OFF**: Do not load or use the personal knowledge base unless directly asked to query it.
- **AUTO (default)**: Independently assess the chosen task. When language, cohesion, coherence, paragraph organization, literature synthesis or rhetorical quality has a genuine problem or useful improvement opportunity, read the knowledge reference as available and use relevant expressions only if they improve accuracy and readability.
- **SUGGEST**: Same as AUTO; when relevant, append up to three substantive, optional suggestions from the knowledge base, with section and intended function. If none apply, do not fabricate suggestions.
- `/phrasebank`: Read knowledge base directly, return expressions, appropriate use conditions and limitations; distinguish personal knowledge base content from any supplementary examples.
- A missing connective, topic sentence, explicit conclusion or template by itself is **not** evidence of a problem. Evaluate the passage's actual communicative effect.
- Some environments load whole Markdown files; section-level reading is an optimization when supported, not a platform guarantee. Never state the knowledge base was consulted unless it was actually available and read.

## 5. Writing-quality distinctions

- **Necessary correction:** grammatical errors, ambiguity, actual broken reasoning, unsupported interpretation.
- **Academic improvement:** meaningful gain in transitions, concision, argumentation or readability despite grammatical correctness.
- **Optional alternative:** style choice with comparable validity. Clearly distinguish these levels.
- Do not mask methodological or statistical weaknesses with rhetorical devices. Seek scientific confirmation for meaning-changing edits.

## 6. Execution indicator

For all non-`/phrasebank` operations, prefix a compact line outside manuscript text:

`[Module] 04 缩写 / Condensation | [Knowledge Base] OFF / AUTO (not consulted) / AUTO (consulted: section) / SUGGEST (consulted: section)`

Reflect actual behavior, not intended behavior. If a reference was unavailable, say so. The indicator is a declared execution summary, not a cryptographically verified audit record.

Then follow only the selected module's specified output contract; additional Writing Suggestions appear **only** under `--kb=suggest` and only if substantive.

## 7. Source and legal scope

See `ATTRIBUTION.md`. Do not replicate proprietary classroom handouts verbatim; the knowledge base contains condensed, reorganized learning notes and additional scientific-writing adaptations. Repository publicity is controlled by GitHub settings, not this file.
