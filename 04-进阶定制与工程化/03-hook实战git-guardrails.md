# 03 hook 实战：git-guardrails

前面几层讲的都是"智能体读 Markdown 指令"这一类技能。本章讲一个完全不同的形态：`git-guardrails-claude-code`，它在 `skills/misc/` 分类下，交付物是一段 Claude Code 配置加一个 25 行的 bash 脚本，运行时机由宿主环境接管，和模型是否"记得"指令无关。学它的价值在于把 hook（钩子，工具在特定时机自动执行的外部脚本）这条路线走通：写一个、装一次、逐行读懂、知道它漏在哪。

本章路径都相对中文版仓 `workspace/output/mattpocock-skills-zh`，核心源文件两个：`skills/misc/git-guardrails-claude-code/SKILL.md` 和 `skills/misc/git-guardrails-claude-code/scripts/block-dangerous-git.sh`。

先交代这个技能的发布身份，避免你在装完插件后找不到它：`misc/` 分类不随插件发布，`.claude-plugin/plugin.json` 的 `skills` 数组 27 条里没有它，`scripts/link-skills.sh` 也会跳过 `misc/`（出处：`.claude-plugin/plugin.json` 的 `skills` 数组无 `misc/` 条目、`scripts/link-skills.sh` 第 31 行的 `find` 排除项）。单独装它走 skills.sh 的单技能格式（出处：`.agents/install-block.md` 第 103 至 115 行）：

```bash
npx skills@latest add justBChen/mattpocock-skills-zh --skill=git-guardrails-claude-code
```

它的 frontmatter 没有 `disable-model-invocation`，`agents/openai.yaml` 没有 `policy` 块，所以是模型可调用技能：你说"帮我拦截危险的 git 命令"，智能体自己就会加载它开始安装流程（出处：`skills/misc/git-guardrails-claude-code/SKILL.md` 第 1 至 4 行，`skills/misc/git-guardrails-claude-code/agents/openai.yaml`）。

## 1. Claude Code 的 PreToolUse hook 机制

hook 分多种事件时机，这个技能用的是 `PreToolUse`：在智能体调用某个工具之前，Claude Code 自动执行你配置的外部脚本。执行时的约定（出处：`skills/misc/git-guardrails-claude-code/SKILL.md` 第 8、43 至 79、91 至 95 行，脚本源码行为）：

1. 配置文件里用 `matcher` 字段限定这条 hook 对哪个工具生效。本技能填的是 `"Bash"`，所以只在智能体要跑 shell 命令时触发，读写文件之类的调用不会触发它。
2. 触发时，Claude Code 把本次工具调用的信息以一段 JSON 从标准输入喂给脚本。待执行命令文本放在 JSON 的 `.tool_input.command` 字段。这个形状可以直接从 `SKILL.md` 第 92 行的验证命令反推：`echo '{"tool_input":{"command":"git push origin main"}}' | <脚本路径>`，喂进去的就是宿主环境会给的东西。
3. 脚本用退出码表决。退出码 0：放行，命令照常执行。非零（技能约定用 2）：拦截本次工具调用，脚本写到 stderr（标准错误输出流）的内容会回传给模型。`SKILL.md` 第 18 行写明了模型侧的效果：被拦截时，Claude 会看到一条消息，告诉它没有权限执行这些命令；第 95 行写明了验证预期：退出码 2 加 stderr 上一条 BLOCKED 消息。

这套机制的意义在于它是硬约束：不依赖模型"读到并遵守"了哪条指令，而是命令真的要用 Bash 执行前必过一遍外部检查。这正是它和写在 `CLAUDE.md` 里的"请不要 push"在可靠性上的区别。不过要如实说明：仓库文档没有把这条 hook 路线和 Claude Code 内置的 deny 权限规则做过对比说明，这是已关闭的 issue #465 抱怨过的点（出处：`.out-of-scope/frozen-misc-skills.md` 第 15 至 18 行）。

## 2. 配置写在哪里

`SKILL.md` 第 22 至 24 行的第 1 步就是问作用范围，两个选择对应两个文件：

| 范围 | 设置文件 | 脚本位置 |
| --- | --- | --- |
| 只给当前项目 | `.claude/settings.json`（仓库根） | `.claude/hooks/block-dangerous-git.sh` |
| 给所有项目 | `~/.claude/settings.json`（用户主目录） | `~/.claude/hooks/block-dangerous-git.sh` |

项目级配置原文（`SKILL.md` 第 43 至 59 行）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

全局级配置只有 `command` 值不同（`SKILL.md` 第 72 行）：`"~/.claude/hooks/block-dangerous-git.sh"`，直接用家目录路径，不含环境变量。

三个配置键名逐一说清：

- `hooks.PreToolUse`：一个数组，每个条目声明"对哪个工具、执行什么脚本"。
- `matcher`：填工具名，`"Bash"` 表示本条目只对 Bash 工具调用生效。
- `type` 与 `command`：`type` 固定 `"command"`，表示执行一条外部命令；`command` 是命令本身，这里是运行脚本的路径。

### $CLAUDE_PROJECT_DIR 的用法

`"$CLAUDE_PROJECT_DIR"` 是 Claude Code 执行 hook 命令时提供的环境变量，值是当前项目根目录（出处：`skills/misc/git-guardrails-claude-code/SKILL.md` 第 52 行）。为什么要用它：hook 脚本的执行目录不保证等于项目根，写裸的相对路径 `.claude/hooks/block-dangerous-git.sh` 可能找不到文件；用项目根变量拼接后，无论从哪里执行都能定位到脚本。JSON 里写成 `"\"$CLAUDE_PROJECT_DIR\"/..."` 是两件事叠加：外层双引号是 JSON 字符串语法，内层 `\"` 转义出来的双引号是给 shell 用的，保证项目路径含空格时也不被拆成多个参数。项目级才需要它，因为项目路径每个仓库都不同；全局级装在 `~` 下，路径本来就固定。

### 合并规则

`SKILL.md` 第 81 行原文要求：如果设置文件已经存在，把这个 hook 合并进已有的 `hooks.PreToolUse` 数组里，不要覆盖其他设置。也就是说 `PreToolUse` 数组可以同时挂多条 hook 条目，互不冲突；手动编辑时注意别把整个 `hooks` 键替换掉。

## 3. block-dangerous-git.sh 25 行逐行拆解

脚本母本在 `skills/misc/git-guardrails-claude-code/scripts/block-dangerous-git.sh`，全文原样如下：

```bash
#!/bin/bash

INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')

DANGEROUS_PATTERNS=(
  "git push"
  "git reset --hard"
  "git clean -fd"
  "git clean -f"
  "git branch -D"
  "git checkout \."
  "git restore \."
  "push --force"
  "reset --hard"
)

for pattern in "${DANGEROUS_PATTERNS[@]}"; do
  if echo "$COMMAND" | grep -qE "$pattern"; then
    echo "BLOCKED: '$COMMAND' matches dangerous pattern '$pattern'. The user has prevented you from doing this." >&2
    exit 2
  fi
done

exit 0
```

逐段讲解：

1. **第 1 行** `#!/bin/bash`：shebang（文件首行的解释器声明），指定用 bash 执行。
2. **第 3 行** `INPUT=$(cat)`：`cat` 不带参数时把标准输入整段读出来，`$(...)` 捕获成字符串。这一步接住的是 Claude Code 在 PreToolUse 时刻喂进来的那段 JSON。
3. **第 4 行** `COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')`：用 `jq`（命令行 JSON 处理工具）按路径 `.tool_input.command` 取值，`-r` 输出裸字符串而不是带引号的 JSON 字符串。取出来的 `COMMAND` 就是智能体准备执行的那条 shell 命令原文。
4. **第 6 至 16 行** 定义 bash 数组 `DANGEROUS_PATTERNS`，9 条模式按顺序是：`git push`、`git reset --hard`、`git clean -fd`、`git clean -f`、`git branch -D`、`git checkout \.`、`git restore \.`、`push --force`、`reset --hard`。三个细节：`git clean -fd` 排在 `git clean -f` 前面，所以带 `-fd` 的命令先命中 `-fd` 那条；`\.` 是正则转义，只匹配字面的一个点号；最后两条不带 `git` 前缀，命令文本里只要出现 `push --force` 或 `reset --hard` 这两个连续片段就会命中。
5. **第 18 至 23 行** 循环逐条匹配：`grep -qE "$pattern"` 里 `-q` 是安静模式（不打印匹配内容，只用退出码表示命中与否），`-E` 是扩展正则。命中就执行第 20 行：向 stderr（`>&2` 把输出重定向到标准错误）打印那句 `BLOCKED: ... The user has prevented you from doing this.`，然后第 21 行 `exit 2` 立刻结束脚本，命令被拦截。
6. **第 25 行** `exit 0`：9 条模式全部不命中，脚本以 0 结束，命令放行。

母本和生效副本的关系要分清：仓库里的这份只是母本，真正被 Claude Code 执行的是你安装时复制出去的副本，自定义也是改副本（出处：`SKILL.md` 第 85 行）。另外 `SKILL.md` 第 10 至 18 行给人看的拦截清单和脚本数组不逐条同构：说明里写"`git push`（所有变体，包括 `--force`）"一条，脚本里对应 `git push` 和 `push --force` 两条独立模式；说明里"`git clean -f` / `git clean -fd`"两条的顺序也和数组里的相反。

## 4. 安装步骤实操

`SKILL.md` 第 20 至 95 行把安装组织成 5 步。手动走一遍如下（以项目级为例，全局级把路径换成 `~` 下的对应位置）：

1. 确定作用范围：当前项目还是所有项目。
2. 复制脚本并加执行权限：

```bash
mkdir -p .claude/hooks
cp skills/misc/git-guardrails-claude-code/scripts/block-dangerous-git.sh .claude/hooks/block-dangerous-git.sh
chmod +x .claude/hooks/block-dangerous-git.sh
```

源路径以你实际存放仓库的位置为准；用 skills.sh 装的话文件已经在你的项目里。
3. 把上面第 2 节的 JSON 写进 `.claude/settings.json`；文件已存在就只合并 `hooks.PreToolUse` 数组，不动其他键。
4. 可选：调整拦截列表。往 `DANGEROUS_PATTERNS` 数组增删模式行即可，改的是副本。
5. 验证：

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | .claude/hooks/block-dangerous-git.sh; echo "exit code: $?"
```

预期结果：stderr 打印 `BLOCKED: 'git push origin main' matches dangerous pattern 'git push'. ...`，退出码 2。再测一条安全命令 `echo '{"tool_input":{"command":"git status"}}' | .claude/hooks/block-dangerous-git.sh; echo "exit code: $?"`，预期无任何输出、退出码 0。

安装完成后，智能体在这个项目里每次要执行 Bash 命令前都会先过这个脚本，命中列表的命令直接被挡下。若你让智能体自己完成整个安装，输入 `/git-guardrails-claude-code` 或描述需求，它会按 `SKILL.md` 的 5 步问你范围、复制、写配置、问自定义、跑验证。

## 5. 两个已知缺陷与规避

这个技能在 `misc/` 冻结政策下不会被修（出处：`SCOPE.md` 第 17 行、`.out-of-scope/frozen-misc-skills.md` 第 3 行），以下缺陷的标题原文都登在 `.out-of-scope/frozen-misc-skills.md` 第 15 至 18 行。

### 5.1 issue #301：git 全局选项绕过

缺陷原文标题：`block-dangerous-git.sh` 能被任何 git 全局选项绕过（例如 `git -C <dir> push`）。机制原因：脚本的匹配是对命令文本做子串正则。带 `git` 前缀的那 7 条模式要求 `git ` 后面紧跟子命令名，而 git 允许在子命令前插全局选项：`git -C /path push` 里 `git ` 后面是 `-C`，模式 `git push` 匹配不上；这条命令也不含 `push --force` 或 `reset --hard` 片段，于是 9 条全部落空，脚本走到 `exit 0` 放行。`clean -fd`、`branch -D`、`checkout .` 这些变体同理被绕。规避：按第 4 节步骤 4 改你自己那份副本，把带前缀的模式放宽成允许选项插入的写法（例如把 `git push` 换成 `git( [-C]? +[^ ]+)* *push` 这类思路，或至少补一条 `git .* push` 宽匹配）；同时用第 4 节步骤 5 的 echo 测试逐条验证新模式的命中。宽匹配有误伤可能（grep 默认在命令文本任意位置找子串，一条无关字符串也可能被挡），这正是把脚本复制给你自己改的原因。

### 5.2 issue #898：缺少 jq 时放行

缺陷原文标题：缺少 jq 时钩子会放行，且漏掉常见的 git 写法。机制原因：第 4 行取命令文本依赖 `jq` 命令存在；机器上没装 `jq` 时，命令替换的结果是空字符串，`COMMAND` 为空，第 18 至 23 行的循环里 `grep` 对空输入永远不命中，脚本落到第 25 行 `exit 0`，于是所有命令一律放行，而且不会有任何报错提示你 jq 缺失。这是典型的"检查器坏在放行侧"：安全脚本失效时默认通过，失效本身又静默。规避两条：装好 `jq`（验证用 `jq --version`）；每次改完脚本或换机器后，跑一遍第 4 节步骤 5 的验证命令，确认还能拿到退出码 2 加 BLOCKED。jq 缺失时这条验证命令会先在 stderr 打出 `jq: command not found` 之类的报错、然后仍以退出码 0 结束，报错加 0 的组合就是依赖缺失的暴露点。

两条缺陷合起来的教训值得带走：给 hook 写检查脚本时，要显式处理"依赖缺失"和"输入取不到"两种情况，让它们走拦截侧而不是放行侧，或者至少打一条让人看见的告警。这个脚本没有做，冻结政策下也不会有人替它做。

## 6. 延伸阅读

- hook 与斜杠命令、子智能体等概念的定义：[../00-入门准备/02-预备知识与环境.md](../00-入门准备/02-预备知识与环境.md)
- misc 分类为什么不进插件、怎么单独安装：[../03-模块拆解与组合实战/07-在建与冻结技能.md](../03-模块拆解与组合实战/07-在建与冻结技能.md)
- 冻结政策与范围决策：[./02-技能库的工程化配套.md](./02-技能库的工程化配套.md)
- 全部已知缺陷汇总：[./04-已知缺陷与规避汇总.md](./04-已知缺陷与规避汇总.md)
