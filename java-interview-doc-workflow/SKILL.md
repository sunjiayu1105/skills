---
name: java-interview-doc-workflow
description: 用同一份《问题清单》确认考点，按已确认的问题安排答题文档，回填链接后逐篇整理、复核并记录结果。
---

# 1 面试材料通用规则

## 1.1 独立判断与正确性核验

以下各阶段均按[独立判断与正确性核验](/C:/Users/Administrator/.codex/skills/java-interview-fact-check/SKILL.md:7)执行。涉及尚未实现的方案时，按[方案类问题](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:195)执行。

## 1.2 跨专题公共规则维护

整理专题材料或单独新增、修改答题文档时，按[跨专题公共规则维护](/C:/Users/Administrator/.codex/skills/java-interview-cross-topic-rules/SKILL.md:7)查阅适用规则，并在本次修改中同步更新受影响的公共规则条目。

## 1.3 记录 Skill 执行情况

各阶段按[记录 Skill 执行情况](/C:/Users/Administrator/.codex/skills/java-interview-general-rules/SKILL.md:14)登记实际调用。

# 2 确定本轮整理范围

## 2.1 确认是否拆分专题及拆分目录

1. 先单独问用户“本轮需要先拆分专题吗？”用户选择跳过时，进入[确认本轮专题目录](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:30)。

2. 用户选择拆分时，再单独问“本轮要对哪个文件夹下的文档进行专题拆分？”用户在本轮已给出路径时，展示完整路径，请用户核对。

3. 用户明确确认拆分目录后，按[专题划分与公共说明](/C:/Users/Administrator/.codex/skills/java-interview-topic-organization/SKILL.md:7)盘点并拆分该目录下的文档。完成后，进入[确认本轮专题目录](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:30)，从实际专题目录中确认本轮要整理的专题。

## 2.2 确认本轮专题目录

单独问用户“本轮整理哪个专题目录？”用户已给出目录时，用实际目录名请其核对。在确认的专题目录内维护本轮材料。

## 2.3 确认本轮具体文档

直接问用户“本轮整理当前专题哪些编号的文档？”用户可以选择全部、指定编号范围或单个编号。用户已明确给出范围时，直接进入[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:40)。

# 3 整理与复核专题材料

## 3.1 核实材料并形成初稿

范围确定后，核实该范围内的材料，形成《整理初稿》。[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-material-draft/SKILL.md:7)

## 3.2 确认是否重新梳理考点

初稿形成后，单独问用户“本轮是重新梳理考点，还是沿用已确认的考点？”用户已明确选择时，按其选择进入[确定本轮问题和答题范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:48)。

## 3.3 确定本轮问题和答题范围

1. 重新梳理考点时，从[确定选题方式和筛选范围](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:10)开始选题。筛选完成后，按[写入《问题清单》并完成确认](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:120)请用户确认。将确认结果写回同一份《问题清单》后，再安排答题文档。

2. 沿用已确认考点时，按[确定本轮选题方式](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:12)逐篇核对。已找到对应确认问题的文档，可以继续安排。其余文档待用户指定要沿用的问题后再安排。

3. 后续新增或调整问题时，先请用户确认受影响的条目。将确认结果写回同一份《问题清单》后，再处理对应的答题文档。

   **示例** 假设“历史数据怎样分批迁移？”原本也要求讲清进度保存失败后的恢复过程。复核时，拟将这部分单独列为追问：“一页数据已写入，但进度保存失败，任务重启后从哪里继续？”先请用户确认新增的追问，以及主问题的答题范围是否收窄为“讲清每页数据写完后，什么时候保存进度”。用户确认后，在同一份《问题清单》中更新主问题的范围，把追问列在主问题下面，再分别整理两道题的答案。

## 3.4 按已确认的问题调整答题文档

问题确认后，按[面试文档拆分与重组](/C:/Users/Administrator/.codex/skills/java-interview-doc-organization/SKILL.md:7)安排答题文档。沿用已确认考点且需要重组时，先请用户确认调整方案。各题的答题文档链接已写回《问题清单》并核对后，进入逐篇整理与复核。

## 3.5 逐篇整理与复核

按[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-revision/SKILL.md:7)处理本轮答题文档，将每篇的整理结果和复核结果写回《问题清单》。

## 3.6 从复核后的口述中检查遗漏的追问

本轮答案逐篇复核后，按复核 Skill 的[检查遗漏的追问](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:261)条款检查口述。需要新增追问或调整已有问题时，只请用户确认新增或受影响的条目。确认后更新同一份《问题清单》，按需调整答题文档、回填链接，再整理和复核受影响的答案。复查后仍有遗漏，就继续处理。确认没有遗漏后，进入[交付《问题清单》](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:70)。

## 3.7 交付《问题清单》

本轮答案和补充追问均已处理完毕后，按[核对进度并汇报](/C:/Users/Administrator/.codex/skills/java-interview-doc-revision/SKILL.md:27)完成交付检查，再将《问题清单》交给用户。
