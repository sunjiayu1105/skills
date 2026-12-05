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

# 2 专题整理

各阶段遵守[公共说明](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:8)。

## 2.1 选择整理方式

先单独问用户“本轮需要先拆分专题吗？”根据答复进入相应分支。

### 2.1.1 需要拆分专题

1. 用户选择拆分且尚未给出路径时，单独问“本轮要对哪个文件夹下的文档进行专题拆分？”

2. 用户已给出拆分路径时，展示完整路径，请用户核对。

3. 用户明确确认拆分目录后，按[专题划分与公共说明](/C:/Users/Administrator/.codex/skills/java-interview-topic-organization/SKILL.md:7)盘点并拆分该目录下的文档。

4. 完成后，进入[确认本轮专题目录](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:58)，从实际专题目录中确认本轮要整理的专题。

### 2.1.2 跳过专题拆分

单独问用户“本轮要进行专题整理吗？”

- 用户选择整理专题时，进入[确认本轮专题目录](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:58)，单独询问要整理的专题目录。

- 用户选择跳过专题整理时，单独问“本轮要单独整理指定文档吗？可以指定一篇或多篇。”

- 用户选择单独整理时，按已指定的文档逐篇执行[单篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:6)。尚未指定文档时，先请用户给出文件名或路径。

- 用户也选择跳过单独整理时，结束本轮流程。

## 2.2 确定专题目录和文档范围

### 2.2.1 确认本轮专题目录

- 单独问用户“本轮整理哪个专题目录？”用户已给出目录时，用实际目录名请其核对。

- 在确认的专题目录内维护本轮材料。

### 2.2.2 确认本轮具体文档

- 直接问用户“本轮整理当前专题哪些编号的文档？”用户可以选择全部、指定编号范围或单个编号。

- 用户已明确给出文档范围时，直接进入[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:70)。

## 2.3 核实材料并形成初稿

范围确定后，按[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-material-draft/SKILL.md:7)核实本轮材料，形成《整理初稿》。

## 2.4 确定本轮问题和答题范围

### 2.4.1 确认选题方式

- 初稿形成后，如果用户尚未明确本轮选题方式，单独问用户“本轮是重新梳理考点，还是沿用已确认的考点？”

- 用户已明确选题方式时，按其选择重新梳理考点或沿用已确认考点。

### 2.4.2 重新梳理考点

1. 从[确定选题方式和筛选范围](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:10)开始选题。

2. 筛选完成后，按[写入《问题清单》并完成确认](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:172)请用户确认。

3. 将确认结果写回同一份《问题清单》后，再安排答题文档。

### 2.4.3 沿用已确认考点

1. 按[确定本轮选题方式](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:12)逐篇核对。

2. 已找到对应已确认问题的文档，可以进入文档安排阶段。

### 2.4.4 后续新增或调整问题

1. 请用户确认新增或受影响的条目。

2. 将确认结果写回同一份《问题清单》后，再处理对应的答题文档。

   **示例** 复核“历史数据怎样分批迁移？”时，拟把“一页数据已写入，但进度保存失败，任务重启后从哪里继续？”单列为追问。先请用户确认这道追问，以及主问题是否只需讲到每页写完后何时保存进度。确认后，在原清单中更新主问题的答题范围，将追问列在主问题下面，再分别整理答案。

## 2.5 按已确认的问题调整答题文档

- 沿用已确认考点且需要重组时，先请用户确认调整方案。

- 问题确认后，按[面试文档拆分与重组](/C:/Users/Administrator/.codex/skills/java-interview-doc-organization/SKILL.md:7)安排答题文档。

- 各题的答题文档链接已写回《问题清单》并核对后，进入逐篇整理与复核。

## 2.6 逐篇整理与复核

- 本轮清单中的每篇答题文档均按[单篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:6)先整理正文，再复核全文。

- 将每篇的整理结果和复核结果分别记入《问题清单》。

### 2.6.1 核对本轮问题和答题链接

1. 按《问题清单》逐题核对已确认的问题和答题文档链接。

2. 用户明确要求整理的其他文档按指定用途处理。

3. 同一轮分批处理或暂停后继续时，保留清单中已完成的记录，从尚待整理或复核的条目继续。

### 2.6.2 按清单逐篇处理

1. 从《问题清单》中当前题目的条目打开对应的答题文档。

2. 每项篇末记录形成后，按[按清单整理时同步本篇记录](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:38)回填清单。

3. **继续处理下一篇。**

   - 本篇两项记录均已回填并核对后，处理清单中的下一篇。

   - 遇到需要用户确认的事项时，记录本篇已完成的工作和待确认事项，先处理其他可继续的文档，收到答复后再回到该篇。

## 2.7 从复核后的口述中检查遗漏的追问

- 本轮答案逐篇复核后，按[检查遗漏的追问](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:441)检查口述。

- 需要新增追问或调整已有问题时，按[后续新增或调整问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:96)确认受影响的条目并更新原清单。

- 按更新后的清单调整受影响的答题文档，并回填对应链接。

- 重新整理和复核受影响的答案。

- 复查仍有遗漏时，继续按本节处理。

- 确认没有遗漏后，进入[交付《问题清单》](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:152)。

## 2.8 交付《问题清单》

本轮答案和补充追问均已处理完毕后，完成以下交付检查。

1. **从清单查答案。**

   - 逐题核对本轮已完成的条目是否写全题干、考点、答题范围、入选理由、答题文档链接、整理结果和复核结果。

   - 打开答题链接，确认文档回答了对应题目。

   - 核对清单中的整理结果和复核结果是否与篇末记录一致。

2. **从目录查清单。**

   - 逐篇检查本轮保留的独立答题文档，确认每篇都能从《问题清单》中的对应题目打开。

   - 只更新本轮涉及的条目。

3. **检查旧内容。**

   - 逐题核对本轮涉及的题目是否只保留一份现行小节。

   - 发现已被替代的题干、答题范围、选题取舍、拆分记录或整理复核结果时，先将仍适用的依据归入对应题目，再移除旧内容。

4. 统计本轮完成篇数时，只计入本轮实际完成了正文整理和全文复核的答题文档。

5. 汇报时提供《问题清单》链接、完成篇数和仍待处理的事项。

# 3 日常文档维护

在对话中直接提出新增、修改或整理一篇或多篇 Java 面试文档时，以本次指定的文档和修改事项为范围，按[公共说明](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:8)执行。项目 AGENTS.md 可以直接引用本章。

## 3.1 修改与复核指定文档

按[单篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:6)中适用于本次修改的条款核对依据、修改并复核。指定多篇文档时，逐篇处理。
