---
name: java-interview-doc-workflow
description: 用于整理、复核或拆分高级 Java 面试材料。核实材料并形成初稿。重新梳理考点时，筛选问题并直接按需重组文档，提交整理结果供用户确认，再归档考点并逐篇复核。沿用已确认考点时，需要重组则先确认方案。
---

# 1 Skill 编写规范

拟定、修订或写入 Skill 规则时，按[Skill 编写规范](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/skill-writing-rules.md:1)执行。

# 2 Java 面试材料整理

## 2.1 独立判断与正确性核验

整理材料的各阶段均按[独立判断与正确性核验](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/independent-judgment.md:1)执行。

## 2.2 确定整理方式和文档范围

开始整理时，先确认本次是沿用已确认的考点，还是重新梳理考点。用户已明确选择时，直接按该选择执行。

重新梳理考点时，以用户指定的文档为范围。用户尚未指定时，先确认本次要整理哪些文档。

1. 确定整理范围后，按[确定四类前置文档的名称和排列顺序](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/document-restructure.md:115)查找已有文件。查找时按三位编号和下划线之后的完整名称匹配。

2. 遇到旧名称时，按内容判断文件用途，将仍需保留的内容归入对应的配套文档。

   **示例** 目录中同时有《整理初稿_汇总》和《001–061整理初稿》时，以本轮初稿为主体，将正文仍在引用的依据迁入《整理初稿》。

3. 移除旧文件前，核对仍需保留的内容是否已迁入最新文件，并确认原有引用已指向迁入后的对应位置。

## 2.3 核实材料并形成初稿

无论沿用已确认的考点，还是重新梳理考点，都要先按[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/material-verification-and-draft.md:1)整理本轮材料，再确定本轮问题。

## 2.4 筛选本轮考点

初稿形成后，按用户在[2.2 确定整理方式和文档范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:16)中确认的选择执行。

1. 用户选择沿用已确认的考点时，按[沿用已确认的考点](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:9)中的规则确定本次使用的清单。

2. 重新梳理考点时，根据初稿挖掘和筛选考点，拟定主问题与追问，核对每题的答题范围和入选理由。

   1. 用户选择重新梳理考点时，按[挖掘候选考点](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:13)从本轮材料中提取考点。

   2. 按[根据考点拟定问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:93)确定主问题和追问。每拟定一个问题，就将问题、考点和候选理由写入《候选问题清单》，按需补充答题范围，有依据时一并列出。

   3. 以核对后的《候选问题清单》安排本轮答题文档。

3. 按筛选结果直接拆分或重组文档，更新目录、编号和引用，并核对每道题对应的答题文档。此步骤适用于重新梳理考点的场景。

沿用已确认考点时，按导航中的问题和答题范围判断是否需要重组。

## 2.5 文档拆分与重组

1. 按[面试文档拆分与重组](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/document-restructure.md:1)执行。沿用已确认考点且需要重组时，先提交方案，用户确认后实施并核对结果。

2. 重新梳理考点时，把整理后的文档清单提交用户确认，列明每篇对应的问题、主分关系和内容去向。无需调整文档结构时，直接提交问题与现有文档的对应关系。用户确认后，将入选条目归档到导航，替换上轮清单并链接对应的答题文档。

3. 完成本轮确认和导航核对后，进入[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:60)。

## 2.6 逐篇整理与复核

需要拆分或重组时，按重组后的最终文档清单逐篇整理。无需拆分或重组时，按用户指定的文档范围逐篇整理。

确定本轮文档清单后，按清单新建本轮进度表。同一轮分批处理或暂停后继续时，更新同一份进度表。

对最终文档清单中的每一篇文档，按[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/per-document-revision-and-review.md:1)执行。

每完成一篇，继续整理清单中的下一篇。某篇需要用户确认时，记下待确认事项，先整理其余可处理的文档，收到答复后再回到该篇。
