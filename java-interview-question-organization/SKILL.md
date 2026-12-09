---
name: java-interview-question-organization
description: 整理指定目录的考点，逐题编写并复核答题文档，根据面试口述递归整理直接下级问题，直到覆盖本轮全部考点。
---

# 1 确定整理目录，核实《内容汇总》

1. 每轮整理一个指定目录。用户已指定目录时，直接使用该目录。尚未指定时，请用户指定。

2. 确定目录后，先[读取或创建专题 README](/C:/Users/Administrator/.codex/skills/java-interview-topic-readme/SKILL.md:6)。本轮涉及专题全局规则变动时，按[更新专题全局规则](/C:/Users/Administrator/.codex/skills/java-interview-topic-readme/SKILL.md:12)处理。

3. 将本专题已有的《内容汇总》交给 java-interview-material-draft，直接执行[核实已有《内容汇总》](/C:/Users/Administrator/.codex/skills/java-interview-material-draft/SKILL.md:85)。

# 2 整理本轮考点

从已核实的《内容汇总》中提取考点，核对每项考点的考查价值和材料依据，列出本轮要考查的考点。[确定考点挖掘范围](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:8)

# 3 拟定主问题并写入《主问题清单》

调用拟题 Skill，直接执行[拟定主问题并写入《主问题清单》](/C:/Users/Administrator/.codex/skills/java-interview-question-drafting/SKILL.md:6)。本轮后续整理、复核和进度回写均以这份清单为准。调用其他 Skill 时，跳过《问题清单》《问题变动》的维护和问题变动确认步骤。

# 4 按《主问题清单》逐题整理与复核

1. 按清单顺序处理主问题。对当前题执行[单篇整理与复核](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision/SKILL.md:6)。「面试口述版本」只保留一段，用这一段答清题干并覆盖本题全部已确认考点。复核发现漏答时，补齐口述并重新复核。

2. 根据复核后的这段口述，确定哪些内容需要进一步展开，将它们拟成对应的直接下级问题，在下级问题的答案中展开。在答题文档中写明直接上下级关系。已有题目和已复核的答案能够承接时，复用对应文档。

3. 对每道直接下级问题执行同样的单篇整理与复核，再从它复核后的口述中确定下一层追问。当前题没有需要进一步展开的内容时，返回直接上级，继续处理其余追问。

# 5 逐题回写处理结果

1. 一道主问题及其各层追问全部整理、复核完毕后，立即在《主问题清单》该题的「处理结果」中写入实际完成时间和“已完成”，再处理下一道主问题。

2. 如果处理某道主问题时中断，在该题的「处理结果」中写入实际中断时间、已经完成的步骤和当前停在哪道题、哪一步。其他主问题保留各自的实际进度。

# 6 交付《主问题清单》

全部主问题处理完毕后，核对每行「处理结果」均已记录实际完成时间和完成状态。在对话中只交付《主问题清单》的链接。中途中断时，在对话中只说明中断原因。
