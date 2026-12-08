---
"e2e": patch
"@e2e-dev/core": patch
"@e2e-dev/acp": patch
---

Cached `agent.act` steps now run read-only project tools again during replay instead of skipping them, including tools passed to one `agent.act` call. Replay continues only when each tool returns the same result as before. When a tool returns different data, throws, or returns output that can't be cached, replay hands the rest of the step to the agent, or fails with `REPLAY_MISSING` naming the tool under `--strict-cache`. Recordings made before this release keep skipping read-only tools and replaying recorded text typed from them until you delete them (`npx e2e cache clear`, or the entry's file) and record the step again. [Cached runs](https://e2e.com/docs/tools#cached-runs)

Also in this change:

- When replay hands off, the built-in agent gets the output of each read-only tool that already ran, including the new output when a result changed, trimmed to the normal tool-output limit and treated as data, not instructions. The agent never gets a tool output that holds a secret, even if that value becomes a secret later in the replay. If a tool's output holds a configured secret when it returns, replay stops at that call.
- When a read-only tool's output changes and the step still passes in `read-write` mode, e2e updates the cache entry with the new recording.
- If a project tool throws or returns output that can't be cached, e2e records a passing step up to that call, so later runs stop there too.
- Recording now stops at the first gap. Nothing after a gap is stored, reports count fewer recorded actions, and older entries with actions after a gap are rewritten on their next `read-write` run.
- When replay can't confirm whether the first recorded action took effect, it now hands off to the agent with a warning instead of counting as a cache miss. The ACP executor now tells its coding agent when replay stopped before any recorded action completed.
- For custom executors, any `runTool` call and any tool a `createToolLoopExecutor` executor adds itself (other than `createGrammarTools`), read-only or not, now ends the recording as a gap at the first call. Earlier releases left a gap only for `mutates: true` calls and replayed custom loop tools whole.
- Numbers in a tool result that match a configured secret, such as `{ code: 482910 }` when `"482910"` is a secret, are now redacted before the model sees them, including in results the ACP executor sends to its coding agent. If a tool uses `toModelOutput`, it still gets the original numbers and e2e redacts its output afterward. Earlier releases redacted only strings and keys.
