---
name: complex-implementation
description: Use before writing complex logic, large refactors, or multi-file features.
license: MIT
---

# Complex Implementation

Slow down before the first line; most rework is born in the first hour.

1. Restate the goal and the non-goals. Confirm the boundary.
2. Map the existing code paths you will touch; name every consumer.
3. Write the smallest end-to-end slice first, prove it, then widen.
4. Prefer one owner per file during parallel work; overlapping edits are a merge tax.
5. Cap rework: after two failed repair rounds on the same problem, stop, preserve evidence, and hand off or re-plan.
6. Keep a rollback path for anything that changes live state.

中文：复杂逻辑先复述目标与边界、摸清调用链、小步端到端验证；同一问题最多两轮修复。
