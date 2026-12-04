---
name: java-interview-doc-workflow
description: 用于整理、复核或拆分高级 Java 面试材料。核实材料并形成初稿。重新梳理考点时，筛选问题，按需重组文档，再请用户确认《问题导航》。沿用已确认考点且需要重组文档时，先确认方案。问题已确认、答题链接已核对后，逐篇整理正文并复核全文。
---

# 1 面试材料通用规则

## 1.1 独立判断与正确性核验

以下各阶段均按[独立判断与正确性核验](/C:/Users/Administrator/.codex/skills/java-interview-fact-check/SKILL.md:7)执行。涉及尚未实现的方案时，按[方案类问题](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:203)执行。

## 1.2 跨专题公共规则维护

整理专题材料或单独新增、修改答题文档时，按[跨专题公共规则维护](/C:/Users/Administrator/.codex/skills/java-interview-cross-topic-rules/SKILL.md:7)查阅适用规则，并在本次修改中同步更新受影响的公共规则条目。

## 1.3 记录 Skill 执行情况

在文档末段维护「Skill 执行记录」，列出最近一次处理该文档的对话中实际执行过的每一次 Skill 调用。

本次对话首次对该文档执行 Skill 时，用这次执行的开始时间和 Skill 名称替换原有记录。此后，同一对话中每执行一次 Skill，就在末尾追加一行。时间格式为 `yyyy-MM-dd HH:mm:ss`。通过工作流调用和单独执行都要记录，同一 Skill 执行多次就分别记录。

# 2 确定本轮整理范围

## 2.1 确认是否拆分专题及拆分目录

1. 先单独问用户“本轮需要先拆分专题吗？”用户选择跳过时，进入第 2.2 节确认本轮专题目录。

2. 用户选择拆分时，再单独问“本轮要对哪个文件夹下的文档进行专题拆分？”用户在本轮已给出路径时，展示完整路径，请用户核对。

3. 用户明确确认拆分目录后，按[专题划分与公共说明](/C:/Users/Administrator/.codex/skills/java-interview-topic-organization/SKILL.md:7)盘点并拆分该目录下的文档。完成后，进入第 2.2 节，从实际专题目录中确认本轮要整理的专题。

## 2.2 确认本轮专题目录

单独问用户“本轮整理哪个专题目录？”用户已给出目录时，用实际目录名请其核对。在确认的专题目录内维护《整理初稿》《问题导航》和《文档整理进度》。

## 2.3 确认本轮具体文档

直接问用户“本轮整理当前专题哪些编号的文档？”用户可以选择全部、指定编号范围或单个编号。用户已明确给出范围时，直接进入“核实材料并形成初稿”。

# 3 整理与复核专题材料

## 3.1 核实材料并形成初稿

范围确定后，核实该范围内的材料，形成《整理初稿》。[核实材料并形成初稿](/C:/Users/Administrator/.codex/skills/java-interview-material-draft/SKILL.md:7)

## 3.2 确认是否重新梳理考点

初稿形成后，单独问用户“本轮是重新梳理考点，还是沿用已确认的考点？”用户已明确选择时，按其选择进入“确定本轮问题和答题范围”。

## 3.3 确定本轮问题和答题范围

1. **沿用已确认的考点时**，从《问题导航》中读取本轮文档对应的已确认问题和答题范围。[确定本轮选题方式](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:11)

2. **重新梳理考点时**，从《整理初稿》中挖掘考点，拟定主问题和追问。将新拟问题、《问题导航》中本轮范围内的已确认和待确认问题，以及现有答题文档中的问题，一并逐题筛选。逐题筛选后，把每道追问和直接引出它的上一级问题放在一起，核对两道题的题干、考点和答题范围。若上一级题干已经明确问到了追问要单独考查的内容，判断删去这部分后，上一级问题能否完整考查原定目标。可以删去时，收窄上一级题干和答题范围，保留引出追问所需的内容。完成核对后，《问题导航》只收录本专题值得独立考查的核心问题。仅用于解释某道入选题的前提、操作步骤或例子，归入该题的答题范围。再为每道入选题确定对应的答题文档。[从材料中挖掘考点](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:17) · [拟定主问题和追问](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:36) · [筛选问题并核对依据](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:56)

## 3.4 确定每道题对应的答题文档

1. **重新梳理考点时**，根据待确认的问题按需拆分或重组文档。逐篇核对本轮范围内原有的独立答题文档。原题落选或并入其他题时，先将仍需保留的内容和来源并入对应答题文档或《整理初稿》，再删除旧答题文档，同步更新受影响的编号、标题和引用。请用户确认《问题导航》前，逐题检查每道入选题都有对应的答题文档，再从实际目录逐篇检查本轮保留的每篇独立答题文档都对应入选题。

2. **沿用已确认的考点时**，核对现有文档能否回答对应问题。需要拆分或重组时，先请用户确认方案，再实施。

文档调整和链接核对按[面试文档拆分与重组](/C:/Users/Administrator/.codex/skills/java-interview-doc-organization/SKILL.md:7)执行。用户确认整理结果后，按[记录确认结果](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:87)更新《问题导航》。

## 3.5 逐篇整理与复核

本轮问题已确认、答题链接已核对后，逐篇整理答题文档，并复核全文。[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-revision/SKILL.md:7)

1. **写口述。** 先想清楚面试官最想弄明白什么，开头直接回答。讲到关键做法时，想一想，第一次听这个项目的人能否听懂这一步解决了什么问题。如果还缺一句理由，就紧接着讲清楚。

2. **通读口述。** 写「复核结果」前，只看题干和「面试口述版本」，从头读一遍。题干问到的每一件事，都要能从口述里听到答案。遇到需要听者自己补出前提或推断原因的地方，改清楚后再从头读一遍。

3. **核对篇末记录。** 更新记录后，重新打开文档，检查「整理结果」和「复核结果」是否各自独占一行，并使用二级标题。

## 3.6 从复核后的面试口述中检查遗漏的追问

1. **逐篇检查口述。** 完成本轮逐篇整理与复核后，逐篇阅读「面试口述版本」。从口述中的具体做法或结论出发，检查是否还有值得单独提问的内容，并核对《问题导航》是否已在直接引出它的问题下收录该追问。

2. **调整问题导航。** 发现遗漏时，按[确定本轮问题和答题范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:50)筛选候选追问。将入选追问列在直接引出它的问题下，再按[确定每道题对应的答题文档](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:56)核对答题链接。其他专题已有答题范围吻合的文档时，直接链接该文档。链接核对后，请用户确认调整后的《问题导航》。

3. **再次整理与复核。** 用户确认导航后，按[逐篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:64)处理新增或受影响的答题文档，再检查这些文档的口述。若仍有追问需要补入导航，继续这一轮流程。检查后导航无需调整时结束。

# 4 Skill 编写规范

拟定、修订或写入 Skill 规则时，按[Skill 编写规范](/C:/Users/Administrator/.codex/skills/java-interview-skill-writing-rules/SKILL.md:5)执行。
