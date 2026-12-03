---
name: java-interview-doc-review
description: 复核单篇 Java 面试答题文档、汇总或导航时，检查口述、证据、参数和关联文档。
---
处理文档时，先按[记录 Skill 执行情况](/C:/Users/Administrator/.codex/skills/java-interview-doc-workflow/SKILL.md:16)登记本次执行。

# 1 单篇面试文档复核步骤

## 1.1 复核全文并修正问题

每轮依次[确定复核范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:13)、[检查正文是否易于理解](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:21)、[检查面试口述、考点和详细方案](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:25)、[核实技术结论、参数和来源](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:45)、[核对文档结构、编号和关联引用](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:55)，覆盖全文及受影响的关联内容。发现有依据且在授权范围内的问题，逐项修正。复核答题文档时，按本篇题目、答题范围和实际使用的章节，逐项对照[面试文档编写细则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:6)中适用的要求。需要修正时，按对应条款修改并复查。完成本轮复核和修正后，[执行 AI 自检](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:71)。

### 1.1.1 确定复核范围

逐节检查本篇实际包含的内容，包括正文、附表、示例、代码、引用和待确认事项。先核对用户本次要求和本篇「已确认规则」，明确每项要求适用的场景。 复核答题文档时，结合本篇已有的「已确认规则」「待确认或待验证事项」和「异议与分析」，列出本轮需要一并检查的关联文档。[开始整理](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:8)

- **答题文档。** 先看题目，再单独通读「面试口述版本」。有详细方案时，再核对方案及其与口述的关系。对照用户本轮确认的本篇编写要求，逐条检查「已确认规则」是否写清具体要求，并核对正文是否符合这些要求。已有规则发生变更时，核对变更内容是否经用户确认；用户确认了具体替换文本时，核对文档措辞是否与确认文本一致。[已确认规则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:90)
- **汇总文档。** 对照应汇总的文档清单检查有无遗漏，核对每项结论是否与对应文档的最新结论一致。
- **导航文档。** 逐题核对答题范围、候选理由和答题链接，确认目标文档实际回答了这道题。对整体方案题，检查答题范围是否用本题的具体内容写清关键环节及其配合方式。某个环节另有追问时，检查范围是否写明总述讲到什么结论，以及哪个具体问题由哪道追问展开。[整体方案的答题范围](/C:/Users/Administrator/.codex/skills/java-interview-topic-selection/SKILL.md:50)

### 1.1.2 检查正文是否易于理解

从懂 Java、第一次接触本项目的读者角度逐段通读正文。遇到需要猜测术语含义、指代对象或前后因果关系才能读懂的地方，直接改写。改写后重读该段，核对技术含义和结论成立的条件。

### 1.1.3 检查面试口述、考点和详细方案

1. **把口述当作一次独立回答。** 对照本题的「问题」「考点」和「答题范围」，单独读口述开头，检查它是否已经直接回答题目。总述题涉及已有独立追问时，检查「答题范围」是否写清本篇讲到哪一步、哪个具体问题由追问承接，再核对口述是否按这个范围展开。[答题范围](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:46) 从第一次听到本项目的面试官角度，检查候选人能否直接回答题目，按自然顺序讲清各个考点，并覆盖已确认的场景和深度。同一道题在不同场景下有不同做法时，检查口述是否先说明各自的适用条件，再分别讲清具体做法。[开头](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:54) 理解回答必须借助详细方案时，把缺少的关键前提或步骤补到口述中。

2. **检查每段话是否有用。** 逐段试读。精简口述时，保留原意和听者理解答案所需的信息。仅供实现参考的细节放入详细方案。其他与本题有关的补充内容，口述已能独立答清时，可在详细方案中展开。核心考点涉及实现时，保留讲清它所需的关键代码、配置、注释或设置理由。前后段解释重复时，合并共同部分，保留各自的条件和限制。结论早于必要解释时，调整讲述顺序。[面试口述版本](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:44)

3. **顺着流程走一遍。** 按题目要求的每个场景，从触发事件走到结束条件。逐步追问谁在什么条件下对什么对象做了什么，结果怎样影响下一步。遇到并发操作，讲清当前请求凭什么继续。涉及事务时，指出哪些写入一起提交。复核功能总述时，还要检查前一步留下的消息、任务或状态由谁在何时使用，以及这次交接解决什么问题。[流程说明](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:57)

   **示例** 首次启动批次时，只有状态更新命中一行的实例，才在同一事务里保存扫描范围并创建任务。该实例确认事务提交成功后，再派发任务。

4. **追问选择理由和故障后果。** 对方案选择，检查口述是否给出了影响选择的业务规则。对机制，检查它保护哪些操作、保护在何处结束。同一回答涉及多个机制时，逐个核对口述是否讲清该机制具体做什么、解决哪个问题，以及哪些问题仍需由其他机制解决。[方案选择](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:62) 对故障，从异常发生后留下的实际状态出发，检查后续流程会怎样判断、采取什么动作，是否足以推出所述后果。遇到含糊的简称、指代或动作，改成听者能够辨认的对象和做法。

5. **对照详细方案。** 有详细方案时，从懂 Java、首次接触本项目的读者角度，检查需要展开的做法和理由能否读懂。同一事项在口述和详细方案中的结论、成立条件、适用范围，以及方案确认、实现和验证状态应当一致。 逐段核对详细方案与本题的关系。补充口述中未涉及的内容时，检查它是否有助于回答本题。重述口述结论时，检查是否只保留理解该段所需的说明，并进一步讲清具体做法、理由或适用条件。[展开内容](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:82)

6. **核对题目边界。** 题干应当能用面试官提问前已知的信息提出，并覆盖已确认的答题范围。同一机制涉及多道题时，从《问题导航》逐题打开答题文档，按各题范围核对。功能总述中某个细节仅回答独立追问时，检查其归属。题干措辞有误时给出准确问法；需要增删考点或调整范围时，说明依据、拟调整的问题和范围，待用户确认后再更新导航和受影响的答题文档。

7. **复算口述字符数。** 按[字符数](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:76)复算当前口述内容，核对「口述内容字符数：N」的数值、位置和前后空行。复核中改动了口述小标题或正文时，按修改后的内容重新统计并更新该说明。

8. **检查口述分段** 口述使用小标题分段时，逐段核对小标题能否概括该段要点。[分段规则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:58)

### 1.1.4 核实技术结论、参数和来源

1. **逐项对照依据。** 查阅正文实际引用的资料或验证结果，核对执行主体、动作、对象、组件关系及结论的成立条件。有疑点时重新核实。引用无法查阅或不能判断是否支持结论时，在对应语句旁标明「来源待确认」，说明影响哪项结论。 详细方案引用资料支持某项结论时，检查来源是否标在该结论旁。引用处标有「来源待确认」时，核对篇末「待确认或待验证事项」是否写明需要核验的具体内容。[引用位置](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:86) 无法取得项目代码、运行环境或实际配置时，省略只能依赖这些材料完成的检查，并在对应正文和「待确认或待验证事项」中说明缺少的材料、受影响的结论及后续核验方式。不得把未执行的代码检查、运行验证或生产配置核对记录为已完成。

2. **分清事实和状态。** 对照材料区分示例、建议、已确认方案、实际实现和已验证效果。逐段核对口述中的参考链接是否放在其所支持内容的段末。不同内容分别来自不同资料时，检查是否已按来源分段、各段链接是否对应。状态标识仍应紧邻对应语句。待确认、待验证和有异议的事项，要与篇末对应记录一致。待确认或待验证事项影响正文结论时，检查对应段落是否写清受影响的判断，以及作出该判断还需要确认或验证什么。[标注来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:22) · [项目事实与验证情况](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:193) 正文涉及异议时，检查对应做法或判断旁是否标明「有异议」并写清分歧。分歧影响本题结论时，检查正文是否就地说明具体影响。异议解决后，核对正文和「异议与分析」是否已同步更新。[有异议](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:32) 检查每条记录是否只包含一个需要确认或验证的事项。多个事项合在一条时，逐项拆开。需要补充信息、确认事实或由用户决定的，标为「待确认」；需要通过检查或测试判断结果的，标为「待验证」。[标注来源和状态](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:22) · [待确认或待验证事项](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:96) 逐条对照本轮取得的确认答复或验证结果，检查篇末事项是否仍待处理。事项已解决时，核对正文是否写明结论及必要依据，并更新各处状态。各处表述一致后，从篇末移除已解决的条目。只解决了一部分时，保留仍待确认或验证的具体事项。[事项更新](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:98)

3. **核验参数与算例。** 按[数值参数说明](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:179)核对参数用途、适用条件、单位和取值依据。题目问怎样设置时，逐个场景检查初值怎么定、何时调整。实际值未知时标注「实际取值待确认」，已知取值但缺少理由时标注「取值依据待确认」。示例值和建议压测值也要说明用途并标明性质。

4. **用材料中的数复算。** 用公式估算时，检查正文是否先单独一行写出完整公式，再代入数值。举例计算时，核对正文是否说明每个数代表什么、是否给出计算结果，再按文中的数值和单位复算。题目要求判断取值是否合理时，用项目数据算出可确定的工作量或任务数，结合运行条件解释结果。材料不足时，指出缺少哪项数据、影响哪个判断。[计算示例](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:72)

### 1.1.5 核对文档结构、编号和关联引用

1. **核对章节和标题。** 按文档用途检查章节取舍、顺序和标题编号。检查全文是否只有一个一级标题，标题文字是否与去掉 `.md` 后的完整文件名一致。核对各章是否从二级标题开始，子标题是否归在对应主题下、同级编号是否连续，并检查各级标题能否概括对应内容、标题与正文之间是否留有空行。[标题和编号](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:20) 核对篇首「说明」中的技术栈版本和正文中对应内容的来源链接。答题文档的「问题」章节应保留导航条目的完整内容和顺序。[章节顺序](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:18) · [说明](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:36) · [问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:40)

2. **核对链接的落点。** 如果本题承接另一道题，对照《问题导航》中的承接关系，检查本篇「说明」是否链接到直接上一级问题的答题文档。功能总述的段末追问链接应指向该段考点，文末「相关追问」应指向对应答题文档。按[关联口述](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:84)检查口述中应提供的详细方案链接，按[本地行号链接](/C:/Users/Administrator/.codex/skills/java-interview-writing-rules/SKILL.md:215)核对文字、路径和目标起始行，并在 Codex 阅读器中逐一点击。未实际点击时，在复核结果中注明跳转效果待验证。

3. **检查改动影响。** 对照修改前后的内容，逐项核实本次要求和授权范围。检查本篇其他章节及关联文档，包括其他目录中受影响的文档和链接。授权范围内的内容同步修正，超出范围时说明具体影响并请用户确认。

4. **提交前核对文件清单。** 新建或改名的材料文件使用三位数字和下划线开头。按[专题划分与公共说明](/C:/Users/Administrator/.codex/skills/java-interview-topic-organization/SKILL.md:7)确定核对范围，检查各业务专题是否分别从 `001` 连续编号、有无重号，按[按阅读顺序分配文档编号](/C:/Users/Administrator/.codex/skills/java-interview-doc-organization/SKILL.md:83)处理编号冲突。对照最终清单，按[确定前置文档的名称和排列顺序](/C:/Users/Administrator/.codex/skills/java-interview-doc-organization/SKILL.md:123)核实前置文档的名称、顺序和保留要求。

   1. **按文件编号排序。** 查看本轮各篇答题文档的实际文件名，按文件名开头的三位数字从小到大排序。

   2. **逐组核对顺序。** 检查每篇主文档是否排在其直接分文档之前。总述文档与展开各阶段的分文档也按此核对。用户已指定其他顺序时，按指定顺序核对。

   3. **修正后复查。** 发现顺序有误时，调整文件名中的编号，同步更新一级标题、《问题导航》和相关引用，再按实际文件名复查顺序。

## 1.2 执行 AI 自检

1. 对本轮复核后的文档执行[AI自检](/C:/Users/Administrator/.codex/skills/java-interview-answer-self-check/SKILL.md:7)。发现有依据且在授权范围内的问题，逐项修正。

2. 复核或 AI 自检中遇到仍需补充资料、由用户决定或通过验证才能确定的事项，在本篇的「待确认或待验证事项」中写明具体事项及其影响。对有异议的要求或结论，在「异议与分析」中写明具体分歧和判断依据。 逐条核对「异议与分析」中的判断及其依据。文中判定某项要求或结论有误时，检查是否指出具体错误，并给出足以证明该错误的依据。属于个人判断时，检查是否明确标为「个人观点」。[异议与分析](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:100)

## 1.3 判断是否需要重新复核

本轮复核或 AI 自检只要有一处修正，就从[复核全文并修正问题](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:9)开始下一轮，重新复核并执行 AI 自检。只有同一轮的复核和 AI 自检都没有发现问题，才结束检查并[记录复核结果](/C:/Users/Administrator/.codex/skills/java-interview-doc-review/SKILL.md:81)。

## 1.4 记录复核结果

每条「复核结果」开头原样复制本篇本轮[整理结果](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:108)开头的整理时间。

按[整理结果](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:108)核对本篇是否只保留最新一条整理记录，时间格式是否正确，并对照本轮实际操作检查记录内容。修改了正文时，检查是否写明改了什么。核对后保留原文时，检查是否写明核对了哪些要求、原文为什么满足要求。未执行正文整理时，检查是否写明原因。仍有影响答题的待核实事项时，检查是否写明具体事项及其影响。

在篇末「复核结果」中简要写明发现的问题、修正后的核对结果，以及仍待核实的事项。正文无需修改时，写明检查范围和结论。每篇保留最新一条复核结果。

## 1.5 检查复核规则对编写细则的覆盖情况

1. **检查时机** 修改面试文档编写细则、细则引用的 Skill 或其他内容，或修改本复核规则后，在提交前检查整份编写细则。引用内容发生变更时，一并核对其中适用于文档编写的要求。用户要求检查覆盖情况时，也执行本节。日常复核答题文档时，如果发现复核规则对某项编写要求存在遗漏、覆盖不全或规定冲突，按本节第 3、4 条反馈并处理该问题。

2. **覆盖判定** 逐条核对每项编写要求由哪个复核步骤检查。复核步骤直接引用对应条款，且检查内容和适用条件均与该要求一致时，判为已覆盖。[面试文档编写细则](/C:/Users/Administrator/.codex/skills/java-interview-doc-edit/SKILL.md:6)

3. **反馈结果** 全部覆盖时，用一句话说明检查通过。发现遗漏、部分覆盖或规则冲突时，先报告问题总数，再逐项说明对应条款、具体差异和完整修改建议。

4. **逐项处理** 每次确认一项。用户同意后，修改并复查该项，再继续下一项。用户要求跳过时，直接继续下一项。[变更检查与逐项确认](/C:/Users/Administrator/.codex/skills/skill-writing-rules/SKILL.md:45)
