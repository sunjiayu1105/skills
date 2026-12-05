---
name: java-interview-skill-log
description: 处理 Java 面试材料时，在对应文档中登记本次对话实际执行的 Skill 调用。
---

# 1 记录 Skill 执行情况

在文档末段的「Skill 执行记录」中，记录最近一次处理该文档的对话里实际执行的每一次 Skill 调用，包括通过工作流调用和单独执行。

- 本次对话首次处理该文档时，用本次 Skill 的开始时间和名称替换旧记录。

- 此后每调用一次就追加一行，同一 Skill 重复调用时分别记录。

- 时间格式为 `yyyy-MM-dd HH:mm:ss`。

仅查阅工作流条款时，执行记录中填写本次实际调用的 Skill。