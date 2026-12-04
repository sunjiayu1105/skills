---
name: java-interview-doc-review
description: 复核单篇 Java 面试答题文档、汇总或导航时，检查口述、证据、参数和关联文档。
---
处理文档时，先按[记录 Skill 执行情况](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:16)登记本次执行。

# 1 单篇面试文档复核步骤

## 1.1 复核全文并修正问题

1. **复核顺序** 每轮依次[确定复核范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:19)、[检查正文是否易于理解](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:43)、[检查面试口述、考点和详细方案](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:49)、[核实技术结论、参数和来源](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:109)、[核对文档结构、编号和关联引用](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:157)，覆盖全文及受影响的关联内容。

2. **修正问题** 发现有依据且在授权范围内的问题，逐项修正。

3. **核对编写要求** 复核答题文档时，按本篇题目、答题范围和实际使用的章节，逐项对照[面试文档编写细则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:6)中适用的要求。需要修正时，按对应条款修改并复查。

4. **本轮收尾** 完成本轮复核和修正后，[执行 AI 自检](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:193)。

### 1.1.1 确定复核范围

1. **全文范围** 逐节检查本篇实际包含的内容，包括正文、附表、示例、代码、引用和待确认事项。

2. **适用场景** 先核对用户本次要求和本篇「已确认规则」，明确每项要求适用的场景。

3. **关联文档** 复核答题文档时，结合本篇已有的「已确认规则」「待确认或待验证事项」和「异议与分析」，列出本轮需要一并检查的关联文档。[开始整理](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:8)

4. **答题文档的阅读顺序** 先看题目，再单独通读「面试口述版本」。有详细方案时，再核对方案及其与口述的关系。

5. **已确认要求** 对照用户本轮确认的本篇编写要求，逐条检查「已确认规则」是否写清具体要求，并核对正文是否符合这些要求。

6. **规则变更** 已有规则发生变更时，核对变更内容是否经用户确认。用户确认了具体替换文本时，核对文档措辞是否与确认文本一致。[已确认规则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:92)

7. **汇总范围** 对照应汇总的文档清单检查有无遗漏。

8. **汇总结论** 逐项核对汇总结论是否与对应文档的最新结论一致。

9. **导航条目** 逐题核对答题范围、候选理由和答题链接，确认目标文档实际回答了这道题。

10. **整体方案** 对整体方案题，检查答题范围是否用本题的具体内容写清关键环节及其配合方式。

11. **追问边界** 某个环节另有追问时，检查范围是否写明总述讲到什么结论，以及哪个具体问题由哪道追问展开。[整体方案的答题范围](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:50)

### 1.1.2 检查正文是否易于理解

1. **逐段试读** 从懂 Java、第一次接触本项目的读者角度逐段通读正文。遇到需要猜测术语含义、指代对象或前后因果关系才能读懂的地方，直接改写。

2. **改写后复查** 改写后重读该段，核对技术含义和结论成立的条件。

### 1.1.3 检查面试口述、考点和详细方案

1. **口述开头** 对照本题的问题、考点和答题范围，单独读第一段，检查这段话能否自然地说出口，并直接回答题目。总述题检查第一段是否概括了整体方案，段前是否有“总述”小标题。追问和独立问题检查第一段是否给出了本题结论。一段已经答清时，口述可以到此结束。[开头](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:56)

2. **总述深度** 对照《问题导航》中本题和相关追问的题目、考点与答题范围，判断本题是否需要串起多个环节，并由追问展开各环节的具体做法。属于总述题时，逐个环节核对追问中对上一级答案的范围说明，检查口述是否讲清衔接下一步所需的前提、动作和结果。发现某处细节只回答追问时，指出它属于哪道追问，并按本题范围收住。[开始整理](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:10) · [答题范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:48)

3. **考点覆盖** 从第一次听到本项目的面试官角度，检查候选人能否直接回答题目，按自然顺序讲清各个考点，并覆盖已确认的场景和深度。

4. **多场景作答** 同一道题在不同场景下有不同做法时，检查口述是否先说明各自的适用条件，再分别讲清具体做法。[多场景](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:62)

5. **独立作答** 理解回答必须借助详细方案时，把缺少的关键前提或步骤补到口述中。[独立作答](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:50)

6. **精简口述** 逐段试读。精简口述时，保留原意和听者理解答案所需的信息。

7. **详细方案的补充内容** 仅供实现参考的细节放入详细方案。其他与本题有关的补充内容，口述已能独立答清时，可在详细方案中展开。

8. **核心实现** 核心考点涉及实现时，保留讲清它所需的关键代码、配置、注释或设置理由。[实现细节](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:68)

9. **重复解释** 前后段解释重复时，合并共同部分，保留各自的条件和限制。

10. **讲述顺序** 结论早于必要解释时，调整讲述顺序。[面试口述版本](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:46)

11. **场景流程** 按题目要求的每个场景，从触发事件走到结束条件。逐步追问谁在什么条件下对什么对象做了什么，结果怎样影响下一步。

12. **并发条件** 遇到并发操作，讲清当前请求凭什么继续。

13. **事务范围** 涉及事务时，指出哪些写入一起提交。

   **示例** 首次启动批次时，只有状态更新命中一行的实例，才在同一事务里保存扫描范围并创建任务。该实例确认事务提交成功后，再派发任务。

14. **阶段交接** 复核功能总述时，还要检查前一步留下的消息、任务或状态由谁在何时使用，以及这次交接解决什么问题。[流程说明](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:57)

15. **选择理由** 口述中提到方案选择时，检查是否讲清了为什么选这个方案。如果理解这个选择需要业务背景，再检查口述是否先交代了相关业务前提，接着说明原有做法可能遇到什么问题，以及采用所选方案后，处理结果会怎样变化。[方案选择](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:64)

16. **机制边界** 对机制，检查它保护哪些操作、保护在何处结束。

17. **机制分工** 同一回答涉及多个机制时，逐个核对口述是否讲清该机制具体做什么、解决哪个问题，以及哪些问题仍需由其他机制解决。[机制分工](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:66)

18. **故障后果** 对故障，从异常发生后留下的实际状态出发，检查后续流程会怎样判断、采取什么动作，是否足以推出所述后果。

19. **表达准确** 遇到含糊的简称、指代或动作，改成听者能够辨认的对象和做法。

20. **详细方案的可读性** 有详细方案时，从懂 Java、首次接触本项目的读者角度，检查需要展开的做法和理由能否读懂。

21. **口述与方案一致** 同一事项在口述和详细方案中的结论、成立条件、适用范围，以及方案确认、实现和验证状态应当一致。

22. **补充内容的相关性** 逐段核对详细方案与本题的关系。补充口述中未涉及的内容时，检查它是否有助于回答本题。

23. **结论的展开** 重述口述结论时，检查是否只保留理解该段所需的说明，并进一步讲清具体做法、理由或适用条件。[展开内容](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:84)

24. **题干前提与范围** 题干应当能用面试官提问前已知的信息提出，并覆盖已确认的答题范围。

25. **跨题归属** 同一机制涉及多道题时，从《问题导航》逐题打开答题文档，按各题范围核对。功能总述中某个细节仅回答独立追问时，检查其归属。

26. **题目调整** 题干措辞有误时给出准确问法。需要增删考点或调整范围时，说明依据、拟调整的问题和范围，待用户确认后再更新导航和受影响的答题文档。

27. **口述字符数** 按[字符数](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:78)复算当前口述内容，核对「口述内容字符数：N」的数值、位置和前后空行。复核中改动了口述小标题或正文时，按修改后的内容重新统计并更新该说明。

28. **口述分段** 按分段规则检查口述是否需要小标题。需要时，逐个阶段核对是否有对应的小标题，以及标题能否概括该阶段要做什么。[分段规则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:60)

### 1.1.4 核实技术结论、参数和来源

1. **技术依据** 查阅正文实际引用的资料或验证结果，核对执行主体、动作、对象、组件关系及结论的成立条件。有疑点时重新核实。

2. **来源待确认** 引用无法查阅或不能判断是否支持结论时，在对应语句旁标明「来源待确认」，说明影响哪项结论。

3. **详细方案的引用位置** 详细方案引用资料支持某项结论时，检查来源是否标在该结论旁。[引用位置](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:88)

4. **篇末来源记录** 引用处标有「来源待确认」时，核对篇末「待确认或待验证事项」是否写明需要核验的具体内容。[来源待确认](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:34)

5. **验证材料不足** 复核方案类问题时，按[方案类问题](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:203)检查正文和篇末待办，删除仅因方案尚未实现而添加的验证说明。题目要求判断实际实现或运行结果时，核对结论是否有代码、配置或运行记录支持。证据不足时，按[标注来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:22)说明缺少的依据和受影响的结论。复核记录只写实际执行的检查及其结果。

6. **事实与状态** 对照材料区分示例、建议、已确认方案、实际实现和已验证效果。

7. **口述来源** 逐段核对口述中的参考链接是否放在其所支持内容的段末。不同内容分别来自不同资料时，检查是否已按来源分段、各段链接是否对应。[参考来源](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:52)

8. **就地标注** 按[状态标签](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:36)逐一检查五种标签是否使用「」和普通字重，标签后是否留一个半角空格。核对标签是否位于对应内容的开头。状态只适用于段中部分内容时，检查标签是否放在相关句子的开头。

9. **篇末状态** 待确认、待验证和有异议的事项，要与篇末对应记录一致。

10. **待核实事项的影响** 待确认或待验证事项影响正文结论时，检查对应段落是否写清受影响的判断，以及作出该判断还需要确认或验证什么。[标注来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:22) · [项目事实与验证情况](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:191)

11. **分歧及影响** 正文涉及异议时，检查对应做法或判断旁是否标明「有异议」并写清分歧。分歧影响本题结论时，检查正文是否就地说明具体影响。

12. **已解决的异议** 异议解决后，核对正文和「异议与分析」是否已同步更新。[有异议](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:32)

13. **事项拆分** 检查每条记录是否只包含一个需要确认或验证的事项。多个事项合在一条时，逐项拆开。

14. **待确认与待验证** 需要补充信息、确认事实或由用户决定的，标为「待确认」。本题要求判断实际实现或运行结果，且现有证据不足时，检查对应结论是否标为「待验证」，并写明需要核实的行为或结果。[标注来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:22) · [待确认或待验证事项](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:98)

15. **事项更新** 逐条对照本轮取得的确认答复或验证结果，检查篇末事项是否仍待处理。事项已解决时，核对正文是否写明结论及必要依据，并更新各处状态。各处表述一致后，从篇末移除已解决的条目。只解决了一部分时，保留仍待确认或验证的具体事项。[事项更新](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:100)

16. **参数说明** 按[数值参数说明](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:177)核对参数用途、适用条件、单位和取值依据。

17. **参数设置** 题目问怎样设置时，逐个场景检查初值怎么定、何时调整。[参数取值](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:72)

18. **取值待确认** 实际值未知时标注「实际取值待确认」，已知取值但缺少理由时标注「取值依据待确认」。

19. **示例和压测值** 示例值和建议压测值也要说明用途并标明性质。

20. **公式** 用公式估算时，检查正文是否先单独一行写出完整公式，再代入数值。

21. **算例复算** 举例计算时，核对正文是否说明每个数代表什么、是否给出计算结果，再按文中的数值和单位复算。[计算示例](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:74)

22. **取值合理性** 题目要求判断取值是否合理时，用项目数据算出可确定的工作量或任务数，结合运行条件解释结果。材料不足时，指出缺少哪项数据、影响哪个判断。

23. **链接文字** 逐一核对链接，检查可点击的文字是否先写目标内容的类型，再写具体主题，并与实际指向的文档或章节一致。[链接文字](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:24)

### 1.1.5 核对文档结构、编号和关联引用

1. **章节编排** 按文档用途检查章节取舍、顺序和标题编号。[章节顺序](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:18)

2. **一级标题** 检查全文是否只有一个一级标题，标题文字是否与去掉 `.md` 后的完整文件名一致。

3. **标题层级与格式** 核对各章是否从二级标题开始，子标题是否归在对应主题下、同级编号是否连续，并检查各级标题能否概括对应内容、标题与正文之间是否留有空行。[标题和编号](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:20)

4. **技术栈说明** 核对篇首「说明」中的技术栈版本和正文中对应内容的来源链接。[说明](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:38)

5. **问题条目** 对照《问题导航》，检查答题文档的「问题」章节是否完整保留了本题条目的内容和顺序。「考点」和「候选理由」应各有一个小标题。导航中有「答题范围」时，也应为它单设小标题。「考点」下应使用有序列表，每项列出一个考点。[问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:42)

6. **上一级问题** 如果本题承接另一道题，对照《问题导航》中的承接关系，检查本篇「说明」是否链接到直接上一级问题的答题文档。

7. **总述的追问链接** 功能总述的段末追问链接应指向该段考点，文末「相关追问」应指向对应答题文档。

8. **详细方案链接** 按[关联口述](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:86)检查口述中应提供的详细方案链接。

9. **本地链接跳转** 按[本地行号链接](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:215)核对文字、路径和目标起始行，并在 Codex 阅读器中逐一点击。未实际点击时，在复核结果中注明跳转效果待验证。

10. **授权范围** 对照修改前后的内容，逐项核实本次要求和授权范围。

11. **关联影响** 检查本篇其他章节及关联文档，包括其他目录中受影响的文档和链接。授权范围内的内容同步修正，超出范围时说明具体影响并请用户确认。

12. **文件名前缀** 新建或改名的材料文件使用三位数字和下划线开头。

13. **专题编号** 按[专题划分与公共说明](/C:/Users/Administrator/.codex/skills/java-interview-topic-organization/SKILL.md:7)确定核对范围，检查各业务专题是否分别从 `001` 连续编号、有无重号，按[按阅读顺序分配文档编号](/C:/Users/Administrator/.codex/skills/java-interview-doc-organization/SKILL.md:85)处理编号冲突。

14. **前置文档** 对照最终清单，按[确定前置文档的名称和排列顺序](/C:/Users/Administrator/.codex/skills/java-interview-doc-organization/SKILL.md:125)核实前置文档的名称、顺序和保留要求。

15. **文件顺序** 查看本轮各篇答题文档的实际文件名，按文件名开头的三位数字从小到大排序。

16. **主分文档顺序** 检查每篇主文档是否排在其直接分文档之前。总述文档与展开各阶段的分文档也按此核对。用户已指定其他顺序时，按指定顺序核对。

17. **顺序修正** 发现顺序有误时，调整文件名中的编号，同步更新一级标题、《问题导航》和相关引用，再按实际文件名复查顺序。

## 1.2 执行 AI 自检

1. **执行自检** 对本轮复核后的文档执行[AI自检](/C:/Users/Administrator/.codex/skills/java-interview-answer-self-check/SKILL.md:7)。

2. **修正问题** 发现有依据且在授权范围内的问题，逐项修正。

3. **待核实事项** 复核或 AI 自检中遇到仍需补充资料、由用户决定或通过验证才能确定的事项，在本篇的「待确认或待验证事项」中写明具体事项及其影响。

4. **分歧记录** 对有异议的要求或结论，在「异议与分析」中写明具体分歧和判断依据。

5. **异议依据** 逐条核对「异议与分析」中的判断及其依据。文中判定某项要求或结论有误时，检查是否指出具体错误，并给出足以证明该错误的依据。

6. **个人判断** 属于个人判断时，检查是否明确标为「个人观点」。[异议与分析](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:102)

## 1.3 判断是否需要重新复核

1. **重新复核** 本轮复核或 AI 自检只要有一处修正，就从[复核全文并修正问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:9)开始下一轮，重新复核并执行 AI 自检。

2. **结束复核** 如果还有事项需要确认或验证，检查正文是否写清哪些结论仍待确认或验证，再检查篇末是否写清具体事项及其影响。本轮复核和 AI 自检都找不到需要修改的地方时，就可以结束复核，并[记录复核结果](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:213)。

## 1.4 记录复核结果

1. **复核时间** 每条「复核结果」开头原样复制本篇本轮[整理结果](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:110)开头的整理时间。

2. **整理记录** 按[整理结果](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:110)核对本篇是否只保留最新一条整理记录，时间格式是否正确，并对照本轮实际操作检查记录内容。

3. **正文已修改** 修改了正文时，检查是否写明改了什么。

4. **保留原文** 核对后保留原文时，检查是否写明核对了哪些要求、原文为什么满足要求。

5. **未整理正文** 未执行正文整理时，检查是否写明原因。

6. **待核实事项** 仍有影响答题的待核实事项时，检查是否写明具体事项及其影响。

7. **复核结论** 在篇末「复核结果」中简要写明发现的问题、修正后的核对结果，以及仍待核实的事项。正文无需修改时，写明检查范围和结论。

8. **复核记录数量** 每篇保留最新一条复核结果。

## 1.5 检查复核规则对编写细则的覆盖情况

1. **提交前检查** 修改面试文档编写细则、细则引用的 Skill 或其他内容，或修改本复核规则后，在提交前检查整份编写细则。

2. **引用内容变更** 引用内容发生变更时，一并核对其中适用于文档编写的要求。

3. **用户要求检查** 用户要求检查覆盖情况时，也执行本节。

4. **日常复核发现问题** 日常复核答题文档时，如果发现复核规则对某项编写要求存在遗漏、覆盖不全或规定冲突，按本节「发现问题」「逐项确认」和「跳过事项」处理。

5. **覆盖判定** 逐条核对每项编写要求由哪个复核步骤检查。复核步骤直接引用对应条款，且检查内容和适用条件均与该要求一致时，判为已覆盖。[面试文档编写细则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:6)

6. **全部覆盖** 全部覆盖时，用一句话说明检查通过。

7. **发现问题** 发现遗漏、部分覆盖或规则冲突时，先报告问题总数，再逐项说明对应条款、具体差异和完整修改建议。

8. **逐项确认** 每次确认一项。用户同意后，修改并复查该项，再继续下一项。

9. **跳过事项** 用户要求跳过时，直接继续下一项。[变更检查与逐项确认](/C:/Users/Administrator/.codex/skills/java-interview-skill-writing-rules/SKILL.md:45)
