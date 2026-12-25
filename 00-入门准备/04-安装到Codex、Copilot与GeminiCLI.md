# 第 4 章 安装到 Codex、Copilot 与 Gemini CLI

上一章覆盖了 Claude Code。中文版仓 `README.md` 的「安装（30 秒完成）」一节一共给出五条路线，本章讲其余四条：Codex、GitHub Copilot（CLI 和 VS Code）、Gemini CLI、以及面向其他一切工具的 skills.sh 通用路线。所有命令原样摘自 `README.md`，每条命令配齐四件事：前提条件、执行位置、执行后发生什么、如何验证成功。

## 〇、一个必须先讲清的口径问题

仓库里有两份安装说明，内容不完全一致，属于中文迁移留下的已知差异：

1. `README.md` 的五条路线全部使用中文版仓库标识 `justBChen/mattpocock-skills-zh`。这是对外安装文档，README.md 第 15 行自述"下文所有安装命令里的仓库标识都已改为中文版仓库地址"。
2. `.agents/install-block.md` 是仓库内部规定的安装措辞唯一来源（该文件第 3 行；`AGENTS.md` 第 11 行同样规定安装命令从它原样复制），但它的六个标准块里保留的还是上游英文仓库标识 `mattpocock/skills`（例如第 41 行、第 56 行、第 65 行、第 81 至 82 行、第 96 行、第 108 行），且它的 Claude Code 块写的是从官方市场直装的 `claude plugin install mattpocock-skills@claude-plugins-official`（第 29 行），与 README 的两步中文版路线不同。官方市场条目指向的是上游英文仓库，装到的是英文内容。

**本教程一律以中文版 `README.md` 的命令为准。** 引用 install-block 原文时会注明其中的上游标识，不要直接照抄执行。

## 一、Codex CLI

```bash
codex plugin marketplace add justBChen/mattpocock-skills-zh
codex plugin add mattpocock-skills@mattpocock
```

（命令原样出自 `README.md` 第 49 至 50 行；第 53 行说明："启动时自动更新。"）

- **前提条件**：已安装 Codex CLI 且终端能执行 `codex`；网络能访问 GitHub。与 Claude Code 一致，`@` 后的市场名 `mattpocock` 取自中文版仓 `.claude-plugin/marketplace.json` 顶层 `name` 字段。
- **执行位置**：系统终端，不在 Codex 会话里。
- **执行后发生什么**：第一条命令把中文版仓库登记为 Codex 的插件市场；第二条命令安装该市场里的 `mattpocock-skills` 插件。Codex 读取哪份清单有据可查：它接受 `.claude-plugin/plugin.json` 的 `skills` 数组，并且在仓库没有 `.codex-plugin/` 目录时回退读取 `.claude-plugin/`（出处：`.agents/adr/0002-ship-as-a-claude-code-plugin.md` 2026-10-07 更新一节，依据 Codex 源码 `codex-rs/core-plugins/src/manifest.rs`）。所以装到的是整套正式发布的技能，`misc/` 与 `in-progress/` 一个都不装。这条是 ADR 0002 在 Codex 0.161.0 上的实测记录，原文措辞是："从 `@mattpocock` 市场安装会加载正式发布的模型调用技能，`misc/` 和 `in-progress/` 里的一个都不装"（出处：同一节）。技能数为 27 另见同一节对 Copilot CLI 的实测记录：Copilot CLI 读取同样的清单文件，报告 "Installed 27 skills"。
- **如何验证成功**：安装命令回显无报错；启动 Codex 新会话，确认斜杠命令列表里出现 `grill-me`、`setup-matt-pocock-skills` 等技能名。自动更新的时机是工具启动时（README.md 第 53 行）。

## 二、GitHub Copilot CLI

```bash
copilot plugin marketplace add justBChen/mattpocock-skills-zh
copilot plugin install mattpocock-skills@mattpocock
```

（命令原样出自 `README.md` 第 61 至 62 行。）

然后还有一次性配置，不加则拿不到自动更新。README.md 第 65 行原文："然后一次性把下面的内容加进 `~/.copilot/settings.json`"，配置内容原样出自第 67 至 73 行：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "justBChen/mattpocock-skills-zh" }, "autoUpdate": true }
  }
}
```

注意 `repo` 字段的值是 `justBChen/mattpocock-skills-zh`，这正是中文版与上游版本的差异点之一：`.agents/install-block.md` 第 65 行的同名示例里这个字段写的是上游 `mattpocock/skills`，照抄那份会装回英文内容。

- **前提条件**：已安装 GitHub Copilot CLI 且能执行 `copilot` 命令；网络能访问 GitHub。
- **执行位置**：两条 `copilot` 命令在系统终端执行；JSON 配置用文本编辑器手工合并进 `~/.copilot/settings.json`。若该文件已有内容，只往顶层对象里补 `extraKnownMarketplaces` 键，不要整体覆盖。
- **执行后发生什么**：插件按市场方式装入；`.agents/install-block.md` 第 51 行明确告诫不要用 `copilot plugin install <owner>/<repo>` 这种从仓库直装的写法，因为 Copilot 已废弃该方式且直装无法自动更新（该行原文中的命令带上游标识，替换思路同上）。`autoUpdate: true` 生效后，Copilot 路线按该文件第 15 行的表格说明自动更新。
- **如何验证成功**：`.agents/adr/0002-ship-as-a-claude-code-plugin.md` 2026-10-07 更新一节记录了 Copilot CLI 读取本仓库清单安装后报告 "Installed 27 skills"（原文写作 "Installed 27 skills"），你在 CLI 回显里看到的技能数应为 27。
- **诚实提示**：install-block 第 51 行同时写明 `extraKnownMarketplaces` 条目遵循官方文档格式，但还没有人实际运行过。这段配置照 README.md 抄即可，若 Copilot 报配置解析错误，先核对你合并进现有文件的 JSON 语法。

## 三、VS Code 内的 Copilot

不用命令行，走图形界面。README.md 第 75 行原文："在 VS Code 里运行 **Chat: Install Plugin From Source**，输入 `https://github.com/justBChen/mattpocock-skills-zh`。它每天自动更新。"

- **前提条件**：VS Code 已装好并启用了 Copilot 聊天功能。
- **执行位置**：VS Code 命令面板（通常按 `Ctrl+Shift+P`，macOS 为 `Cmd+Shift+P`），搜索并运行名为 `Chat: Install Plugin From Source` 的命令。
- **执行后发生什么**：VS Code 从你输入的 GitHub 仓库地址拉取插件清单并安装，与 Copilot CLI 是同一套插件清单机制（此说法系据 ADR 0002 2026-10-07 更新一节对 Copilot CLI 读取同一清单的记录推断，仓库文档没有 VS Code 侧的单独实测记录）。
- **如何验证成功**：安装完成后在 Copilot 聊天面板输入 `/`，查看技能命令列表是否出现 `grill-me` 等名字。更新节奏：每天自动更新（出处：`README.md` 第 75 行；`.agents/install-block.md` 第 16 行）。

## 四、Gemini CLI（手动更新）

```bash
gemini skills install https://github.com/justBChen/mattpocock-skills-zh.git --path skills/engineering
gemini skills install https://github.com/justBChen/mattpocock-skills-zh.git --path skills/productivity
```

（命令原样出自 `README.md` 第 83 至 84 行；第 87 行说明："更新时重新运行这两条命令。"）

- **前提条件**：已安装 Gemini CLI 且能执行 `gemini` 命令；网络能访问 GitHub。
- **执行位置**：系统终端。
- **为什么必须跑两条**：`.agents/install-block.md` 第 76 行解释了机制：Gemini 不读取 `.claude-plugin/` 清单，而且 `--path` 一次只接受一个分类目录，所以两个正式发布目录要各装一次；每条命令带 `.git` 后缀的完整仓库 URL 加目录参数，把该目录下的技能文件复制下来。该节同时记录了实测结论：两次装完得到的正好是完整正式发布技能集（27 个技能，2026-10-07 验证）。
- **执行后发生什么**：技能以复制文件的方式进入 Gemini 的技能目录，不存在托管订阅，因此不会自动更新（`install-block.md` 第 17 行表格注明 Gemini 路线"不会"自动更新，且其扩展需要扁平的 `skills/<name>/` 目录布局）。
- **如何验证成功**：新开会话确认斜杠命令可用；要更新时重新运行上面两条命令即可拿回最新内容。

## 五、skills.sh 通用路线（其他任何工具，或需要可编辑文件）

这条路线不属于某个工具，而是通用安装器，凡是遵循 Agent-Skills 标准（技能目录格式约定）的宿主环境都能用，包括 Claude Code 与 Codex（出处：`.agents/adr/0002-ship-as-a-claude-code-plugin.md` 开头第一段）。本章讲的场景是 README.md 第 92 行小节标题所指："其他任何代理工具，或需要可编辑文件"。README.md 第 95 行命令原样：

```bash
npx skills@latest add justBChen/mattpocock-skills-zh -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

- **前提条件**：机器上有 Node.js 和 npx；目标工具的文档支持从 skills.sh 安装技能。`<agent>` 换成你要装的工具名；不加 `-a` 参数时安装器会让你交互选择（行内注释原文 "omit -a to choose"）。行内注释列出的六个工具都在 2026-10-07 实测过（出处：`.agents/install-block.md` 第 91 行）；Auggie、Droid、Qwen、Goose 还没人实测，它们继续走这条路线但没有验证记录（同文件第 22 行）。
- **执行位置**：你希望技能生效的项目目录里，系统终端。
- **执行后发生什么**：安装器把可编辑的技能文件复制进你的项目（出处：`README.md` 第 29 行）。它会询问装哪些技能，README.md 第 98 行提醒：记得包含 `setup-matt-pocock-skills`，否则工程类技能缺少每仓库配置无法正常工作。
- **如何验证成功**：项目目录里能找到复制出的技能文件；`npx skills` 类命令能列出已装技能（frontmatter 无效的技能会在发现阶段被跳过，这个坑见第 5 章）。
- **更新与升级**：更新用 `npx skills@latest update`（README.md 第 98 行）；但 `update` 会跳过你上次 `add` 之后仓库新增的技能，要拿到新技能必须重新运行 `add`（出处：`.agents/install-block.md` 第 91 行）。
- **锁定时点安装**：需要把技能固定在某个提交时点时，把安装器版本固定并使用完整 commit SHA 的目录 URL（命令原样出自 `README.md` 第 103 行）：

```bash
npx skills@1.10.1 add https://github.com/justBChen/mattpocock-skills-zh/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

README.md 第 106 行说明 `skills-lock.json` 会记录它来自哪个提交。

最后重申一次仓库规则：优先用 skills.sh，而不是各工具自己的仓库安装器（例如 `amp skill add` 或 `pi install git:…`），因为那些安装器会把 `misc/` 和 `in-progress/` 也一起装进来（出处：`.agents/install-block.md` 第 91 行）。

## 六、misc 三个技能：只有这一条路能装

`skills/misc/` 下的 `git-guardrails-claude-code`、`migrate-to-shoehorn`、`scaffold-exercises` 三个技能不在 `.claude-plugin/plugin.json` 的 `skills` 数组里（数组 27 条全是 engineering 与 productivity，出处：`.claude-plugin/plugin.json` 第 21 至 49 行；规则出处：`AGENTS.md` 第 9 行），也明确被本地开发脚本 `scripts/link-skills.sh` 排除（该脚本第 31 行的 find 排除条件）。结论：**上面任何一条路线都装不到它们，唯一官方途径是单技能安装格式**（格式出自 `.agents/install-block.md` 第 105 至 115 行，标识按 README.md 第 15 行规则替换为中文版地址）：

```bash
npx skills@latest add justBChen/mattpocock-skills-zh --skill=git-guardrails-claude-code
```

另外两个技能把 `--skill=` 后面的名字换成 `migrate-to-shoehorn` 或 `scaffold-exercises` 即可。要有三点心理准备：这三个技能已冻结，作者不接受任何修改请求，针对它们的 issue 一律关闭（出处：`.out-of-scope/frozen-misc-skills.md` 第 3 行）；已知的两个缺陷不会修（第 16 与 18 行，见[第 5 章](./05-安装验证与排错.md)）；官方给出的应对方式是复制到你项目里的副本归你所有，不好用就自己改（第 9 行）。`git-guardrails-claude-code` 的完整拆解放在[hook 实战章](../04-进阶定制与工程化/03-hook实战git-guardrails.md)。

## 七、安装路线速查表

| 工具 | 路线 | 更新方式 | 能否装到 27 个正式技能 | 出处 |
| --- | --- | --- | --- | --- |
| Claude Code | 仓库自带市场清单插件 | 默认自动更新 | 能 | `README.md` 第 37 至 41 行 |
| Codex | `@mattpocock` 市场插件 | 启动时自动更新 | 能 | `README.md` 第 49 至 53 行 |
| Copilot CLI | 市场插件加一次性配置 | 需设置 `autoUpdate: true` | 能 | `README.md` 第 61 至 73 行 |
| VS Code | 图形界面装插件 | 每天自动更新 | 能 | `README.md` 第 75 行 |
| Gemini CLI | 复制文件，两条 `--path` | 手动重跑命令 | 能 | `README.md` 第 83 至 87 行 |
| 其他工具 | skills.sh 复制文件 | 手动 `update` 加 `add` | 能 | `README.md` 第 95 至 98 行 |
| misc 3 个 | 仅 skills.sh 单技能 | 手动 | 不适用 | 本章第六节 |

自动更新列同时对照了 `.agents/install-block.md` 第 11 至 18 行的能力表。下一步进入[第 5 章：安装验证与排错](./05-安装验证与排错.md)，统一核对装没装对。
