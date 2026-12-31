---
name: dispatch-sync
description: Use when assigning work to another agent or teammate.
license: MIT
---

# Dispatch Sync

A dispatch is not sent until the receiver can start without guessing.

Every dispatch carries:
- **Goal restated** in one or two sentences, plus what is explicitly out of scope.
- **Context pack**: relevant files/URLs, current state, prior decisions.
- **Memory excerpt**: standing rules that apply to this task.
- **Ownership**: which files/areas this seat owns; who else is working nearby.
- **Acceptance evidence**: the exact artifacts that prove completion (test output, URL, diff, screenshot).
- **Blocker rule**: report blockers immediately with command, output, and exit code — never sit idle silently.

Verify ticket/issue numbers before sending. A wrong number can burn a whole session.

中文：派单带目标、上下文包、记忆摘录、文件所有权与验收证据，缺一不发；编号先核实。
