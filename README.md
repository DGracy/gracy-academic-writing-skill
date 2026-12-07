# Gracy Academic Writing Skill

面向科研论文的模块化 AI 学术写作助手。提供 **16 个独立写作模块**、一份可在 GitHub 阅读的 **学术写作知识库**，并以科学准确性和 Word 友好输出为默认原则。

> **当前状态：v1.0.0 草稿**。此分支用于审阅；尚未在特定 Skill 客户端完成端到端执行测试。

## 项目介绍 | About

本项目的设计灵感来源于 [Leey21/awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing)。参考原项目的学术写作功能设计，本项目重新组织和编写相关模块，并引入 Gracy 独立整理的学术写作知识库、统一任务路由及科学严谨性规则。

Inspired by [Leey21/awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing), this project reworks academic writing workflows and adds modular task routing, a personally curated writing knowledge base, and scientific integrity guidelines.

感谢原作者的贡献。本项目并非官方版本，不代表原作者背书。

## 主要改进 | Key Improvements

| 方面 | 原项目 | Gracy 版本 |
|---|---|---|
| 功能组织 | 写作 Prompt 集合与 Skills 推荐 | 16 个独立模块与统一路由 |
| 输出 | Word 与 LaTeX | 默认 Word 友好文本 |
| 调用 | 选择对应 Prompt | 中文自然语言与独立指令 |
| 知识资源 | 写作提示与外部 Skills 推荐 | 个人独立整理的知识库 |
| 知识库控制 | 未见本项目定义的三模式 | OFF / AUTO / SUGGEST |
| 质量控制 | 各任务约束与审稿提示 | 模块隔离、科学原意与证据强度保护 |
| 验证 | — | 测试案例与评价标准（尚未运行验证） |

## 设计原则

1. **单模块隔离：** 指定任务只运行对应模块，不擅自执行深度润色、全文审稿等其他任务。
2. **科学准确性：** 不编造文献、数据、机制或因果关系；保留限定条件与引用。
3. **问题与改进驱动：** 先评价实际表达效果，再按需从知识库寻找改进方法。没有使用模板不等于错误。
4. **Word 优先：** 论文正文为可直接复制的普通文本，不默认提供 LaTeX。
5. **透明反馈：** 报告所执行模块与知识库状态。知识库使用说明不等于模型内部过程的审计证明。

## Part I：学术写作功能模块 / Writing Modules

| 编号 | 中文标题 | 英文功能 | 调用指令 |
|---|---|---|---|
| 01 | [中转英](modules/01-chinese-to-english.md) | Chinese-to-English Translation | `/zh2en` |
| 02 | [英转中](modules/02-english-to-chinese.md) | English-to-Chinese Translation | `/en2zh` |
| 03 | [中转中](modules/03-chinese-rewriting.md) | Chinese Academic Rewriting | `/zh2zh` |
| 04 | [缩写](modules/04-condensation.md) | Condensation | `/shorten` |
| 05 | [扩写](modules/05-expansion.md) | Expansion | `/expand` |
| 06 | [表达润色（英文论文）](modules/06-english-polishing.md) | English Academic Polishing | `/polish-en` |
| 07 | [表达润色（中文论文）](modules/07-chinese-polishing.md) | Chinese Academic Polishing | `/polish-zh` |
| 08 | [逻辑检查](modules/08-logic-check.md) | Final Logic Check | `/logic-check` |
| 09 | [去 AI 味（英文论文）](modules/09-english-naturalization.md) | English Academic Naturalization | `/naturalize-en` |
| 10 | [去 AI 味（中文论文）](modules/10-chinese-naturalization.md) | Chinese Academic Naturalization | `/naturalize-zh` |
| 11 | [论文架构图](modules/11-scientific-illustration.md) | Scientific Architecture Illustration | `/architecture` |
| 12 | [实验绘图推荐](modules/12-data-visualization.md) | Scientific Data Visualization | `/visualization` |
| 13 | [生成图的标题](modules/13-figure-caption.md) | Figure Caption | `/figure-caption` |
| 14 | [生成表的标题](modules/14-table-caption.md) | Table Caption | `/table-caption` |
| 15 | [实验分析](modules/15-results-analysis.md) | Results Analysis | `/results-analysis` |
| 16 | [论文整体审查（Reviewer 视角）](modules/16-manuscript-review.md) | Manuscript Review | `/review` |

### 常见区别

- **缩写**只关注信息完整前提下的字数压缩；**表达润色**关注语言和逻辑质量。
- **中转中**可重组粗糙笔记；**中文润色**尽量保留已经写成的段落结构。
- **逻辑检查**是终稿红线核对；**Reviewer 审查**是科学研究和论文整体评价。
- **实验绘图推荐**帮助选择展示方式；**实验分析**负责审慎地解释已有结果。

## Part II：学术写作知识库 / Academic Writing Knowledge Base

打开 [完整知识库（中文说明 + 英文句式）](references/academic-writing-knowledge.md)；也可以从下表进入各章节：

| 编号 | 知识主题 |
|---|---|
| 01 | [引言写作 / Introduction](references/academic-writing-knowledge.md#01-introduction) |
| 02 | [逻辑连接词与过渡表达 / Logical Transitions](references/academic-writing-knowledge.md#02-logical-transitions) |
| 03 | [引用多篇文献 / Citing Multiple Sources](references/academic-writing-knowledge.md#03-citing-multiple-sources) |
| 04 | [学术论证 / Argumentation](references/academic-writing-knowledge.md#04-argumentation) |
| 05 | [批判性分析 / Critical Analysis](references/academic-writing-knowledge.md#05-critical-analysis) |
| 06 | [结论写作 / Conclusion](references/academic-writing-knowledge.md#06-conclusion) |
| 07 | [段落结构 / Paragraph Structure](references/academic-writing-knowledge.md#07-paragraph-structure) |
| 08 | [论文章节写作指南 / Manuscript Section Guide](references/academic-writing-knowledge.md#08-manuscript-section-guide) |
| 09 | [学术限定语与证据强度 / Hedging & Claim Strength](references/academic-writing-knowledge.md#09-hedging-claim-strength) |

知识库由 Gracy 独立整理，涵盖过渡表达、文献综合、段落组织与科研论文适配原则。它是**可选表达资源**，不是强制性评价标准。

## Part III：Skill 使用指南 / Usage

### 调用指定模块

```text
/shorten --kb=off
请将下面英文段落减少约 10 个单词，保持引用、数值和原意：

[粘贴段落]
```

```text
/polish-en --kb=suggest
请重点检查 Discussion 的句间衔接，并提供知识库中的可选表达：

[粘贴段落]
```

```text
/phrasebank
有哪些表达适合说明两篇研究在结果上存在差异？
```

这些 `/shorten` 等命令是此 Skill 定义的**文本触发指令**，不是 GitHub 或 ChatGPT 平台内置的原生命令。需要先在支持读取 Skill 文件的 AI 环境中加载 SKILL.md 后使用；在未加载 Skill 的新聊天中仅输入命令不能保证自动执行。

### 三种知识库模式

| 参数 | 行为 |
|---|---|
| `--kb=off` | 不主动读取个人知识库，仅执行任务模块 |
| `--kb=auto` | 默认；发现相关问题或明显提升空间时参考知识库，不额外输出句式教学 |
| `--kb=suggest` | 发现相关问题或提升空间时，补充 1–3 条有实际价值的表达建议，并标明知识板块 |

用户可以直接用中文说“帮我缩写”或“润色并给知识库里的表达建议”，无需记住指令。显式指令优先用于明确模块边界。

### 模块指示

正常输出正文之前，显示类似：

```text
[Module] 04 缩写 / Condensation
[Knowledge Base] OFF（未使用）
```

正文仍遵守所选模块自己的输出格式。**模块与知识库状态是执行声明，不是独立的系统审计日志。**

### 加载方法

将整个仓库目录作为一个 Skill 安装/导入到兼容的 AI 工具中，或在当前会话明确提供根目录 `SKILL.md` 与所需 `modules/` 文件。
不同 AI 工具的 Skill 安装方式并不相同，本仓库不声称所有平台都能原生识别斜杠指令。

## Part IV：来源与致谢

改编思路参考 [Leey21/awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing)。详细来源、版权边界与课堂材料说明见 [ATTRIBUTION.md](ATTRIBUTION.md)。

## 测试与限制

见 [测试案例](tests/test-cases.md) 和 [评价标准](tests/evaluation-criteria.md)。知识库为 Markdown 而非向量数据库；能否按章节读取取决于 AI 客户端的文件访问能力。
