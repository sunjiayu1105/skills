---
name: java-interview-doc-workflow
description: 用于整理、复核或拆分高级 Java 面试材料。开始时先询问用户是否重新梳理考点，再核实材料并形成初稿。需要重整时，基于初稿提炼候选考点，提交用户确认。按已确认的考点编写面试口述，按需补充详细方案并逐轮复核。涉及文档拆分或重组时，先提交方案供用户确认。
---

# 1 Skill 编写规范

拟定、修订或写入 Skill 规则时，按[Skill 编写规范](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/skill-writing-rules.md:1)执行。

# 2 Java 面试材料整理

## 2.1 按功能维护实现方案

1. 整理功能总述或追问时，核对该功能已有的实现方案，在当前文档中讲清与本题有关的做法。

2. 方案简短时，写入功能总述的「实现方案」章节。方案内容较多，或多篇答题文档需要共同引用同一套做法时，可以将方案独立成篇。

   **示例** 如果《分库分表》只需说明“用商户号计算分片编号，再定位到对应的库和表”，把这段写在总述中即可。

   **示例** 如果《业务双写》需要完整说明旧库事务怎样保存待同步消息、后台怎样写新表、失败后怎样重试，而“旧库提交后应用宕机怎么办”和“新表写入结果未知时怎样重试”两篇追问都用到这套流程，就可以单独建立 `NNN_业务双写_实现方案.md`。每篇追问仍在本篇讲清解决该问题所需的步骤。

3. 独立方案文档按目录阅读顺序分配三位编号，文件名采用 `NNN_功能名_实现方案.md`。一级标题与去掉 `.md` 后的文件名一致。功能总述中提供指向该方案文档的链接。

## 2.2 独立判断与正确性核验

整理材料的各阶段均按[独立判断与正确性核验](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/independent-judgment.md:1)执行。

## 2.3 确定整理方式和文档范围

开始整理时，先确认本次是沿用已确认的考点，还是重新梳理考点。用户已明确选择时，直接按该选择执行。

重新梳理考点时，以用户指定的文档为范围。用户尚未指定时，先确认本次要整理哪些文档。

1. 确定整理范围后，按[确定五类前置文档的名称和排列顺序](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/document-restructure.md:111)查找已有文件。查找时按三位编号和下划线之后的完整名称匹配。

2. 遇到旧名称时，按内容判断文件用途，将仍需保留的内容归入对应的配套文档。

   **示例** 目录中同时有《整理初稿_汇总》和《001–061整理初稿》时，以本轮初稿为主体，将正文仍在引用的依据迁入《整理初稿》。

3. 移除旧文件前，核对仍需保留的内容是否已迁入最新文件，并确认原有引用已指向迁入后的对应位置。

## 2.4 核实材料并形成初稿

无论沿用已确认的考点，还是重新梳理考点，都要先按[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/material-verification-and-draft.md:1)整理本轮材料，再确定本轮问题。

## 2.5 确认考点

初稿形成后，按用户在[2.3 确定整理方式和文档范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:28)中确认的选择执行。

1. 用户选择沿用已确认的考点时，按[沿用已确认的考点](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:9)中的规则确定本次使用的清单。

2. 重新梳理考点时，按以下三步执行。

   1. 用户选择重新梳理考点时，按[挖掘候选考点](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:13)从本轮材料中提取考点。

   2. 按[根据考点拟定问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:93)确定主问题和追问。每拟定一个问题，就将问题、考点和候选理由写入《候选问题清单》，按需补充答题范围，有依据时一并列出。

   3. 整份清单写完并核对后，提交用户确认。

3. 用户确认本轮问题后，将入选问题的完整条目按确认顺序写入导航，替换上轮问题清单。

本次使用的考点和答题范围确定后，判断是否需要拆分或重组。

## 2.6 文档拆分与重组

1. 需要拆分或重组时，按[面试文档拆分与重组](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/document-restructure.md:1)提交方案。用户确认后，按细则执行拆分、同步更新引用并检查拆分结果。

2. 每个问题对应的答题文档确定后，更新导航中该问题的答题链接。

3. 无需拆分或重组，或已完成拆分检查并修正发现的问题时，进入[2.7 逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:72)，按最终文档清单逐篇检查全文。

## 2.7 逐篇整理与复核

需要拆分或重组时，按重组后的最终文档清单逐篇整理。无需拆分或重组时，按用户指定的文档范围逐篇整理。

确定本轮文档清单后，按清单新建本轮进度表。同一轮分批处理或暂停后继续时，更新同一份进度表。

对最终文档清单中的每一篇文档，按[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/per-document-revision-and-review.md:1)执行。

每完成一篇，继续整理清单中的下一篇。某篇需要用户确认时，记下待确认事项，先整理其余可处理的文档，收到答复后再回到该篇。
