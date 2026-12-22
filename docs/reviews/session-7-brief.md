# Review brief — session 7, B1b PR A (port to .NET 10 + Core v0.9.8k)

## 1 · What landed (uncommitted, branch to be `b1b/port`)
- Bot: `SpixiBot/Meta/Node.cs`, `Meta/SpixiBotTransactionInclusionCallbacks.cs`, `Network/NetworkProtocol.cs`,
  `Network/StreamProcessor.cs`, `Program.cs`, `Meta/Config.cs`, `Meta/Settings.cs`, `Meta/StatsConsoleScreen.cs`,
  `Network/PushNotifications.cs`, `SpixiBot.csproj`, `SpixiBot.sln`.
- New: `SpixiBot.Common/` (SerialWorkQueue), `tests/SpixiBot.Common.Tests/` (+ `stryker-config.json`),
  `tests/SimClient/Glue/WireEvent.cs`, `tests/smoke/wire-diff.ps1`, `core.pin`.
- Harness/SimClient: `tests/Harness/{BotProcess,HarnessConfig,HistoryCursorTests,ManagedProcess,RelayEchoAckTests,ScenarioRun}.cs`,
  `tests/SimClient/{Glue/SimNode.cs,Program.cs,README.md}`.
- CI: `.github/workflows/harness.yml` (rewritten), `tests/smoke/bot-smoke.ps1` (`-StopWithSigint`).
- `tests/smoke/patch-linux-start.ps1` will be `git rm`-ed (the session cannot delete).
- Rows: D-049–D-056; plan `docs/design/b1b-port.md`; contract `docs/design/b1b-pr-a-contract.md`.

Diff: `git --no-optional-locks -c maintenance.auto=false diff --ignore-cr-at-eol -- <path>` (the working tree is CRLF,
HEAD is LF; plain `git diff` shows every line). New files: read them whole.

## 2 · How it runs
Not built: no compiler here (D-019). This review IS the pre-push gate (L22). CI then runs: port-build (Linux+Windows,
start smoke, Linux SIGINT stop smoke, unit tests), harness normal Linux+Windows on the ported bot, 12 self-tests on
Linux, legacy-normal (Windows, bot `c44651c` + Core f6), wire-diff, dependency-review, stryker (non-blocking).

## 3 · Auditor scopes (disjoint)
| Auditor | Scope |
|---|---|
| A · runtime behaviour | Will the ported bot START, SERVE and STOP on Linux and Windows under the harness? Trace end to end through Core k source: start order (TIV/header store/queue/network), D-044 guard (`blockheight` 0 until a real header), hello acceptance at k, every B1a scenario path (join/info, relay+ack, history cursor, react/delete/admin, unknown codes, leave incl. store-mode crash on Linux = exit 134), the s2data queue (ordering, stop first, no deadlock), payment stub, keepAlive2, SIGINT stop → "Spixi Bot stopped." + exit 0 (foreground threads?). Each of the 12 self-tests: does its break still produce exactly its marker on the ported bot on Linux? Also: no address/key/IP/message text in any NEW log line. |
| B · compile-read | Every changed/new C# file as a compiler would: types, namespaces, usings, overloads, access modifiers, nullability (SpixiBot.Common has TreatWarningsAsErrors + Nullable), obsolete APIs, xUnit v3 API in the tests, csproj/sln validity, package versions vs what Core k needs, the shared-project import. Core k = `$HOME/mnt/Ixian-Core` (1ff5435). Also SerialWorkQueue logic (races, counts) and whether each unit test fails when its behaviour breaks. |
| C · CI + scripts | `harness.yml` (expressions, matrix include list, needs/if, artifact names/paths across upload→download, Windows vs Linux shells, checkout paths vs csproj import `..\..\Ixian-Core`, legacy job layout, timeouts, permissions), `bot-smoke.ps1` (pwsh correctness, redirect capture, SIGINT, exit code), `wire-diff.ps1` (parser vs Core f6 and k writers, shape rules, expected rows, exit codes, can it pass vacuously?), `break-bot.ps1` needles against the NEW `StreamProcessor.cs`/`Messages.cs` with CRLF (count exactly as the script does; patched code must still compile), every marker string byte-equal to what the tests throw, no marker a substring of another. |

## 4 · Must hold
- No wire change beyond Core k's own (b1b-port.md §4). No new log line with address, key, IP, message text.
- Legacy behaviour kept except rows listed in b1b-port.md §3.2 and D-054 (stop line).
- The harness still runs the legacy bot (net8.0, own console on Windows) for `legacy-normal`.
- One writer per file (contract §1).

Accepted dials — do not re-open: D-049–D-056 (two PRs, payment stub, non-blocking queue bound 10,000 drop-new, stop
first, suite layout, core.pin, Stryker non-blocking, branch/commit/push budget), D-042 (BE deferred), D-046.

## 5 · Verdict
**PASS — CLEAN after 3 rounds**, before the first push (L22). Environment: read-only source review against Core k
`1ff5435` (no compiler, D-019); auditor C and the round-2 reader ran actionlint, pwsh (`wire-diff.ps1` on synthetic
f6/k data, `bot-smoke.ps1` against a fake bot, all 10 `break-bot.ps1` breaks on CRLF copies of the new sources).
CI is the next gate.

| Round | Reader | MAJOR | MINOR | NIT |
|---|---|---|---|---|
| 1 | three disjoint auditors (A runtime · B compile-read · C CI + scripts) | 1 | 6 | 14 |
| 2 | fresh break-my-verdict reader | 0 | 2 | 5 |
| 3 | fresh reader over the round-2 fixes | 0 | 0 | 3 |

**MAJOR (r1 A-1):** the bot interrupted its maintenance and push threads while they slept with no handler → unhandled
`ThreadInterruptedException` → the process died on every clean stop, legacy included (hidden because the harness kills
the bot). Fix: both loops catch the interrupt; push inner catches rethrow it; `running = false` before the interrupt.
Lesson L34. The Linux SIGINT stop smoke (D-054) is the proof in CI.

Every finding was verified against source before fixing. Fixed: A-1, A-2 (comments), A-3 (INFRA evidence), B-1, B-3,
C-1, C-3, C-4, C-5, C-7, R2-2…R2-6, R3-1…R3-3. Recorded, not fixed (with reason): B-2/A-4 → H24 (PR B), R2-1 → H25
(Core, BE), A-6 → H26 (security batch), A-5 → H27, B-4/B-5/B-6/B-7/B-8, C-2 (plan §4 design), C-6 (pin Stryker after a
working run), C-8 (→ §6.1 as built), R2-7 (first hands-on test: stop of a fully connected bot).
Lead's needle check (contract §4): all 10 needles occur once (delete-sign once in scope).
Residual H (proven by CI): compile; RocksDB/Mono.Nat on Linux; SIGINT → exit 0; Linux exit 134 for the stack overflow
and the `unknown` FailFast; Stryker on .NET 10; dependency graph enabled on the fork.
