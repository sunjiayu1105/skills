---
name: java-interview-doc-workflow
description: 用于整理、复核或拆分高级 Java 面试材料。核实材料并形成初稿。重新梳理考点时，筛选问题并直接按需重组文档，提交整理结果供用户确认，再更新条目状态并逐篇复核。沿用已确认考点时，需要重组则先确认方案。
---

# 1 Skill 编写规范

拟定、修订或写入 Skill 规则时，按[Skill 编写规范](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/skill-writing-rules.md:1)执行。

# 2 Java 面试材料整理

## 2.1 独立判断与正确性核验

整理材料的各阶段均按[独立判断与正确性核验](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/independent-judgment.md:1)执行。

## 2.2 确定整理方式和文档范围

开始整理时，先确认本次是沿用已确认的考点，还是重新梳理考点。用户已明确选择时，直接按该选择执行。

重新梳理考点时，以用户指定的文档为范围。用户尚未指定时，先确认本次要整理哪些文档。

1. 确定整理范围后，按[确定三类前置文档的名称和排列顺序](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/document-restructure.md:115)查找已有文件。查找时按三位编号和下划线之后的完整名称匹配。

2. 遇到旧名称时，按内容判断文件用途，将仍需保留的内容归入对应的配套文档。

   **示例** 目录中同时有《整理初稿_汇总》和《001–061整理初稿》时，以本轮初稿为主体，将正文仍在引用的依据迁入《整理初稿》。

3. 移除旧文件前，核对仍需保留的内容是否已迁入最新文件，并确认原有引用已指向迁入后的对应位置。

## 2.3 核实材料并形成初稿

无论沿用已确认的考点，还是重新梳理考点，都要先按[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/material-verification-and-draft.md:1)整理本轮材料，再确定本轮问题。

## 2.4 筛选本轮考点

初稿形成后，按用户在[2.2 确定整理方式和文档范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:16)中确认的选择执行。

1. 用户选择沿用已确认的考点时，按[沿用已确认的考点](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:9)中的规则确定本次使用的清单。

2. 重新梳理考点时，按以下三步筛选本轮问题。

   1. 按[挖掘候选考点](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:13)从本轮《整理初稿》中提取考点。

   2. 按[根据考点拟定问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/interview-topics.md:79)确定主问题和追问。每拟好一道题，就在《问题导航》中记下问题、考点和候选理由，并标为“待确认”。需要限定答题范围时，在该条目中写明；有材料支持候选理由时，在理由后附上出处。

   3. 对照《整理初稿》和用户要求，检查《问题导航》是否遗漏值得考查的问题，再核对各题的答题范围是否清楚、入选理由是否充分。遇到答题内容重叠的两道题，判断是否需要合并。

本轮问题和答题范围确定后，按第 2.5 节安排答题文档。

## 2.5 安排答题文档

涉及文档拆分或重组时，按[面试文档拆分与重组](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/document-restructure.md:1)执行。

1. 重新梳理考点时，按《问题导航》中的待确认条目安排答题文档。

   1. 把每道追问放在直接引出它的问题下面。

   2. 现有文档合适时，在原条目核对或补上答题链接。需要拆分或重组时，直接调整文档，更新目录、编号和引用，并在原条目写明内容去向、链接到整理后的文档。

   3. 请用户确认整理后的《问题导航》。确认后，将入选条目标为“已确认”。

2. 沿用已确认考点时，直接使用《问题导航》。需要重组时，先请用户确认方案，实施后在原条目更新答题链接。

3. 核对本轮答题链接后，进入[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:66)。

## 2.6 逐篇整理与复核

按《问题导航》中本轮已确认问题对应的答题文档逐篇整理与复核。核对某道题的依据时，查阅该题引用的原始材料。用户明确要求整理的其他文档，按其指定用途处理。

确定本轮文档清单后，按清单新建本轮进度表。同一轮分批处理或暂停后继续时，更新同一份进度表。

对最终文档清单中的每一篇文档，按[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/references/per-document-revision-and-review.md:1)执行。

每完成一篇，继续整理清单中的下一篇。某篇需要用户确认时，记下待确认事项，先整理其余可处理的文档，收到答复后再回到该篇。
