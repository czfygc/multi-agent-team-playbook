---
name: evidence-before-claims
description: Use before claiming any task is done, fixed, passing, or deployed.
license: MIT
---

# Evidence Before Claims

Never claim done from memory, intention, or an earlier run.

1. Restate the exact claim you are about to make.
2. Run a fresh check that could falsify it (test, build, live fetch, read-back).
3. Read the full output, not just the exit code or headline.
4. Quote the decisive lines: command, result, counts, URL, version.
5. Name what was *not* checked. Unchecked scope is not a pass.
6. The person/agent who made the change does not self-accept important work; a non-author re-runs the check.

Red flags: "should work", "probably fixed", screenshots without timestamps, a green test that never exercised the changed path.

中文：宣称完成前先跑新鲜验证，读全输出，报证据与未查范围；修的人不自验收。
