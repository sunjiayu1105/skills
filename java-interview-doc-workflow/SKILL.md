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

按本次操作执行[写回正式《问题清单》后核对题数](/C:/Users/Administrator/.codex/skills/java-interview-directory-question-count/SKILL.md:6)或[新增、删除或移动文件后核对题数](/C:/Users/Administrator/.codex/skills/java-interview-directory-question-count/SKILL.md:10)。

# 2 专题整理

各阶段遵守[公共说明](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:8)。

## 2.1 选择整理方式

用户已选择专题整理或单独整理指定文档时，直接进入对应步骤。尚未选择时，单独问“本轮要进行专题整理吗？”

- 用户选择整理专题时，进入[确认本轮专题目录](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:48)，单独询问要整理的专题目录。

- 用户选择跳过专题整理时，单独问“本轮要单独整理指定文档吗？可以指定一篇或多篇。”

- 用户选择单独整理时，按已指定的文档逐篇执行[单篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:6)。尚未指定文档时，先请用户给出文件名或路径。

- 用户也选择跳过单独整理时，结束本轮流程。

## 2.2 确定专题目录和文档范围

### 2.2.1 确认本轮专题目录

- 单独问用户“本轮整理哪个专题目录？”用户已给出目录时，用实际目录名请其核对。

- 在确认的专题目录内维护本轮材料。

### 2.2.2 确认本轮文档范围

- 用户尚未明确文档范围时，询问需要整理哪些文档，可指定全部文档、文件名或路径。

- 用户已明确文档范围时，进入[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:60)。

## 2.3 核实材料并形成初稿

范围确定后，按[形成整理初稿](/C:/Users/Administrator/.codex/skills/java-interview-question-organization/SKILL.md:12)汇总并核实材料。

## 2.4 确定本轮问题和答题范围

### 2.4.1 重新梳理考点

1. 按[确定考点挖掘范围](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:8)提取候选考点并核对依据，再按[确定拟题范围](/C:/Users/Administrator/.codex/skills/java-interview-question-drafting/SKILL.md:10)拟题。

2. 整体方案题按[写清答题范围](/C:/Users/Administrator/.codex/skills/java-interview-question-drafting/SKILL.md:60)拟定题干、回答和追问，再执行[排列《问题清单草稿》中的问题](/C:/Users/Administrator/.codex/skills/java-interview-question-drafting/SKILL.md:134)。

3. 按[与用户确认问题清单](/C:/Users/Administrator/.codex/skills/java-interview-question-organization/SKILL.md:22)完成确认后安排文档。

### 2.4.2 后续新增或调整问题

1. 用户提出新增或调整问题时，先将拟议改动写入《问题清单草稿》。执行[与用户确认问题清单](/C:/Users/Administrator/.codex/skills/java-interview-question-organization/SKILL.md:22)，更新《问题变动》，向用户说明哪些题目和答题文档会受影响。

2. 用户确认问题变动、正式《问题清单》写回后，进入[按已确认的问题调整答题文档](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:80)。

## 2.5 按已确认的问题调整答题文档

- 按[按问题变动安排答题文档](/C:/Users/Administrator/.codex/skills/java-interview-answer-doc-update/SKILL.md:6)处理已确认的变动。

- 各题的答题文档链接已写回《问题清单》并核对后，进入逐篇整理与复核。

## 2.6 逐篇整理与复核

按[按问题清单逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-batch-doc-revision/SKILL.md:6)处理本轮文档。

## 2.7 交付《问题清单》

本轮指定答题文档均已完成单篇复核后，按[核对清单并交付](/C:/Users/Administrator/.codex/skills/java-interview-question-list/SKILL.md:59)完成检查，向用户提供答题文档、《问题清单》、完成篇数和仍待处理的事项。

# 3 日常文档维护

在对话中直接提出新增、修改或整理一篇或多篇 Java 面试文档时，以本次指定的文档和修改事项为范围，按[公共说明](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:8)执行。项目 AGENTS.md 可以直接引用本章。

## 3.1 修改与复核指定文档

按[单篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:6)中适用于本次修改的条款核对依据、修改并复核。指定多篇文档时，逐篇处理。

单篇复核完成后，交付本次维护的文档。用户提出需要新增的追问时，按[后续新增或调整问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:74)处理。
