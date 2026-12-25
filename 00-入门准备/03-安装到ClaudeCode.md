# 第 3 章 安装到 Claude Code

本章是全部教程里最重要的实操章节之一。目标：把中文版技能仓完整装进 Claude Code，装完能验证，并且知道每条命令在磁盘上做了什么。命令一律原样摘自中文版仓 `README.md` 的安装一节。

## 一、先做路线选择：插件还是文件复制

中文版仓提供两条互斥的安装路线（出处：`README.md` 第 29 行；`.agents/install-block.md` 第 121 行）：

1. **插件路线**：通过 Claude Code 自带的插件系统安装，技能文件由工具托管，是只读的订阅，能自动更新。这是推荐路线，下面第 2 至 5 节讲它。
2. **skills.sh 文件复制路线**：用 `npx` 把可编辑的技能文件复制进你的项目，归你所有、由你手动更新。适合要改技能内容的场景，本章第 6 节讲单技能用法，其余工具与整套安装的完整讲法在第 4 章。

第 121 行的告诫原文："两种方式同时安装会让每个技能装出两份：所以永远告诉用户'只选一种'。"请先只选一条走完，装重了的症状和排除方法在第 5 章。

## 二、为什么必须先加中文版市场，再装插件

Claude Code 有一个默认自带的官方插件市场，配置名 `claude-plugins-official`（出处：`.agents/adr/0002-ship-as-a-claude-code-plugin.md` 2026-08-05 更新一节）。上游英文版技能集确实收录在官方市场里，但官方市场条目的来源地址写死指向上游英文仓库：该更新第 40 行记录条目 `source` 的 `url` 为 `https://github.com/mattpocock/skills.git`，同节还记录了另一个关键行为：官方市场条目直接读取仓库的 `.claude-plugin/plugin.json`。也就是说，从官方市场装到的是英文原版内容。

你要的是中文版内容，所以 `README.md` 给出的 Claude Code 路线改为从中文版仓库自带的插件市场清单安装。中文版仓根目录下的 `.claude-plugin/marketplace.json` 让仓库自身成为一个单插件市场，其顶层 `name` 字段是 `mattpocock`（出处：`.claude-plugin/marketplace.json` 第 2 行），`plugins` 数组里唯一的条目就是本仓库技能集，`source` 为 `./`，即仓库根目录本身（出处：同文件第 8 至 11 行）。

## 三、命令一：注册中文版市场

```bash
claude plugin marketplace add justBChen/mattpocock-skills-zh
```

（命令原样出自 `README.md` 第 37 行。）

- **前提条件**：Claude Code 已安装且终端里能执行 `claude` 命令；网络能访问 GitHub。
- **执行位置**：操作系统的终端（macOS 终端、Linux 终端或 WSL），不是在 Claude Code 会话对话框里。
- **执行后发生什么**：Claude Code 按 GitHub 仓库标识 `justBChen/mattpocock-skills-zh` 拉取该仓库，读取其 `.claude-plugin/marketplace.json`，把这个名为 `mattpocock` 的市场登记进本机配置。此命令不安装任何技能，只登记来源。
- **如何验证成功**：命令无报错退出。更可靠的验证是继续执行第 4 节的安装命令，安装命令依赖这条命令登记的市场名，一旦市场没加上，第 4 节会直接失败。中文版仓文档没有记录这两条命令的标准输出文案，以实际回显为准。

## 四、命令二：安装插件

```bash
claude plugin install mattpocock-skills@mattpocock
```

（命令原样出自 `README.md` 第 38 行。）

先读懂安装串的含义。`@` 前面是插件名，取自 `.claude-plugin/plugin.json` 顶层的 `name` 字段，值为 `mattpocock-skills`（出处：`.claude-plugin/plugin.json` 第 2 行）。`@` 后面是市场名，取自上一步登记的 `marketplace.json` 顶层 `name` 字段，值为 `mattpocock`。两条命令合起来表达的是：从刚登记的市场装里面那个插件。

- **前提条件**：第三节的市场注册已执行，且与安装串的 `@` 后部分对得上。
- **执行位置**：同第三节，系统终端。
- **执行后发生什么**：Claude Code 解析该市场唯一插件条目指向的仓库根目录，按 `.claude-plugin/plugin.json` 的 `skills` 数组逐目录加载技能。数组共 27 条显式路径：20 条 `./skills/engineering/...` 加 7 条 `./skills/productivity/...`（出处：`.claude-plugin/plugin.json` 第 21 至 49 行）。这意味着装完你就有了全部 27 个正式技能；`misc/` 的 3 个和 `in-progress/` 的 9 个技能不在这个数组里，插件路线装不到它们（规则出处：`AGENTS.md` 第 9 行）。
- **更新行为**：`README.md` 第 41 行对这条路线的说明原文："从本中文版仓库自带的插件市场清单安装，默认自动更新。"更新的触发条件写在 `.agents/install-block.md` 第 9 行：托管路线只在 `plugin.json` 里的 `version` 变化时才重新安装，所以仓库发版合并后你才会拿到新内容。
- **如何验证成功**：新开一个 Claude Code 会话，输入斜杠查看命令列表，应能看到 `grill-me`、`setup-matt-pocock-skills`、`ask-matt` 等技能名。补充两点有据可查的细节：其一，插件管理命令的用法记录在 ADR 0002 里，其中 `claude plugin details mattpocock-skills` 曾用于查看插件版本与技能加载情况（出处：`.agents/adr/0002-ship-as-a-claude-code-plugin.md` 2026-08-05 更新一节），该记录针对官方市场条目，中文版路线的同款回显仓库文档未单独记录；其二，交互式会话里可用 `/plugin` 界面查看已安装插件，但该界面无头会话（`claude -p` 方式）不可用（出处：同一节）。全部技能到位的标准与逐工具验证清单在第 5 章。

## 五、装完立即做：每个仓库运行一次设置命令

安装只是把技能放进了工具，还没有告诉技能"你的仓库用哪个问题跟踪器、文档放哪里"。接下来在你的项目目录里启动 Claude Code，运行：

```text
/setup-matt-pocock-skills
```

每个仓库运行一次。它会问你三个问题：想用哪个问题跟踪器（GitHub、GitLab、本地文件，或你描述的其他任何方式）、分诊工单时打哪些标签、想把创建出来的文档保存到哪里（出处：`README.md` 第 110 至 116 行）。跑完之后才算安装完成，README.md 第 118 行的说法是"完成，可以直接开始用了"。它生成的配置文件长什么样、其他技能怎么读这些配置，见[项目接入机制章](../02-核心原理与机制/05-项目接入机制三层间接引用.md)。

## 六、只想装一个技能：单技能格式

如果你不想一次装 27 个，skills.sh 路线支持按技能安装。安装块格式出自 `.agents/install-block.md` 第 105 至 115 行的 `skills-sh-one-skill` 块，仓库标识按 `README.md` 第 15 行的规则替换为中文版地址：

```bash
npx skills@latest add justBChen/mattpocock-skills-zh --skill=<name>
npx skills@latest update <name>
```

- **前提条件**：机器上有 Node.js（`npx` 随附），当前目录是你想让技能落地的工作目录或仓库根目录。
- **执行后发生什么**：安装器从 GitHub 取仓库，把 `skills/` 下指定名字的技能目录复制进你的项目，文件归你所有、可直接编辑。`skills@latest` 是仓库统一规定的固定写法（出处：`.agents/install-block.md` 第 117 行）。
- **如何验证成功**：到项目里找被复制出的 `SKILL.md` 文件；更新命令回显文档未记录，以实际回显为准。
- 注意 `npx` 路线不依赖 `claude` 命令，也不产生自动更新，更新要你再跑一遍命令。

## 七、开发者本地路线：符号链接整个仓库

这条路线面向要阅读、修改技能源码的开发者，不是给日常用户的安装方式。脚本头部注释写明它是维护者专用的开发脚本，不是受支持的安装器，对它的修改请求不会被接受（出处：`scripts/link-skills.sh` 第 4 至 6 行）。

```bash
git clone https://github.com/justBChen/mattpocock-skills-zh
cd mattpocock-skills-zh
bash scripts/link-skills.sh
```

（仓库地址出自 `README.md` 第 15 行；脚本调用方式出自 `AGENTS.md` 第 23 行。）

机制逐条对应脚本源码（出处均指 `scripts/link-skills.sh`）：

1. 脚本先定位仓库根目录，然后固定两个目标目录：`~/.claude/skills`（给 Claude Code）和 `~/.agents/skills`（给 Codex 及其他兼容 Agent Skills 规范的工具），见第 15 至 16 行与第 10 至 11 行注释。
2. 收集技能用 `find` 递归找 `skills/` 下所有 `SKILL.md`，同时排除 `node_modules/`、`deprecated/` 和 `misc/` 三个目录；`in-progress/` 不排除，因为它是有意公开征求反馈的测试版，本地安装正是反馈发生的地方（第 18 至 24 行注释、第 31 行）。
3. 每个技能在两个目标目录里各建一个符号链接，指向仓库内的技能目录；同名条目若是真实目录会被先删除再链接（第 48 至 59 行）。
4. 链接建好后，更新技能只需要在仓库目录里执行 `git pull`，因为链接指回仓库本体（第 12 至 13 行注释）。新增、移除或重命名技能后要重新运行脚本（`AGENTS.md` 第 23 行）。
5. 脚本有一道自链接保护：如果目标目录本身已经是指向本仓库的符号链接，脚本会报错退出，避免把技能链接写回仓库自己的 `skills/` 树里污染工作副本（第 33 至 46 行）。触发这个报错时，先删掉那个链接再重跑，脚本会把目标目录重建为真实目录。

验证方法：

```bash
ls -l ~/.claude/skills
```

每个条目都应显示为符号链接（行首是 `l`），指向你 clone 下来的仓库里的技能目录。

选路线的建议收个尾：插件路线省心但内容只读且只有 27 个正式技能；链接路线能跟仓库同步演进、还能看到 `in-progress/` 的测试版技能，但属于开发者流程，与插件同装会出现双份技能。

## 八、下一步

- 你如果用 Codex、Copilot 或 Gemini CLI，接着看[第 4 章](./04-安装到Codex、Copilot与GeminiCLI.md)。
- 装完后统一按[第 5 章](./05-安装验证与排错.md)核对与排错。
- 想先体验技能再回头补机制，直接跳[第一次调用技能](../01-快速上手/01-第一次调用技能.md)。
