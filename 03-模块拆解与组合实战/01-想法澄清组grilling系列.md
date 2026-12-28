# 第 1 章 想法澄清组：grilling 系列

本章拆解「想法澄清」这一组技能，它解决的是：一个还很粗的想法，怎么通过一问一答被想清楚。这一组有三个技能（一个技能就是仓库里一个带 `SKILL.md` 指令文件的目录）：

- `grilling`（连环追问，位于 `skills/productivity/grilling/`）：提问这件事的唯一原语（原语指别的技能复用的底层部件），它是主要供其它技能复用的纯提问机制，用户也可以直接输入 `/grilling` 单独跑一场提问。
- `grill-me`（位于 `skills/productivity/grill-me/`）：一个给人手动调用的入口，跑一场不落文件的盘问。
- `grill-with-docs`（位于 `skills/engineering/grill-with-docs/`）：一个给人手动调用的入口，跑同一套盘问，但会把定下来的东西写成文件，是整条主流程的起点。

## 1 这一组在整体流程里的位置

中文版技能仓把工程技能串成一条主链，顺序是：`grill-with-docs`，然后 `to-spec`，然后 `to-tickets`，然后 `implement`，然后 `code-review`，然后 `retro`（见 `docs/engineering/grill-with-docs.md` 和 `docs/engineering/retro.md` 的「它在体系中的位置」一节）。想法澄清组站在最前面。在它之前没有别的步骤，在它之后的 `to-spec` 只负责综合已经讨论过的内容，不再重新盘问你，这一点写在 `docs/engineering/grill-with-docs.md` 的「它在体系中的位置」一节。

当你的想法根本没有代码库可以对照，或者你不在任何工作目录里干活时，用 `grill-me` 代替 `grill-with-docs`，它跑的是同一套提问。两条路后面都会通向主链，差别只在要不要落文件。这一点在 [第 2 章](02-任务流水线组从想法到工单.md) 继续讲。

如果你还没读过 SKILL.md 的文件结构和触发机制，先补 [核心原理层第 1 章](../02-核心原理与机制/01-技能文件结构与发现机制.md) 和 [第 2 章](../02-核心原理与机制/02-触发与调用机制.md)，本章假设你已经知道「用户手动调用」和「模型调用」的区别。

## 2 grilling：唯一的提问原语

### 2.1 什么时机用

`grilling` 是这一组里唯一能被模型自动触发的技能（它的 `SKILL.md` frontmatter（文件头部用两条三横线包围的 YAML 配置区）里没有 `disable-model-invocation: true`，见 `skills/productivity/grilling/SKILL.md`）。它的 `description` 写明了触发条件：你想给自己的思路做压力测试，或者你用了任何带 `grill` 字样的说法。

但按 `docs/productivity/grilling.md` 「什么时候用它」一节的说明，实际场景里你很少直接输入它，通常是你已经输入的某个技能替你调用它。你直接输入 `/grilling` 时，得到的就是一套纯粹的提问，没有别的附加动作。

### 2.2 调用命令

在 Claude Code 里输入 `/grilling`。在 Codex 里输入 `$grilling`。

### 2.3 执行流程：读哪个文件、做什么、产出什么

宿主工具（harness，指运行智能体的程序，例如 Claude Code）把 `skills/productivity/grilling/SKILL.md` 的正文加载进智能体（agent，指能读写文件、执行命令的 AI 程序）的上下文，智能体照正文逐条执行。正文里没有读其它文件，全部机制都在这一份 `SKILL.md` 里。执行流程如下：

1. 把整场对话组织成一棵设计树（design tree，指每个决定会分叉出挂在它下面的后续决定的结构）。这条写在 `skills/productivity/grilling/SKILL.md` 正文开头。
2. 按轮次推进。先算出前沿（frontier，指所有前置条件已经定下来、现在就能问、不用靠猜的问题集合）。一轮要把整个前沿问完：给每个问题编号，并给每个问题附一个你推荐的答案。然后等用户回答完，再进下一轮。
3. 每轮问题用固定格式打印，每个问题带一个问号图标加编号（形如「Q1」「Q2」），问题正文下面紧跟一行推荐答案。这套格式的作用是让你可以按编号一次性回答整轮，比如「1 同意，2 选第二个，3 不行，原因如下」。
4. 每个问题的措辞要让用户回答「是」就等于接受你的推荐答案。
5. 用户每答完一轮，树会重排：定下来的决定把前沿往外推，解锁依赖它们的问题；重新算前沿，问下一轮。如果某问题的答案依赖本轮还没回答的另一问，它属于后面轮次，不属于本轮。
6. 查事实是智能体的工作，不是用户的。当某个前沿问题需要从环境（文件系统、工具等）查一个事实时，派一个带全新上下文窗口的子智能体（subagent，指独立启动、干完一件事就交回报告的下级智能体）去查；能自己查到的都不要问用户。决定归用户：把每个决定交给用户定，然后等待。
7. 停止条件：前沿清空，也就是设计树每个分支都走过、每个事实都查过、没有任何东西还在被默默假设。而且，在用户确认双方达成一致理解之前，不要照着结论动手做事。这条停止条件写在 `skills/productivity/grilling/SKILL.md` 正文末尾。

关于每轮问题数与总问题数：一轮问完当前整个前沿，前沿里有几问就问几问，没有固定的每轮问题数。`docs/productivity/grilling.md` 的「它做什么」一节给了一个参考量级：十三个问题通常分三轮左右问完，而不是十三轮。停止条件不是「问够多少个」，而是「前沿清空加用户确认理解一致」。

### 2.4 附属文件机制

`grilling` 技能目录里只有 `SKILL.md` 和 `agents/openai.yaml`（给 Codex 用的界面元数据文件），没有其它附属文件。它的 `openai.yaml` 只有 interface 段、没有 policy 段，与「模型可调用」的定位一致。

### 2.5 已知缺陷与规避

`docs/productivity/grilling.md` 在「轮次、前沿，以及谁说了算」和「常见问题」两节记录了这套提问的几个已知毛病，教程照实写：

- 确认关卡会被弱模型跳过：技能完成的标志本该是「用户说理解一致」，但更弱、更快的模型会把「问到理解一致为止」压缩成几个问题加一份大纲就收工。规避：在你自己的 `AGENTS.md` 或 `CLAUDE.md` 里写一行，告诉智能体未经许可不许开始实现。
- 自问自答：当别的技能调用 `grilling` 去处理一张工单时，智能体会把那项任务本身当成了「可以继续往下推进」的许可，于是一路自己问自己答。这也是这套提问不提供异步模式的原因。规避：盯住它是不是在等你回答，没有就让它停下来。
- 加载缺陷：一个技能在正文里提到另一个技能的名字，并不能可靠地让那个名字对应的技能真的被加载。症状是：一场会话一口气问出所有问题、而且没有推荐答案，这说明模型在即兴编一套提问。规避：直接问智能体「你有没有加载 `grilling` 和 `domain-modeling`」，通常能把会话救回来。
- 前沿靠判断不靠计算：前沿是智能体凭判断挑出来的，不是从一张图上算出来的，它可能把两个本该分先后的问题塞进同一轮。唯一补救办法是你告诉它，它下一轮会重新打开受影响的分支。
- 推荐答案偶尔自相矛盾：推荐答案有时会反过来反对问题本身的措辞，这时「同意推荐答案」实际等于对问题答「不」。规避：遇到这种直接针对推荐答案作答并说明。
- 超长会话会滑进笨区（dumb zone，指上下文窗口填到一定程度后模型表现开始变差的区间，见 `docs/productivity/grill-me.md` 的「常见问题」一节）。规避：把范围拆小，一块一块盘问。

## 3 grill-me：不带文件的入口

### 3.1 什么时机用

当冒出一个值得认真对待的想法（一个功能、一个产品方向、一个业务决定、一篇稿子），就尽早用它，远早于你想清楚它涉及什么。想法模糊不是再等等的理由，见 `docs/productivity/grill-me.md` 的「什么时候用它」一节。它适合「不在代码仓库、不写文件、主题不限」的场合。要在一个全新对话里启动它，不要在智能体已经写好计划的对话上叠加使用。

`grill-me` 是无状态的（stateless，指不保存任何状态、不写文件）：它本地什么都不存，也不建 `GLOSSARY.md`，记载在 `docs/engineering/grill-with-docs.md` 的「它的功能」一节和 `skills/engineering/ask-matt/SKILL.md` 的「主流程：从想法到上线」一节。唯一成果是你脑子里一个更清楚的想法。

### 3.2 调用命令

输入 `/grill-me`。因为它的 frontmatter 带 `disable-model-invocation: true`，只有你亲手输入才触发，模型不会自己调它，这一点写在 `docs/productivity/grill-me.md` 的「什么时候用它」一节。

调用前建议把计划模式（plan mode，指会催智能体赶紧产出计划的会话模式）关掉，因为计划模式会逼智能体急着交计划，而你要的是它继续提问，这条建议写在 `docs/productivity/grill-me.md` 的「什么时候用它」一节。

### 3.3 执行流程

`skills/productivity/grill-me/SKILL.md` 的正文只有一句话：「调用 Skill 工具，传入 "grilling"。」（见 `skills/productivity/grill-me/SKILL.md`）Skill 工具是宿主环境暴露给模型、用来调用另一个技能的工具。所以 `grill-me` 自己不实现任何提问逻辑，它就是把活交给 `grilling`。真正的读文件、算前沿、逐轮提问、查事实、结束判断，全部是上一节 `grilling` 的执行流程。产出仍然只是对话，没有文件。

### 3.4 附属文件机制

`grill-me` 目录里只有 `SKILL.md` 和 `agents/openai.yaml`，无其它附属文件。它的 `openai.yaml` 带 `policy.allow_implicit_invocation: false`，与 frontmatter 的 `disable-model-invocation: true` 配对。

### 3.5 已知缺陷与规避

最大的坑是只装入口不装原语。`docs/productivity/grilling.md` 的「常见问题」一节写得很直白：`grill-me` 是只有单行内容的技能，全部正文就是跑一场 `grilling` 会话，所以只装 `grill-me` 不装 `grilling` 会什么都没发生。规避：把 `grilling` 和 `grill-me` 一起安装。

还有一个使用姿势上的坑，记在 `docs/productivity/grill-me.md` 的「这是对话，不是审讯」一节：失败姿势是被动，你连答四十个「同意」，最后拿到一份智能体写、你只点头的计划。主动的意思是掌舵：细节不够就顶回去，范围跑偏就直说，真不知道就答「我不知道」。

会话结束的去向：写规格之前不要开新会话，把同一个对话直接交给 `to-spec`，这条写在 `docs/productivity/grill-me.md` 的「常见问题」一节。如果盘问里有靠说话答不出、必须先看到一个能反应的东西的问题（比如交互手感），应该停止盘问，用 `prototype` 做一个用完即弃的版本再回来（见 [第 4 章](04-架构与设计组.md)）。

## 4 grill-with-docs：带文件的入口

### 4.1 什么时机用

当你在一个工作目录里干活、有代码库可以对照时，用 `grill-with-docs` 替代 `grill-me`。它跑同一套提问，但会把学到的内容记成文件，是有状态的（stateful，指会在磁盘上留下文件）。单会话能定下来的改动用它；一个完全没有领域文档的仓库，也可以用它、把对象直接对准仓库本身，见 `docs/engineering/grill-with-docs.md` 的「什么时候用它」一节。它是主链的起点。

分界线很具体：只要有一个仓库值得留文件，它就严格优于 `grill-me`，这条写在 `skills/engineering/ask-matt/SKILL.md` 的「主流程：从想法到上线」一节第一步里。工作量单会话装不下的大工程，不用它，改用 `wayfinder`（见 [第 2 章](02-任务流水线组从想法到工单.md)）。

### 4.2 调用命令

输入 `/grill-with-docs`。`skills/engineering/grill-with-docs/SKILL.md` 的 frontmatter 同样带 `disable-model-invocation: true`，是用户手动调用。

### 4.3 执行流程与和 domain-modeling 的配合

`skills/engineering/grill-with-docs/SKILL.md` 的正文同样只有一句话：「调用 Skill 工具两次，分别传入 "grilling" 和 "domain-modeling"。」这就是那份 `SKILL.md` 正文的全部内容。

这里要注意 `.agents/invocation.md` 的「技能之间的依赖」一节的规定：Skill 工具一次调用只接受一个技能，需要两个技能就是两次调用。所以它分两次把 `grilling` 和 `domain-modeling` 拉起来。组合关系是：`grilling` 提供盘问，`domain-modeling` 提供写入，见 `docs/engineering/grill-with-docs.md` 的「前置条件」一节。

盘问部分照第 2 节的 `grilling` 流程跑。写入部分由 `domain-modeling` 负责，产物分三档，见 `docs/engineering/grill-with-docs.md` 的「书面痕迹」一节：

1. 一个项目对自己东西的叫法（术语）随写随记进 `GLOSSARY.md`。
2. 一个过了三道门槛的决定（难以回头、没有背景会让人意外、是真实取舍）写成 `docs/adr/` 下的一份 ADR（Architecture Decision Record，架构决策记录，指记下做过哪个决定以及为什么的短文档）。
3. 其余一切只留在对话里，别处没有。

一次会话产出了更锋利的词汇表、却零份 ADR，这是按设计在正常工作，见 `docs/engineering/grill-with-docs.md` 的「书面痕迹」一节。大部分共识只存在于达成它们的上下文窗口里，所以收尾后把同一场对话直接交给 `to-spec`，不要清空它。

### 4.4 附属文件机制

`grill-with-docs` 目录里只有 `SKILL.md` 和 `agents/openai.yaml`，它自己不写格式文件；写文件的具体格式在 `domain-modeling` 技能目录里的附属文件中定义（`ADR-FORMAT.md` 和 `GLOSSARY-FORMAT.md`，见 [第 5 章](05-知识沉淀组.md)）。

### 4.5 已知缺陷与规避

- 只装 `grill-with-docs` 不够。它需要 `grilling` 和 `domain-modeling` 两个技能都在场，因为它自己只有一行委派。`docs/engineering/grill-with-docs.md` 的「前置条件」一节写：只装 `grill-with-docs` 得到的是一个干不了活的技能。规避：三个技能一起装。
- 依赖没加载的失败是被报告最多的问题，记载在 `docs/engineering/grill-with-docs.md` 的「常见问题」一节：两个依赖都没加载时，智能体一次性倒出全部问题、毫无结构、从不提 `GLOSSARY.md`；只加载了 `grilling`、没加载 `domain-modeling` 时，你会得到一场不错的盘问和零书面痕迹。发生频率取决于模型和 effort（推理投入程度）档位。规避：怀疑发生了，就直接问智能体加载了哪些技能。
- 在别的编排层里跑会丢文件，`docs/engineering/grill-with-docs.md` 的「常见问题」一节提到：当 `grill-with-docs` 被一个规格驱动开发的包装器、多智能体框架或把它当流水线一步的规则调用时，写文件的那半悄悄没发生、而盘问照常进行，这一点已立案未修复。处在那种环境，要先检查工作目录、再信会话产出。

## 5 三个范围外的设计决定

这三个决定都记录在仓库 `.out-of-scope/` 目录下的文件里，它们解释了为什么 `grilling` 长成现在这样、而不是别的样子。教程要如实告诉读者这些能力是被有意排除的，不是没做完。

- 不给问题附加元数据（`.out-of-scope/grilling-question-metadata.md`）：`grilling` 的问题只带标题、正文、推荐答案三样，不给问题加影响程度、可逆性、优先级，也不给推荐答案加信心分数或图标。理由是每轮问题是一小列给人读和答的决定，附加元数据会让每轮变长、多一件要权衡的事，而智能体自己对影响的猜测并不比它的推荐答案更可靠。想按重要性排序，就直接开口问「这些里面哪些难以撤销」。
- 不设问题数量硬上限（`.out-of-scope/question-limits.md`）：`/grill-me` 和其它技能内嵌的追问环节都不强制问题数上限，加可配置上限或硬性封顶的请求被排除。理由是追问有意不设终点，有的计划三个问题就够、有的需要五十个，固定上限要么在难题上切断有用探索、要么在简单题上显得武断。已有的正确出口是你随时能叫它收尾，控制方式是自然语言，不是计数器。
- 不用宿主环境的原生提问控件（`.out-of-scope/native-question-tool.md`）：追问环节用纯聊天文本提问，不改成 Claude Code 的 `AskUserQuestion` 那种结构化选择控件。理由有两层：第一，这些技能不绑定某个宿主环境，各家提问控件不一样或根本没有；第二，结构化控件会把问题变成带预设答案的选择题，与「要开放式问题、由用户用自己的话回答」的目的相反。个人偏好可以写进你自己的 `CLAUDE.md`。

## 6 组内与组间配合

组内：`grilling` 是被复用的原语，`grill-me` 和 `grill-with-docs` 是它的两个用户手动调用入口。两个入口跑的是同一套提问，唯一区别是可携带性与状态：`grill-me` 不留任何文件、适合不在工作目录的场合；`grill-with-docs` 边问边写 `GLOSSARY.md` 和 ADR、适合有代码库的场合。

跨组配合：

- 向后：`grill-me` 或 `grill-with-docs` 会话结束后，同一场对话直接交给 `to-spec`，进入 [第 2 章](02-任务流水线组从想法到工单.md) 的任务流水线。
- 与 domain-modeling（知识沉淀组）：`grill-with-docs` 是 `domain-modeling` 最主要的驱动方，`domain-modeling` 只在术语或决定敲定的那一刻才创建文件，这套机制在第 5 章展开。
- 与 prototype（架构与设计组）：盘问答不出的问题转去做原型，见 [第 4 章](04-架构与设计组.md)。
- 与 to-questionnaire（效率工具）：当盘问卡在一些「答案在别人脑子里、轮不到你回答」的问题上时，在同一个对话里运行 `/to-questionnaire`，把那些问题转成一份问卷发给别人。
- 与 wait-what（效率工具）：如果对话里智能体开始用自造术语让你跟不上，`/wait-what` 会用你项目的 `GLOSSARY.md` 词汇把内容重讲一遍；而 `grill-with-docs` 提前建立共享语言，正是为了让这种重讲不必发生。

这一组的已知缺陷多数没有 issue 编号，原始记载分布在 `docs/productivity/grilling.md` 的「轮次、前沿，以及谁说了算」与「常见问题」两节、`docs/productivity/grill-me.md` 的「常见问题」一节，以及 `docs/engineering/grill-with-docs.md` 的「前置条件」与「常见问题」两节；跨层缺陷汇总表见 [进阶定制层第 4 章](../04-进阶定制与工程化/04-已知缺陷与规避汇总.md)。
