---
name: java-interview-doc-workflow
description: 用于整理、复核或拆分高级 Java 面试材料。开始时先询问用户是否重新梳理考点，再核实材料并形成初稿。需要重整时，基于初稿提炼候选考点，提交用户确认。按已确认的考点编写面试口述，按需补充详细方案并逐轮复核。涉及文档拆分或重组时，先提交方案供用户确认。
---

# 1 Skill 编写规范

拟定、修订或写入 Skill 规则时，按[Skill 编写规范](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/skill-writing-rules.md:1)执行。

# 2 Java 面试材料整理

## 2.1 全流程遵守《已确认规则》

1. 确定整理目录后，先读取该目录中已有的《已确认规则》。

2. 执行本章每一步时，都要遵守其中适用于当前步骤的规则。

3. 用户在整理过程中确认新要求时，按[《已确认规则》的记录内容](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/document-restructure.md:7)更新该文档，保留仍然有效的要求。

4. 维护单篇文档的「已确认规则」章节或独立的《已确认规则》文档时，按功能实现中各步骤的执行顺序排列规则。新增规则时，将其插入对应步骤的位置。

## 2.2 独立判断与正确性核验

整理材料的各阶段均按[独立判断与正确性核验](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/independent-judgment.md:1)执行。

## 2.3 确定整理方式和文档范围

开始整理时，先确认本次是沿用已确认的考点，还是重新梳理考点。用户已明确选择时，直接按该选择执行。

重新梳理考点时，以用户指定的文档为范围。用户尚未指定时，先确认本次要整理哪些文档。

1. 确定整理范围后，按[确定六类前置文档的名称和排列顺序](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/document-restructure.md:109)查找已有文件。查找时按三位编号和下划线之后的完整名称匹配。

2. 遇到旧名称时，按内容判断文件用途，将仍需保留的内容归入对应的配套文档。

   **示例** 目录中同时有《整理初稿_汇总》和《001–061整理初稿》时，以本轮初稿为主体，将正文仍在引用的依据迁入《整理初稿》。

3. 移除旧文件前，核对仍需保留的内容是否已迁入最新文件，并确认原有引用已指向迁入后的对应位置。

## 2.4 核实材料并形成初稿

无论沿用已确认的考点，还是重新梳理考点，都要先按[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/material-verification-and-draft.md:1)整理本轮材料，再确定本轮问题。

## 2.5 确认考点

初稿形成后，按用户在[2.3 确定整理方式和文档范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:26)中确认的选择执行。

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

3. 无需拆分或重组，或已完成拆分检查并修正发现的问题时，进入[2.7 逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:70)，按最终文档清单逐篇检查全文。

## 2.7 逐篇整理与复核

需要拆分或重组时，按重组后的最终文档清单逐篇整理。无需拆分或重组时，按用户指定的文档范围逐篇整理。

确定本轮文档清单后，按清单新建本轮进度表。同一轮分批处理或暂停后继续时，更新同一份进度表。

对最终文档清单中的每一篇文档，按[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/per-document-revision-and-review.md:1)执行。

每完成一篇，继续整理清单中的下一篇。某篇需要用户确认时，记下待确认事项，先整理其余可处理的文档，收到答复后再回到该篇。
