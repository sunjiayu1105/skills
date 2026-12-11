---
name: java-interview-skill-change-review
description: 检查 Java 面试工作流及其引用的 Skill，按编写规范复核变更，逐项与用户确认修改并报告结果。
---
# 1 变更检查与逐项确认

## 1.1 确定检查范围

1. 提交前，以本次新增或修改的每个 `java-interview-*` Skill 为检查起点。本次删除了 Skill 时，根据删除前的版本找出与它直接相互关联的 Skill，包括它引用的和引用它的。将其中仍保留的 Skill 加入检查起点，并检查当前文件中是否还有指向已删除 Skill 的引用。

2. 用户指定检查某个 Skill 时，以用户指定的 Skill 为检查起点。

3. 对每个检查起点，同时查找它引用的 Skill 和引用它的 Skill。对新找到的每个 Skill 重复这两个方向的查找，直到没有新的 Skill 加入检查范围。

4. 同一 Skill 只加入一次。多个起点重叠或出现循环引用时，每个 Skill 仍只检查一次。

## 1.2 按编写规范逐份检查

1. 逐份通读检查范围内的 `SKILL.md`，对照[Skill 编写规范](/C:/Users/Administrator/.codex/skills/java-interview-skill-writing-rules/SKILL.md:5)，逐条核对文档是否符合各项适用要求。

2. 逐份检查完成后，按[核对复核规则](/C:/Users/Administrator/.codex/skills/java-interview-skill-change-review/SKILL.md:25)检查本次变更涉及的复核要求。

3. 两项检查都完成后，汇总发现的问题，按[逐项确认](/C:/Users/Administrator/.codex/skills/java-interview-skill-change-review/SKILL.md:43)处理。

## 1.3 核对复核规则

- 判断本次变更是否改变复核对象、适用条件或通过标准。

- 需要复核的要求应能找到对应步骤。

- 发现遗漏、覆盖不全或标准冲突时，列出具体条款和修改建议。

- 提交前，若本次修改涉及[面试文档编写细则](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:6)、该细则引用的内容，或[单篇面试文档复核步骤](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:7)，逐条检查整份编写细则。被引用的内容发生变化时，一并检查其中适用于文档编写的要求。

- 用户要求检查单篇复核规则是否覆盖面试文档编写细则时，逐条核对每项编写要求由哪个复核步骤检查。

- 逐项找出检查该编写要求的复核步骤。复核步骤直接链接到对应条款，且检查内容和适用条件均与编写要求一致时，该项通过。

- 全部通过时，用一句话报告结果。发现遗漏、覆盖不全或冲突时，列出编写要求、对应的复核步骤和具体差异。缺少复核步骤时，写明哪项要求尚无对应检查。

- 需要修改规则时，按[逐项确认](/C:/Users/Administrator/.codex/skills/java-interview-skill-change-review/SKILL.md:43)处理。

## 1.4 逐项确认

1. 检查发现需要修改的问题时，在首次确认的回复中报告问题总数，标明“第 1 项／共 N 项”。

2. 在同一条回复中说明当前项的位置和修改理由。

3. 展示当前项拟写入的完整文本，并请用户确认这一项。

4. 用户确认当前项后，按确认文本修改并复查。

5. 复查通过后，在报告结果的同一条回复中，按上述格式请用户确认下一项。

6. 用户要求跳过当前项时，将该项记为已跳过，继续下一项。

7. 全部处理完毕后，按[在对话中报告检查结果](/C:/Users/Administrator/.codex/skills/java-interview-skill-change-review/SKILL.md:61)报告检查结果。

8. 用户对当前项提出调整意见时，先展示调整后的完整文本，再请用户确认当前项。

## 1.5 在对话中报告检查结果

- 在对话中说明已调用 `java-interview-skill-change-review`、检查了哪些内容以及检查结果。

- 汇总本轮已修正、已跳过和仍待处理的事项。
