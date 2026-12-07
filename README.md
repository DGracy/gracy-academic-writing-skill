# Writing Lab

*Academic Writing Skill & Knowledge Base*

Created and maintained by Gracy

[Launch Prompt Builder（在线指令生成器）](https://dgracy.github.io/gracy-academic-writing-skill/builder/) · [Download Skill](https://github.com/DGracy/gracy-academic-writing-skill/archive/refs/heads/main.zip)

在线生成器需启用 GitHub Pages 后访问。

## About

Gracy's Writing Lab 是一个结合个人学习积累与科研论文写作需求的学术写作项目，包含模块化 AI 写作 Skill 和独立整理的学术写作知识库。

项目聚焦学术语言表达、逻辑组织、科研结果呈现及论文审查，并将随个人学习与科研实践持续更新。

## What's Inside

- **Academic Writing Skill**：16 个独立写作模块，覆盖论文翻译、润色、逻辑检查、科研绘图、实验分析与论文审查。
- **Academic Writing Knowledge Base**：9 个学术写作主题，涵盖常用学术表达、逻辑连接词、文献引用、论证方法及写作结构。
- **Getting Started**：ChatGPT 与 Claude 的安装教程、模块调用方式及使用示例。

## Table of Contents

- [Part I · 学术写作功能模块](#part-i)
- [Part II · 学术写作知识库](#part-ii)
- [Part III · Skill 安装与使用指南](#part-iii)
- [Part IV · 来源与致谢](#part-iv)

---

<a id="part-i"></a>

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

### 使用说明 / Usage Notes

- **缩写与扩写：** 在保留原意和核心信息的基础上调整文本长度。
- **中转中与表达润色：** 前者适用于草稿重构，后者适用于已有论文文本的表达优化。
- **逻辑检查与 Reviewer 审查：** 前者聚焦实质性逻辑与语言问题，后者从研究设计、科学价值及论文整体质量等方面进行审查。
- **实验绘图推荐与实验分析：** 前者关注数据的可视化呈现，后者关注实验结果的解释与学术表达。

具体安装方法、模块调用方式及知识库使用模式见 [Part III](#part-iii)。

<a id="part-ii"></a>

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

知识库由 Gracy 独立整理，为学术写作、修改与润色提供参考。

<a id="part-iii"></a>

## Part III：Skill 安装与使用指南 / Installation & Usage

### 安装教程 / Installation

#### 1. 下载 Skill

在 [仓库首页](https://github.com/DGracy/gracy-academic-writing-skill) 点击 **Code → Download ZIP**，解压后将目录重命名为 `gracy-academic-writing-skill`。保留 SKILL.md、modules/、references/、ATTRIBUTION.md 等文件及相对路径，再将整个文件夹压缩为 ZIP。ZIP 内应包含一层同名目录，而不是额外嵌套目录。

#### 2. ChatGPT

原生 Skills 适用于符合条件的 Business、Enterprise、Healthcare 和 Edu 账户，受工作空间设置限制。

1. 在侧边栏打开 Plugins，进入 Skills 标签页。
2. 选择 Add → Upload from your computer，上传准备好的 Skill 文件包。
3. 等待平台扫描，确认 Skill 可用。
4. 新建对话，输入“使用 gracy-academic-writing-skill，执行 /shorten --kb=off”，并粘贴待修改段落。

官方指南：[Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)。

**没有原生 Skills 入口时：使用 ChatGPT Project**

1. 新建 Project，例如 Gracy Academic Writing。
2. 将 SKILL.md 的内容复制到项目指令。
3. 将 modules/ 中所需的 Markdown 文件及 references/academic-writing-knowledge.md 上传到项目文件。若文件数量受限，可只上传当前需要的模块。
4. 在项目对话中输入模块指令，并要求根据项目文件执行。

Project 是替代工作流，不等同于原生 Skill 安装；文件检索及任务路由表现可能不同。

#### 3. Claude

1. 在 Settings → Capabilities 中启用代码执行与文件创建（部分界面显示 Create and edit files）。
2. 打开 Customize → Skills。
3. 点击 + → Create skill → Upload a skill，上传准备好的 ZIP。
4. 确认 Skill 已启用。
5. 新建对话，输入“使用 gracy-academic-writing-skill，执行 /polish-en --kb=suggest”，并粘贴英文段落。

团队或企业账户可能需要管理员启用相关权限。

官方指南：[Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)；[How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)。

#### 4. 安装后验证

- `/shorten --kb=off`：检查是否只缩写并报告字数变化。
- `/polish-en --kb=suggest`：检查是否在相关时提供知识库表达建议及来源板块。
- `/phrasebank`：检查是否可以直接查询知识库，而不改写正文。

平台界面与权限可能变化。以上步骤依据 2026 年 12 月查阅的官方文档整理，本项目尚未完成两平台的实际安装和端到端验证。仓库更新后需重新下载并按平台方式更新已安装的 Skill。

### 如何使用 Skill / How to Use

安装后，可以直接用自然语言提出需求，例如“帮我润色这段英文，重点改善句间衔接”。也可以通过在线指令生成器选择写作模块和知识库使用方式，复制生成的指令。

生成器提供两种使用方式：已安装 Skill 时生成简短指令；未安装 Skill 时生成完整写作提示词（包含模块规则，选择参考知识库时附上知识库内容）。

#### 指令调用示例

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

<a id="part-iv"></a>

## Part IV：来源与致谢

本项目的写作功能设计参考 [Leey21/awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing)，并重新组织和编写相关模块，加入独立整理的学术写作知识库。感谢原作者的贡献。详细来源与版权说明见 [ATTRIBUTION.md](ATTRIBUTION.md)。

## 测试与限制

见 [测试案例](tests/test-cases.md) 和 [评价标准](tests/evaluation-criteria.md)。知识库为 Markdown 而非向量数据库；能否按章节读取取决于 AI 客户端的文件访问能力。
