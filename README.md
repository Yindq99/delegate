# Delegate

**English** · [简体中文](README.zh-CN.md)

A Codex skill that turns rough notes into a prompt you can hand to another agent. It keeps the decisions you’ve made and leaves room for the agent to choose how to do the work.

**Delegate edits the prompt. It never runs the task inside it.**

## Try it

Paste this into Codex after installing the skill.

```text
$delegate --only

CI got much slower last week. I bet the new cache is broken.
Maybe start by opening the last ten runs, copying each step’s
duration into a spreadsheet, then comparing cache hits.
I need to know what changed before I decide whether to roll back.
Use existing logs only. Don’t rerun jobs or change anything.
```

**Example rewrite**

> Use existing CI logs to identify what slowed down the pipeline last week. Assess whether the new cache explains the slowdown and what the evidence suggests about rolling it back. Don’t rerun jobs or change anything.

The cache stays a hypothesis. The spreadsheet drops out because it was a suggestion. The read-only boundary stays intact.

## Install

Ask Codex to install the [skill directory](skills/delegate) from GitHub.

```text
$skill-installer https://github.com/Yindq99/delegate/tree/main/skills/delegate
```

<details>
<summary>Install from a local copy on macOS or Linux</summary>

Run from the repository root. This creates a new directory and stops if a copy already exists.

```sh
dest="${CODEX_HOME:-$HOME/.codex}/skills/delegate"
mkdir -p "$(dirname "$dest")" && mkdir "$dest" && cp -R skills/delegate/. "$dest/"
```

</details>

Restart Codex and type `$delegate` followed by your draft.

## Choose a mode

| In Codex | What you get |
| --- | --- |
| `$delegate` | One copyable prompt and a brief explanation of meaningful edits. |
| `$delegate --only` | Just the prompt, ready to paste into a new session. |
| `$delegate --review` | Specific issues, how they affect the task, and a revised prompt. |

Put the mode next to `$delegate`. Flags inside the draft stay part of the draft. Delegate uses your language unless you ask for another one.

## What stays in the prompt?

| Your draft says | Delegate’s response |
| --- | --- |
| “Maybe use Redis.” | Treats Redis as an option. |
| “Use Redis because our workers share that queue.” | Keeps Redis and the reason it matters. |
| “Would adding retries help?” | Preserves the question. No implementation is authorized. |
| “Run A and B in turns.” | If the order matters and context is missing, asks whether to alternate rounds or finish A before B. |

A material ambiguity can trigger a clarification in any mode, including `--only`. A clear draft can pass through unchanged.

[Read the full instructions](skills/delegate/SKILL.md) · [View the Codex interface settings](skills/delegate/agents/openai.yaml)
