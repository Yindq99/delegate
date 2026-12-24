# Delegate

[English](README.md) · **简体中文**

把零散想法整理成可以直接交给另一个 AI 的任务指令。你已经决定的事写清楚，具体做法给执行者留出空间。

**这个 Codex Skill 只改写提示词，不执行其中的任务。**

## 看一个例子

安装后，把下面这段话粘贴到 Codex 中。

```text
$delegate --only

上周开始 CI 慢了好多，我怀疑新缓存坏了。
要不先翻最近十次运行，把每一步的耗时抄到表格里，
再对比一下缓存命中情况？我想先搞清楚原因，再决定要不要回滚。
只能用已有日志，不要重跑任务，也不要改任何东西。
```

**改写示例**

> 请仅根据已有的 CI 日志，查明上周流水线变慢的原因。评估新缓存能否解释这次性能下降，并说明现有证据是否支持回滚。不要重跑任务或做任何修改。

缓存故障仍是待验证的猜测。整理表格只是一个思路，可以省略。只读限制则完整保留。

## 安装

在 Codex 中发送下面这条消息，从 GitHub 安装 [Skill 目录](skills/delegate)。

```text
$skill-installer https://github.com/Yindq99/delegate/tree/main/skills/delegate
```

<details>
<summary>在 macOS 或 Linux 上从本地副本安装</summary>

在仓库根目录执行以下命令。如果目标目录已存在，命令会停止，保留原有版本。

```sh
dest="${CODEX_HOME:-$HOME/.codex}/skills/delegate"
mkdir -p "$(dirname "$dest")" && mkdir "$dest" && cp -R skills/delegate/. "$dest/"
```

</details>

重启 Codex，输入 `$delegate`，接着写下你的想法。

## 选择输出方式

| 在 Codex 中输入 | 你会得到什么 |
| --- | --- |
| `$delegate` | 可复制的提示词，附上简短的修改说明。 |
| `$delegate --only` | 仅输出提示词，适合直接粘贴到新会话。 |
| `$delegate --review` | 先指出具体问题及影响，再给出改写版本。 |

把模式参数紧跟在 `$delegate` 后面。草稿里的命令参数会原样保留。默认沿用你的语言，也可以指定其他语言。

## 哪些细节会保留？

| 你的原话 | Delegate 如何处理 |
| --- | --- |
| “也许可以用 Redis。” | 将 Redis 视为可选方案。 |
| “必须用 Redis，因为所有工作进程共用这个队列。” | 保留技术选型及其原因。 |
| “增加重试会有帮助吗？” | 保留咨询意图，不授权执行修改。 |
| “A、B 轮流跑。” | 若顺序影响结果且上下文不明确，先问清是逐轮交替，还是完整跑完 A 再跑 B。 |

如果歧义会影响结果，任何模式都可能先提问，包括 `--only`。已经足够清楚的提示词可以原样保留。

[查看完整指令](skills/delegate/SKILL.md) · [查看 Codex 界面配置](skills/delegate/agents/openai.yaml)
