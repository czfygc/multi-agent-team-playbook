---
name: handoff
description: Use when a session ends, context is running out, or work moves to another agent.
license: MIT
---

# Handoff

Write the handoff before you need it, for a reader with zero shared context.

Include:
- Current state: what is done, with evidence links/paths.
- In flight: what is running, who owns it, expected next signal.
- Decisions made and why; options rejected and why.
- Open questions and who must decide them.
- Exact next step, in order, with the first command/action.
- Traps: known failure modes, stale assumptions, things that look done but are not.

Never include secrets, passwords, tokens, or personal paths. Reference where a credential lives, never its value.

中文：交接写给零上下文的接手者：状态、证据、决策、未决问题、下一步与坑；密钥零明文。
