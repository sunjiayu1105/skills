---
name: java-interview-question-doc-review
description: 复核单篇 Java 面试问题文档、汇总或清单中的答案、证据、参数和关联文档。
---
确定待复核文档所属专题后，先按[读取或创建专题 README](/C:/Users/Administrator/.codex/skills/java-interview-topic-readme/SKILL.md:6)取得专题规则，再按[记录 Skill 执行情况](/C:/Users/Administrator/.codex/skills/java-interview-skill-log/SKILL.md:6)登记本次执行。

# 1 单篇面试文档复核步骤

## 1.1 复核全文并修正问题

1. **复核顺序** 每轮依次[确定复核范围](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:23)、[检查正文是否易于理解](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:57)、[检查答案、问题内容和详细方案](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:77)、[核实技术结论、参数和来源](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:209)、[核对文档结构、编号和关联引用](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:305)、[核对整理结果](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:369)，覆盖全文及受影响的关联内容。

2. **修正问题** 发现有依据且在授权范围内的问题，逐项修正。

3. **核对编写要求**

   - 复核答题文档时，按本篇问题、问题内容和实际使用的章节，逐项对照[面试文档编写细则](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:6)中适用的要求。

   - 需要修正时，按对应条款修改并复查。日常复核发现编写要求缺少对应的复核步骤、步骤覆盖不全或两处规定冲突时，按[核对复核规则](/C:/Users/Administrator/.codex/skills/java-interview-skill-change-review/SKILL.md:25)报告具体差异并逐项确认。

4. **本轮收尾** 完成本轮复核和修正后，[执行 AI 自检](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:373)。

### 1.1.1 确定复核范围

1. **全文范围** 逐节检查本篇实际包含的内容，包括正文、附表、示例、代码、引用和待确认事项。

2. **适用场景** 先核对用户本次要求和适用的已确认规则。复核 `问题整理结果.md` 时，从专题《内容汇总》和本轮确认中核对规则，本节涉及「已确认规则」的检查以这两处为准。

3. **关联文档** 复核答题文档时，结合本篇的「已确认规则」和《内容汇总》中与本题相关的待确认、待验证事项和异议与分析，列出本轮需要一并检查的关联文档。[核对问题、问题内容和依据](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:8)

4. **答题文档的阅读顺序** 先看题目，再单独通读「答案」。有详细方案时，再核对方案及其与答案的关系。

5. **已确认要求**

   - 对照用户本轮确认的编写要求，检查「已确认规则」是否逐条写清。

   - 核对正文是否符合本轮确认的要求。

6. **规则变更**

   - 修改影响专题《内容汇总》时，核对拟同步的完整表述是否逐条经用户确认，并检查汇总与对应问题是否同步。变更已确认内容时，同时核对是否向用户说明了变更及影响。

   - 用户确认了具体替换文本时，核对文档措辞是否与确认文本一致。[《内容汇总》关联内容同步](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:75)

7. **汇总范围** 对照应汇总的文档清单检查有无遗漏。

8. **汇总结论** 逐项核对汇总结论是否与对应文档的最新结论一致。

9. **本题与清单的对应关系** 复核单篇答题文档时，在正式《问题清单》中找到本题，打开该条目的答题链接，核对目标是否为当前文档，并确认文档回答的是清单中的这道题。

10. **按题型检查答案** 对照[按题目类型编写答案](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:44)逐项检查本题所属类型应讲清的内容。

11. **追问边界** 检查本题是否答清题干、覆盖已确认的问题内容，再检查由追问展开的细节是否放到了对应文档。

12. **授权范围** 对照修改前后的内容，逐项核实本次要求和授权范围。

### 1.1.2 检查正文是否易于理解

1. **逐段试读**

   - 从懂 Java、第一次接触本项目的读者角度逐段通读正文。

   - 遇到需要猜测术语含义、指代对象或前后因果关系才能读懂的地方，直接改写。

   - 第一次提到项目术语时，用一句话说明它在当前场景里具体指什么。

   - 试读流程说明时，只根据已读到的内容复述一遍。

   - 若原文列出了几个对象，却要靠自己补出某一步才能说明它们之间的关系，就把缺少的动作写回原文。

   - 某项做法的理由影响理解时，用一句话说明它解决了什么具体问题。

   **示例** “批次游标”可以说成“每处理完一页，就记下这页最后一条流水的主键，下次从比它大的第一条接着读”。

2. **改写后复查** 改写后重读该段，核对技术含义和结论成立的条件。

### 1.1.3 检查答案、问题内容和详细方案

1. **答案开头**

   - 对照题干和问题内容，单独读第一段，检查这段话能否自然地说出口，并直接回答题目。



   - 追问和独立问题检查第一段是否给出了本题结论。

   - 一段已经答清时，答案可以到此结束。[开头](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:38)

2. **整体方案**

   - 题干要求说明整体方案时，通读本题的答案，逐问核对是否答全。题干问到完成条件或阶段交接时，检查答案是否在讲到该环节时说清条件。



3. **问题内容覆盖**

   - 逐项对照题干和本题已确认的问题内容，删去与本题无关的内容。需要调整已确认的问题内容时，先请用户确认。

   - 先只看题干和答案，检查题干问到的事情是否都已回答。再逐项对照已确认的问题内容，找出直接回答每一项的句子。只提到名称的，补清本题要求的判断、理由或条件，讲到已确认的深度。

   - 有追问时，检查每个追问是否答清相对主问题新增的内容，重复的背景只保留理解该追问所需的部分。[承接上一级问题](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:40)

   - 对照主问题与各追问的题干和问题内容，检查主问题是否答全，交给追问的示例和步骤是否由对应追问展开。[按题目类型编写答案](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:44)

   - 对照本题已确认的考查内容，按[由追问承接的示例和具体操作步骤](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:36)核对示例是否在对应题目中展开。

   - 追问中使用示例时，按[用例子讲清哪个条件影响了什么判断或结果](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:74)检查示例是否讲清了条件及其影响。

   - 发现重复时，先对照两题已确认的考查内容。某篇答案越界的，在该篇修正；两题的范围本身重叠，或移动示例会改变已确认范围的，列出各题需要调整的内容，先请用户确认。

   - 从第一次听到本项目的面试官角度，检查候选人能否直接回答题目，按自然顺序讲清各项问题内容，并覆盖已确认的场景和深度。

   - 写复核结果前，只看题干和答案，从头读一遍。

   - 题干问到的每一件事都要能从答案里听到答案。

   - 需要听者自己补出前提或推断原因的地方，改清楚后再从头读一遍。

   - 试读时，跳过小标题、链接和代码块，把候选人准备说出口的话连起来读。

   - 换段后，如果听者需要回看小标题才知道正在讲哪一步，先检查段落顺序。

   - 顺序合理时，在正文中补清两段之间缺少的条件、动作或结果。

   **示例** 上一段讲“每搬完一页，就记下这一页最后一条流水的主键”，下一段的小标题是“开始对账”。如果正文直接说“然后开始对账”，听起来像是每搬完一页就对账。可以改成“按这个进度继续往后搬。直到在本批范围内成功查到空页，并确认前面各页的写入和进度都已保存，才把批次记为完成，开始对账。”

4. **多场景作答** 同一道题在不同场景下有不同做法时，检查答案是否先说明各自的适用条件，再分别讲清具体做法。[多场景](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:52)

5. **独立作答** 理解回答必须借助详细方案时，把缺少的关键前提或步骤补到答案中。[独立作答](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:70)

6. **精简答案** 逐段试读。精简答案时，保留原意和听者理解答案所需的信息。

7. **详细方案的补充内容**

   - 本篇含有详细方案时，按[编写详细方案](/C:/Users/Administrator/.codex/skills/java-interview-detailed-plan/SKILL.md:6)检查补充的实现细节。

   - 检查其中的补充内容是否与本题有关，以及答案是否已能独立答清。

8. **核心实现** 核心问题内容涉及实现时，保留讲清它所需的关键代码、配置、注释或设置理由。[实现细节](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:62)

9. **重复解释** 前后段解释重复时，合并共同部分，保留各自的条件和限制。

10. **讲述顺序**

    - 结论早于必要解释时，调整讲述顺序。

    - 题目问一个流程时，按实际发生的顺序讲。

    - 前一步的结果决定下一步能否开始时，说清满足什么条件才能继续。

    - 工期估算等补充内容，放在流程讲完后。[答案](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:30)

11. **场景流程** 按题目要求的每个场景，从触发事件走到结束条件。逐步追问谁在什么条件下对什么对象做了什么，结果怎样影响下一步。

12. **并发条件** 遇到并发操作，讲清当前请求凭什么继续。

13. **事务范围** 涉及事务时，指出哪些写入一起提交。

    **示例** 首次启动批次时，只有状态更新命中一行的实例，才在同一事务里保存扫描范围并创建任务。该实例确认事务提交成功后，再派发任务。

14. **阶段交接** 本题涉及多个阶段时，检查前一步留下的消息、任务或状态由谁在何时使用，以及这次交接解决什么问题。[流程说明](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:61)

15. **选择理由**

    - 对照题干和考查内容，本题需要解释方案选择时，检查答案是否讲清选择依据。

    - 听者需要业务背景才能理解选择依据时，检查答案是否先交代相关前提，再讲清原有做法可能遇到什么问题，以及所选方案怎样解决这个问题。

    - 本题回答中提到的选择由追问展开时，打开引出该追问的原句旁的链接，核对目标文档是否回答了“为什么这样选”。[方案选择](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:54)

16. **机制边界** 对机制，检查它保护哪些操作、保护在何处结束。

17. **机制分工** 同一回答涉及多个机制时，逐个核对答案是否讲清该机制具体做什么、解决哪个问题，以及哪些问题仍需由其他机制解决。[机制分工](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:58)

18. **故障后果** 对故障，从异常发生后留下的实际状态出发，检查后续流程会怎样判断、采取什么动作，是否足以推出所述后果。

19. **表达准确** 遇到含糊的简称、指代或动作，改成听者能够辨认的对象和做法。

20. **详细方案的可读性** 有详细方案时，从懂 Java、首次接触本项目的读者角度，检查需要展开的做法和理由能否读懂。

21. **答案与方案一致** 同一事项在答案和详细方案中的结论、成立条件、适用范围，以及方案确认、实现和验证状态应当一致。

22. **补充内容的相关性** 逐段核对详细方案与本题的关系。补充答案中未涉及的内容时，检查它是否有助于回答本题。

23. **结论的展开** 重述答案结论时，检查是否只保留理解该段所需的说明，并进一步讲清具体做法、理由或适用条件。[展开内容](/C:/Users/Administrator/.codex/skills/java-interview-detailed-plan/SKILL.md:10)

24. **题干前提与范围**

    - 检查题干能否用面试官提问前已知的信息提出。

    - 检查题干是否覆盖已确认的考查内容。

25. **跨题归属** 同一机制涉及多道题时，逐篇对照已确认的考查内容。若某个细节由追问承接，检查主问题是否只讲了答清本题所需的结论，以及对应追问是否讲清了该细节。

26. **题目调整**

    - 题干措辞有误时，给出建议问法。

    - 需要修改已确认的问题时，请用户确认并更新《问题清单》，再同步修改受影响的答题文档。

28. **答案分段** 按《问题清单》整理时，检查每道问题的答案是否只有一段。其他整理任务按[分段](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:60)检查。

### 1.1.4 核实技术结论、参数和来源

1. **技术依据** 查阅正文实际引用的资料或验证结果，核对执行主体、动作、对象、组件关系及结论的成立条件。有疑点时重新核实。

2. **来源待确认** 引用无法查阅或不能判断是否支持结论时，在对应语句旁标明「来源待确认」，说明影响哪项结论。

3. **详细方案的引用位置** 详细方案引用资料支持某项结论时，检查来源是否标在该结论旁。[引用位置](/C:/Users/Administrator/.codex/skills/java-interview-detailed-plan/SKILL.md:16)

4. **来源待确认** 引用处标有「来源待确认」时，核对《内容汇总》是否写明需要核验的具体内容，并检查答题文档是否链接到对应事项。[面试答题文档中的来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:247)

5. **验证材料不足**

   - 复核方案类问题时，按[方案类问题](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:209)检查正文和《内容汇总》的对应事项，删除仅因方案尚未实现而添加的验证说明。

   - 题目要求判断实际实现或运行结果时，核对结论是否有代码、配置或运行记录支持。

   - 证据不足时，按[面试答题文档中的来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:247)说明缺少的依据和受影响的结论。

   - 复核记录只写实际执行的检查及其结果。

6. **事实与状态** 对照材料区分示例、建议、已确认方案、实际实现和已验证效果。

   - 试读时跳过状态标签，只听候选人准备说出口的话，判断哪些是计划采取的做法，哪些是根据条件估算的结果，哪些是项目实际做过或测得的。

   - 答案传达的意思与材料不一致时，修改对应句子的措辞。

   **示例** 材料只给了估算条件，答案却说“我们搬完这批流水用了大约 17 个小时”，听起来像是实际耗时。可以改成“如果单线程平均每秒能搬完 5000 条，3 亿条连续搬完，估计要 16 小时 40 分钟。”

7. **答案来源**

   - 逐句核对来源链接是否紧跟在它支持的句子后。

   - 同一段引用多份资料时，逐个打开链接，核对原文是否支持对应句子。[面试答题文档中的来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:247)

8. **就地标注**

   - 按[面试答题文档中的来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:247)逐一检查五种标签是否使用「」和普通字重，标签后是否留一个半角空格。

   - 核对标签是否位于对应内容的开头。

   - 状态只适用于段中部分内容时，检查标签是否放在相关句子的开头。

9. **状态标识** 待确认、待验证和有异议的内容，要与《内容汇总》对应事项及链接一致。

10. **待核实事项的影响** 待确认或待验证事项影响正文结论时，检查对应段落是否写清受影响的判断，并链接到《内容汇总》中具体的待确认或待验证事项。[面试答题文档中的来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:247) · [项目事实与验证情况](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:197)

11. **分歧及影响**

    - 正文涉及异议时，检查对应做法或判断旁是否标明「有异议」并链接到《内容汇总》中对应的分歧记录。

    - 分歧影响本题结论时，检查汇总条目是否说明具体影响。

12. **已解决的异议** 异议解决后，核对正文和《内容汇总》的「异议与分析」是否已同步更新。[异议与分析](/C:/Users/Administrator/.codex/skills/java-interview-dispute-analysis/SKILL.md:6)

13. **事项拆分** 检查每条记录是否只包含一个需要确认或验证的事项。多个事项合在一条时，逐项拆开。

14. **待确认与待验证**

    - 需要补充信息、确认事实或由用户决定的，标为「待确认」。

    - 本题要求判断实际实现或运行结果，且现有证据不足时，检查对应结论是否标为「待验证」，并链接到汇总中写明待核实行为或结果的条目。[面试答题文档中的来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:247) · [事项记录](/C:/Users/Administrator/.codex/skills/java-interview-pending-items/SKILL.md:8)

15. **事项更新**

    - 逐条对照本轮取得的确认答复或验证结果，检查《内容汇总》中的事项是否仍待处理。

    - 事项已解决时，核对正文是否写明结论及必要依据，并更新各处状态。

    - 各处表述一致后，从《内容汇总》的待办章节移除已解决的条目。

    - 只解决了一部分时，保留仍待确认或验证的具体事项。[事项更新](/C:/Users/Administrator/.codex/skills/java-interview-pending-items/SKILL.md:16)

16. **参数说明** 按[数值参数说明](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:179)核对参数用途、适用条件、单位和取值依据。

17. **参数设置** 题目问怎样设置时，逐个场景检查初值怎么定、何时调整。[数值参数说明](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:179)

18. **取值待确认**

    - 实际值未知时，标注「实际取值待确认」。

    - 已知取值但缺少理由时，标注「取值依据待确认」。

19. **示例和压测值** 示例值和建议压测值也要说明用途并标明性质。

20. **公式** 用公式估算时，检查正文是否先单独一行写出完整公式，再代入数值。

21. **算例复算**

    - 举例计算时，核对正文是否说明每个数代表什么。

    - 核对正文是否给出计算结果。

    - 按文中的数值和单位复算。[数值参数说明](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:179)

22. **取值合理性** 题目要求判断取值是否合理时，用项目数据算出可确定的工作量或任务数，结合运行条件解释结果。材料不足时，指出缺少哪项数据、影响哪个判断。

### 1.1.5 核对文档结构、编号和关联引用

1. **链接文字** 逐一核对链接，检查可点击的文字是否先写目标内容的类型，再写具体主题，并与实际指向的文档或章节一致。[面试答题文档中的来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:247)按[多个文档链接分行展示](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:243) 检查全文各处并列的文档链接。

2. **章节编排**

   - 按文档用途检查章节取舍和顺序。复核 `问题整理结果.md` 时，逐题核对题干标题、「答案」、追问及答案的顺序，以及全部追问之后的「整理结果」和「复核结果」；有追问时，检查主问题及其所有层级的追问题干是否都直接写在主问题下面，并使用统一的同级标题。[章节顺序](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:20)

   - 检查标题编号。按[有序列表](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:29) 核对正文列表与嵌套列表的格式和编号。

3. **一级标题** 检查一级标题的编号是否从 `1` 开始，并按[标题与编号](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:239)核对同级编号是否连续。

4. **标题层级与格式**

   - 检查子标题是否归在对应的上级标题下。

   - 按[标题与编号](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:239) 检查二级及以下标题的层级和同级编号。

   - 检查各级标题能否概括对应内容。

   - 检查标题与正文之间是否留有空行。[标题和列表格式](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:26)

5. **技术栈说明**

   - 核对篇首「说明」中的技术栈版本。

   - 核对正文中对应内容的来源链接。[面试答题文档中的来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:247)

6. **问题条目**

   - 使用正式《问题清单》时，按[题干标题](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:20)核对题干。核对标题名称时忽略章节编号。

   - 使用正式《问题清单》时，打开本题已确认的条目，逐项比对题干、问题内容、入选理由和直接上下级关系。答题文档有遗漏或与清单不一致时，按清单校正。若清单条目本身需要变更，先请用户确认。

7. **追问文档链接**

   - 打开答案中引出追问的原句旁的链接，检查链接是否指向当前答题文档中回答该追问的章节。

   - 对本篇涉及的每一对直接上下级关系，按正式清单核对双向链接。从追问的「直接上级」打开上级文档，再从该文档的「直接下级」点回原追问。发现缺链或错链时，按清单修正，再打开两端核对。

   - 检查链接文字是否写明具体追问。同一处引出多个追问时，检查链接是否在该处下方用 Markdown 列表逐行展示。

8. **详细方案链接** 按[关联答案](/C:/Users/Administrator/.codex/skills/java-interview-detailed-plan/SKILL.md:14)检查答案中应提供的详细方案链接。

9. **本地链接跳转**

   - 按[本地行号链接](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:227)核对文字、路径和目标起始行，并在 Codex 阅读器中逐一点击。

   - 未实际点击时，在复核结果中注明跳转效果待验证。

10. **关联影响**

    - 检查本篇其他章节及关联文档，包括其他目录中受影响的文档和链接。

    - 授权范围内的内容同步修正，超出范围时说明具体影响并请用户确认。

11. **答题文档编号与链接** 单篇复核涉及文件名、题目顺序或答题链接时，按该题在正式《问题清单》中的位置核对编号，并检查本次变动影响的文档和链接。

12. **顺序修正**

    - 编号与正式《问题清单》已确认的顺序不一致时，按[按清单顺序给文件编号并更新引用](/C:/Users/Administrator/.codex/skills/java-interview-answer-doc-update/SKILL.md:18)修正本次复核涉及的文档及受影响的引用。

    - 逐项打开受影响的链接，核对题目和目标文档。

### 1.1.6 核对整理结果

本轮对本篇执行过 `java-interview-question-doc-organization` 时，按[整理结果](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-organization/SKILL.md:75)核对整理记录。对 `问题整理结果.md`，逐题核对本次处理的问题及其全部追问，确认只保留一份位于全部追问之后的「整理结果」，并检查是否写明实际整理时间、修改内容或保留原文的核对依据，以及仍影响本题的待确认事项。本轮只执行复核时，可以没有本轮整理记录。本轮已执行 `java-interview-question-doc-organization`，但尚未整理正文时，检查「整理结果」是否写明原因。

## 1.2 执行 AI 自检

1. **执行自检** 对本轮复核后的文档执行[AI自检](/C:/Users/Administrator/.codex/skills/java-interview-answer-self-check/SKILL.md:7)。

2. **修正问题** 发现有依据且在授权范围内的问题，逐项修正。

3. **待核实事项** 复核或 AI 自检中遇到仍需补充资料、由用户决定或通过验证才能确定的事项，在《内容汇总》的「待确认或待验证事项」中写明具体事项及其影响。

4. **分歧记录** 对有异议的要求或结论，在《内容汇总》的「异议与分析」中写明具体分歧和判断依据。

5. **异议依据** 逐条核对「异议与分析」中的判断及其依据。文中判定某项要求或结论有误时，检查是否指出具体错误，并给出足以证明该错误的依据。

6. **个人判断** 属于个人判断时，检查是否明确标为「个人观点」。[异议与分析](/C:/Users/Administrator/.codex/skills/java-interview-dispute-analysis/SKILL.md:6)

## 1.3 判断是否需要重新复核

1. **重新复核** 本轮复核或 AI 自检只要有一处修正，就从[复核全文并修正问题](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:9)开始下一轮，重新复核并执行 AI 自检。

2. **结束复核**

   - 如果还有事项需要确认或验证，检查正文是否写清哪些结论仍待确认或验证，再检查链接指向的汇总条目是否写清具体事项及其影响。

   - 本轮复核和 AI 自检都找不到需要修改的地方时，就可以结束复核，并[记录复核结果](/C:/Users/Administrator/.codex/skills/java-interview-question-doc-review/SKILL.md:397)。

## 1.4 记录复核结果

1. **复核时间** 本轮对本篇执行了 `java-interview-question-doc-review`，将本轮「复核结果」写在本次复核问题的全部追问之后。记录以实际复核时的本地时间开头，格式为 `yyyy-MM-dd HH:mm:ss`。

2. **复核结论** 在问题及其全部追问之后的「复核结果」中简要写明发现的问题、修正后的核对结果，以及仍待核实事项的汇总链接。正文无需修改时，写明检查范围和结论。

3. **核对复核结果** 写完后重读「复核结果」小节，确认只保留本轮一条复核记录，开头为本轮实际复核时间，正文写清实际检查的内容和结论。发现问题时，修正后重读本节。
