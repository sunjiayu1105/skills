---
name: java-interview-single-doc-revision-and-follow-up
description: 整理并复核单篇 Java 面试文档，根据复核后的口述递归整理各层直接追问。
---

# 1 单篇整理、复核与追问

## 1.1 按主问题变动清单处理文档

每个主问题对应一个答题文档。根据《主问题变动清单》处理文档。标记为「新增」时，新建主问题答题文档。标记为「移出」时，删除对应的主问题答题文档。题干或考点有修改时，更新对应的现有答题文档。新增和修改都从主问题开始执行本 Skill。

## 1.2 整理单篇文档

整理和复核本篇文档时，按[记录 Skill 执行情况](/C:/Users/Administrator/.codex/skills/java-interview-skill-log/SKILL.md:6)在本篇文档中登记实际执行的每次 Skill 调用。

## 1.3 整理正文

按[面试文档编写细则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:6)整理本篇并记录整理结果，再进入复核。

## 1.4 复核本篇

执行[单篇面试文档复核步骤](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:7)。

## 1.5 复核后递归整理直接追问

本题复核完成后，调用 [java-interview-direct-follow-up](/C:/Users/Administrator/.codex/skills/java-interview-direct-follow-up/SKILL.md:6) 确定直接追问。

有直接追问时，在当前答题文档中新增该追问的章节，写明追问题干和口述，再把每道追问作为当前题，从[单篇整理、复核与追问](/C:/Users/Administrator/.codex/skills/java-interview-single-doc-revision-and-follow-up/SKILL.md:6)重新开始。每道追问复核后，继续在当前文档中处理它的直接追问。

当前题没有直接追问时结束该分支，返回上一级处理下一道追问。主问题及其各层追问全部处理完毕后，本次答题文档整理结束。
