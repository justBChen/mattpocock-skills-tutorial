# 第 4 章 安装到 Codex、Copilot 与 Gemini CLI

上一章装了 Claude Code。如果你的主力工具是 Codex、Copilot 或 Gemini CLI，入口各不相同，但套路一样：先把仓库登记给工具，再把技能装进来。中文版仓 `README.md` 的「安装（30 秒完成）」一节一共给出五条路线，本章讲其余四条：Codex、GitHub Copilot（CLI 和 VS Code）、Gemini CLI，以及面向其他一切工具的 skills.sh 通用路线。所有命令原样摘自 `README.md`，每条命令配齐四件事：前提条件、执行位置、执行后发生什么、如何验证成功。

## 先讲清一个必须知道的口径问题

装之前要知道：仓库里有两份安装说明，内容不完全一致，属于中文迁移留下的已知差异。

1. `README.md` 的五条路线全部使用中文版仓库标识 `justBChen/mattpocock-skills-zh`。这是对外安装文档，README.md 开头自述"下文所有安装命令里的仓库标识都已改为中文版仓库地址"。
2. `.agents/install-block.md` 是仓库内部规定的安装措辞唯一来源（文件开头就这么要求，`AGENTS.md` 同样规定安装命令从它原样复制），但它的六个标准块里保留的还是上游英文仓库标识 `mattpocock/skills`，而且它的 Claude Code 块写的是从官方市场直装的 `claude plugin install mattpocock-skills@claude-plugins-official`，与 README 的两步中文版路线不同。官方市场条目指向的是上游英文仓库，装到的是英文内容。

**本教程一律以中文版 `README.md` 的命令为准。** 引用 install-block 原文时会注明其中的上游标识，不要直接照抄执行。

## Codex CLI

Codex 用户装两条命令：

```bash
codex plugin marketplace add justBChen/mattpocock-skills-zh
codex plugin add mattpocock-skills@mattpocock
```

- **前提条件**：已安装 Codex CLI 且终端能执行 `codex`；网络能访问 GitHub。与 Claude Code 一致，`@` 后的市场名 `mattpocock` 取自中文版仓 `.claude-plugin/marketplace.json` 顶层 `name` 字段。
- **执行位置**：系统终端，不在 Codex 会话里。
- **执行后发生什么**：第一条命令把中文版仓库登记为 Codex 的插件市场；第二条命令安装该市场里的 `mattpocock-skills` 插件。Codex 读取哪份清单有据可查：ADR 0002 的 2026-10-07 更新一节记录（依据 Codex 源码 `codex-rs/core-plugins/src/manifest.rs`），它接受 `.claude-plugin/plugin.json` 的 `skills` 数组，并且在仓库没有 `.codex-plugin/` 目录时回退读取 `.claude-plugin/`。实际装到哪些技能有据可查：ADR 0002 同一节记录了 Codex 0.161.0 上的实测结果，原文措辞是："从 `@mattpocock` 市场安装会加载正式发布的模型调用技能，`misc/` 和 `in-progress/` 里的一个都不装"。技能数为 27 另见同一节对 Copilot CLI 的实测记录：Copilot CLI 读取同样的清单文件，报告 "Installed 27 skills"。
- **如何验证成功**：安装命令回显无报错；启动 Codex 新会话，确认斜杠命令列表里出现 `grill-me`、`setup-matt-pocock-skills` 等技能名。自动更新的时机是工具启动时（`README.md` 写明"启动时自动更新"）。

## GitHub Copilot CLI

用 CLI 形态的 Copilot，装插件是两条命令：

```bash
copilot plugin marketplace add justBChen/mattpocock-skills-zh
copilot plugin install mattpocock-skills@mattpocock
```

但到这两条为止拿不到自动更新，还得一次性补一段配置。README.md 的 Copilot 一节原文："然后一次性把下面的内容加进 `~/.copilot/settings.json`"，配置内容如下：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "justBChen/mattpocock-skills-zh" }, "autoUpdate": true }
  }
}
```

注意 `repo` 字段的值是 `justBChen/mattpocock-skills-zh`，这正是中文版与上游版本的差异点之一：`.agents/install-block.md` 里的同名示例写的还是上游 `mattpocock/skills`，照抄那份会装回英文内容。

- **前提条件**：已安装 GitHub Copilot CLI 且能执行 `copilot` 命令；网络能访问 GitHub。
- **执行位置**：两条 `copilot` 命令在系统终端执行；JSON 配置用文本编辑器手工合并进 `~/.copilot/settings.json`。若该文件已有内容，只往顶层对象里补 `extraKnownMarketplaces` 键，不要整体覆盖。
- **执行后发生什么**：插件按市场方式装入。`.agents/install-block.md` 明确告诫不要用 `copilot plugin install <owner>/<repo>` 这种从仓库直装的写法，因为 Copilot 已废弃该方式且直装无法自动更新（该文件原文里的命令带上游标识，替换思路同上）。`autoUpdate: true` 生效后，Copilot 路线就能按该文件能力表里 Copilot CLI 一行的说明自动更新。
- **如何验证成功**：ADR 0002 的 2026-10-07 更新一节记录了 Copilot CLI 读取本仓库清单安装后报告 "Installed 27 skills"，你在 CLI 回显里看到的技能数应为 27。
- **诚实提示**：install-block 同时写明 `extraKnownMarketplaces` 条目遵循官方文档格式，但还没有人实际运行过。这段配置照 README.md 抄即可，若 Copilot 报配置解析错误，先核对你合并进现有文件的 JSON 语法。

## VS Code 内的 Copilot

不想碰命令行？VS Code 里的 Copilot 走图形界面。README.md 的 Copilot 一节原文："在 VS Code 里运行 **Chat: Install Plugin From Source**，输入 `https://github.com/justBChen/mattpocock-skills-zh`。它每天自动更新。"

- **前提条件**：VS Code 已装好并启用了 Copilot 聊天功能。
- **执行位置**：VS Code 命令面板（通常按 `Ctrl+Shift+P`，macOS 为 `Cmd+Shift+P`），搜索并运行名为 `Chat: Install Plugin From Source` 的命令。
- **执行后发生什么**：VS Code 从你输入的 GitHub 仓库地址拉取插件清单并安装，与 Copilot CLI 是同一套插件清单机制（这个说法是从 ADR 0002 里 Copilot CLI 读取同一清单的实测记录推断的，仓库文档没有 VS Code 侧的单独实测记录）。
- **如何验证成功**：安装完成后在 Copilot 聊天面板输入 `/`，查看技能命令列表是否出现 `grill-me` 等名字。更新节奏：每天自动更新（`README.md` 和 install-block 的能力表都这么写）。

## Gemini CLI（手动更新）

Gemini CLI 没有托管插件这条路，装法是往技能目录复制文件，而且比别的工具多一步：要跑两条命令。

```bash
gemini skills install https://github.com/justBChen/mattpocock-skills-zh.git --path skills/engineering
gemini skills install https://github.com/justBChen/mattpocock-skills-zh.git --path skills/productivity
```

- **前提条件**：已安装 Gemini CLI 且能执行 `gemini` 命令；网络能访问 GitHub。
- **执行位置**：系统终端。
- **为什么必须跑两条**：`.agents/install-block.md` 解释了机制：Gemini 不读取 `.claude-plugin/` 清单，而且 `--path` 一次只接受一个分类目录，所以两个正式发布目录要各装一次；每条命令带 `.git` 后缀的完整仓库 URL 加目录参数，把该目录下的技能文件复制下来。该节同时记录了实测结论：两次装完得到的正好是完整正式发布技能集（27 个技能，2026-10-07 验证）。
- **执行后发生什么**：技能以复制文件的方式进入 Gemini 的技能目录，不存在托管订阅，因此不会自动更新（install-block 的能力表注明 Gemini 路线"不会"自动更新，且其扩展需要扁平的 `skills/<name>/` 目录布局）。
- **如何验证成功**：新开会话确认斜杠命令可用；要更新时重新运行上面两条命令即可拿回最新内容。

## skills.sh 通用路线（其他任何工具，或需要可编辑文件）

工具不在上面几类里，或者你就想把技能文件放进自己项目随便改，用通用安装器 skills.sh。这条路线不属于某个工具，凡是遵循 Agent-Skills 标准（技能目录格式约定）的宿主环境都能用，包括 Claude Code 与 Codex（ADR 0002 开头第一段就是这么讲的）。本章讲的场景是 README.md 对应小节标题所指："其他任何代理工具，或需要可编辑文件"。README.md 给出的命令原样：

```bash
npx skills@latest add justBChen/mattpocock-skills-zh -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

- **前提条件**：机器上有 Node.js 和 npx；目标工具的文档支持从 skills.sh 安装技能。`<agent>` 换成你要装的工具名；不加 `-a` 参数时安装器会让你交互选择（行内注释原文 "omit -a to choose"）。行内注释列出的六个工具都在 2026-10-07 实测过（`.agents/install-block.md` 记录了这一点）；Auggie、Droid、Qwen、Goose 还没人实测，它们继续走这条路线但没有验证记录。
- **执行位置**：你希望技能生效的项目目录里，系统终端。
- **执行后发生什么**：安装器把可编辑的技能文件复制进你的项目。它会询问装哪些技能，README.md 提醒：记得包含 `setup-matt-pocock-skills`，否则工程类技能缺少每仓库配置无法正常工作。
- **如何验证成功**：项目目录里能找到复制出的技能文件；`npx skills` 类命令能列出已装技能（frontmatter 无效的技能会在发现阶段被跳过，这个坑见第 5 章）。
- **更新与升级**：更新用 `npx skills@latest update`（README.md 的命令说明里就有）；但 `update` 会跳过你上次 `add` 之后仓库新增的技能，要拿到新技能必须重新运行 `add`（`.agents/install-block.md` 写明了这个坑）。
- **锁定时点安装**：需要把技能固定在某个提交时点时，把安装器版本固定并使用完整 commit SHA 的目录 URL（命令原样出自 `README.md`）：

```bash
npx skills@1.10.1 add https://github.com/justBChen/mattpocock-skills-zh/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

README.md 说明 `skills-lock.json` 会记录它来自哪个提交。

最后重申一次仓库规则：优先用 skills.sh，而不是各工具自己的仓库安装器（例如 `amp skill add` 或 `pi install git:…`），因为那些安装器会把 `misc/` 和 `in-progress/` 也一起装进来。

## misc 三个技能：只有这一条路能装

`skills/misc/` 下的 `git-guardrails-claude-code`、`migrate-to-shoehorn`、`scaffold-exercises` 三个技能不在 `.claude-plugin/plugin.json` 的 `skills` 数组里（数组 27 条全是 engineering 与 productivity，这条收录规则写在 `AGENTS.md` 里），也明确被本地开发脚本 `scripts/link-skills.sh` 排除（脚本里 find 命令的排除条件跳过了 `misc/`）。结论：**上面任何一条路线都装不到它们，唯一官方途径是单技能安装格式**（格式出自 `.agents/install-block.md` 的 `skills-sh-one-skill` 块，标识按 README.md 的规定替换为中文版地址）：

```bash
npx skills@latest add justBChen/mattpocock-skills-zh --skill=git-guardrails-claude-code
```

另外两个技能把 `--skill=` 后面的名字换成 `migrate-to-shoehorn` 或 `scaffold-exercises` 即可。要有三点心理准备：这三个技能已冻结，作者不接受任何修改请求，针对它们的 issue 一律关闭（这个决定写在 `.out-of-scope/frozen-misc-skills.md` 里）；已知的两个缺陷不会修，见[第 5 章](./05-安装验证与排错.md)；官方给出的应对方式是复制到你项目里的副本归你所有，不好用就自己改。`git-guardrails-claude-code` 的完整拆解放在[hook 实战章](../04-进阶定制与工程化/03-hook实战git-guardrails.md)。

## 安装路线速查表

| 工具 | 路线 | 更新方式 | 能否装到 27 个正式技能 |
| --- | --- | --- | --- |
| Claude Code | 仓库自带市场清单插件 | 默认自动更新 | 能 |
| Codex | `@mattpocock` 市场插件 | 启动时自动更新 | 能 |
| Copilot CLI | 市场插件加一次性配置 | 需设置 `autoUpdate: true` | 能 |
| VS Code | 图形界面装插件 | 每天自动更新 | 能 |
| Gemini CLI | 复制文件，两条 `--path` | 手动重跑命令 | 能 |
| 其他工具 | skills.sh 复制文件 | 手动 `update` 加 `add` | 能 |
| misc 3 个 | 仅 skills.sh 单技能 | 手动 | 不适用 |

自动更新列同时对照了 `.agents/install-block.md` 里的能力表。下一步进入[第 5 章：安装验证与排错](./05-安装验证与排错.md)，统一核对装没装对。
