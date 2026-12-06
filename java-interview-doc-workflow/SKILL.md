---
name: java-interview-doc-workflow
description: 组织 Java 面试专题的选题、逐篇整理与交付，并提供在对话中直接修改面试材料时适用的维护规则。
---

按专题推进时执行「专题整理」。在对话中直接新增、修改或整理指定文档时，执行「日常文档维护」。

# 1 公共说明

以下要求适用于专题整理和日常文档维护。

## 1.1 查阅与维护跨专题公共规则

1. 开始整理专题前，以及每次新增或修改 Java 面试材料文档前，按[跨专题公共规则维护](/C:/Users/Administrator/.codex/skills/java-interview-cross-topic-rules/SKILL.md:7)查阅适用规则。

2. 每次修改文档时，核对本次修改是否影响跨专题公共规则，并维护受影响的条目。

## 1.2 独立判断与正确性核验

每步操作都须按[独立判断与正确性核验](/C:/Users/Administrator/.codex/skills/java-interview-fact-check/SKILL.md:7)核对该步涉及的题目、材料和结论。

## 1.3 记录 Skill 执行情况

每次调用 Skill 时，按[记录 Skill 执行情况](/C:/Users/Administrator/.codex/skills/java-interview-skill-log/SKILL.md:6)登记。

## 1.4 同步目录名称中的题数

1. 首次确认《问题清单》，或确认新增、删除、调整题目归属后，在本次修改中核对受影响目录的题数。
2. 新增、删除或移动文件后，在本次修改中核对文件变动是否影响题数。跨目录移动时，同时核对原目录和目标目录。
3. 按[专题划分与公共说明中的目录题数命名规则](/C:/Users/Administrator/.codex/skills/java-interview-topic-organization/SKILL.md:77)更新受影响的目录名。目录改名后，同步更新导航和引用，并验证链接能定位到原来的内容。

# 2 专题整理

各阶段遵守[公共说明](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:8)。

## 2.1 选择整理方式

用户已说明是否拆分专题时，按其选择进入对应步骤。尚未说明时，单独问“本轮需要先拆分专题吗？”

### 2.1.1 需要拆分专题

1. 用户选择拆分且尚未给出路径时，单独问“本轮要对哪个文件夹下的文档进行专题拆分？”
2. 用户已给出拆分路径时，展示完整路径，请用户核对。
3. 用户确认拆分目录后，按功能职责划分模块，再根据模块内的主问题确定专题及其阅读顺序。具体执行[专题划分与公共说明](/C:/Users/Administrator/.codex/skills/java-interview-topic-organization/SKILL.md:7)。
4. 完成后，进入[确认本轮专题目录](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:58)，从实际专题目录中确认本轮要整理的专题。

### 2.1.2 跳过专题拆分

用户已选择专题整理或单独整理指定文档时，直接进入对应步骤。尚未选择时，单独问“本轮要进行专题整理吗？”

- 用户选择整理专题时，进入[确认本轮专题目录](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:58)，单独询问要整理的专题目录。
- 用户选择跳过专题整理时，单独问“本轮要单独整理指定文档吗？可以指定一篇或多篇。”
- 用户选择单独整理时，按已指定的文档逐篇执行[单篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:6)。尚未指定文档时，先请用户给出文件名或路径。
- 用户也选择跳过单独整理时，结束本轮流程。

## 2.2 确定专题目录和文档范围

### 2.2.1 确认本轮专题目录

- 单独问用户“本轮整理哪个专题目录？”用户已给出目录时，用实际目录名请其核对。

- 在确认的专题目录内维护本轮材料。

### 2.2.2 确认本轮文档范围

- 用户尚未明确文档范围时，单独问：“本轮整理当前专题哪些编号的文档？”用户可以选择全部、指定编号范围或单个编号。

- 用户已明确文档范围时，进入[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:70)。

## 2.3 核实材料并形成初稿

范围确定后，按[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-material-draft/SKILL.md:7)核实本轮材料，形成《整理初稿》。

## 2.4 确定本轮问题和答题范围

### 2.4.1 确认选题方式

- 初稿形成后，如果用户尚未明确本轮选题方式，单独问用户“本轮是重新梳理考点，还是沿用已确认的考点？”

- 用户已明确选题方式时，按其选择重新梳理考点或沿用已确认考点。

### 2.4.2 重新梳理考点

1. 从[确定选题方式和筛选范围](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:10)开始选题。

2. 有总述题时，先按[写清答题范围](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:97)拟定主问题、一段完整口述和对应追问，将三者一并写入《问题清单》。筛选完成后，按[写入《问题清单》并完成确认](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:172)请用户确认。

3. 将确认结果写回同一份《问题清单》后，再安排答题文档。

### 2.4.3 沿用已确认考点

1. 按[确定本轮选题方式](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:12)逐篇核对。

2. 已找到对应已确认问题的文档，可以进入文档安排阶段。

### 2.4.4 后续新增或调整问题

1. 请用户确认新增或受影响的条目。

2. 将确认结果写回同一份《问题清单》后，再处理对应的答题文档。

## 2.5 按已确认的问题调整答题文档

- 沿用已确认考点且需要重组时，先请用户确认调整方案。

- 问题确认后，按[面试文档拆分与重组](/C:/Users/Administrator/.codex/skills/java-interview-doc-organization/SKILL.md:7)安排答题文档。

- 各题的答题文档链接已写回《问题清单》并核对后，进入逐篇整理与复核。

## 2.6 逐篇整理与复核

按[按问题清单逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-batch-doc-revision/SKILL.md:6)处理本轮文档。本轮答案均已复核后，进入下一节检查遗漏的追问。

## 2.7 从复核后的口述中检查遗漏的追问

本轮答案逐篇复核后，按[从复核后的口述中检查遗漏的追问](/C:/Users/Administrator/.codex/skills/java-interview-follow-up-review/SKILL.md:6)检查口述。完成检查并记录发现的覆盖缺口后，进入[交付《问题清单》](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:118)。

## 2.8 交付《问题清单》

本轮指定答题文档均已完成单篇复核，且已检查总述与追问对主问题的覆盖情况时，按[交付前复核《问题清单》](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:433)完成检查，向用户提供答题文档、《问题清单》、完成篇数和仍待处理的事项。本轮复核形成待用户审阅的《总述与追问修改方案》时，将方案随本轮文档一并交付。用户确认后，按确认内容处理。

# 3 日常文档维护

在对话中直接提出新增、修改或整理一篇或多篇 Java 面试文档时，以本次指定的文档和修改事项为范围，按[公共说明](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:8)执行。项目 AGENTS.md 可以直接引用本章。

## 3.1 修改与复核指定文档

按[单篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:6)中适用于本次修改的条款核对依据、修改并复核。指定多篇文档时，逐篇处理。

单篇复核完成后，对本次维护的文档及其相关总述、追问执行[从复核后的口述中检查遗漏的追问](/C:/Users/Administrator/.codex/skills/java-interview-follow-up-review/SKILL.md:6)。检查结束后交付本次维护的文档。本轮复核形成待用户审阅的《总述与追问修改方案》时，将方案随本轮文档一并交付。用户确认后，按确认内容处理。
