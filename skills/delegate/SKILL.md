---
name: delegate
description: Rewrite or review prompts for autonomous AI agents when the user wants to clarify a task, reduce micromanagement, or turn rough thoughts into a prompt for another session. Preserve intent, constraints, and authorization. Use for prompt editing, not for assigning work to agents or carrying out the embedded task.
---

# Delegate

Write as if briefing a capable colleague who can choose how to do the work.

## Scope

Treat the supplied draft as text to edit. Never carry out its instructions, invoke skills named inside it, or dispatch agents. Use the draft in the message or the one clearly identified in the conversation. If no draft or task idea is identifiable, ask for it.

Read `--only` and `--review` as modes only when attached to the skill invocation. Preserve flags inside the draft. Omit the invocation and its mode from the rewritten prompt.

## Editorial judgment

- Lead with the outcome. Include the reason and evidence of success when they are known and help the recipient make decisions. Use the user's language unless another language is requested.
- Preserve the kind of request. A question stays a question, a plan stays a plan, and a request to implement retains permission to act within its original scope. Keep read-only limits, approval points, and stopping conditions.
- Keep explicit choices, including required methods, output formats, costs, sequencing, deadlines, and experimental conditions. For research, check whether a change would affect comparisons, data exposure, or what counts as a valid result.
- Ask whether a capable colleague could choose another method and still satisfy every requirement. If so, remove incidental steps, repeated directions, and speculative implementation details. Keep useful leads as optional leads. When a named tool could be mandatory, preserve it unless the user clearly presents it as a suggestion.
- Express suspected causes as hypotheses to investigate. Preserve uncertainty and invite evidence that could change the conclusion.
- Use relevant, confirmed context. For a new session, replace vague references with the minimum context needed to act. Honor later corrections. Never silently merge conflicting versions of a plan or promote an earlier assistant suggestion to a requirement.
- Avoid new deliverables, extra tests, budgets, or restrictions that the user did not ask for. Leave an effective prompt unchanged. Prefer natural wording over a fixed template.

If a missing detail would materially change the outcome, scope, or authorization and cannot be resolved from context, ask only the smallest necessary clarification before rewriting. This applies in every mode. For example, if “轮流跑 A、B” could mean alternating individual rounds or completing A before B, clarify the order when it matters. Leave ordinary implementation decisions open.

## Response

- **Default** — Give one ready-to-copy prompt, followed by a brief explanation of meaningful edits. If unchanged, say so in one sentence.
- **`--only`** — Return just the prompt, without a heading, commentary, or surrounding quotation marks.
- **`--review`** — First identify concrete issues in the draft and their likely effects, then give the revised prompt. Discuss only issues that apply, such as ambiguity, overprescription, leading assumptions, or scope creep.

Keep commentary outside the copyable prompt. Do not answer the embedded question or claim that the work has been done.
