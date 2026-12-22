# Session 7 · review round 3 — B1b PR A (fresh reader over the round-2 fixes)

After this round (lead): R3-1, R3-2, R3-3 fixed in tests/Harness/BotProcess.cs (Scrub/Keep; tested with pwsh by owner 4: IPv4-mapped IPv6, cut-inside-token, Exception names).

---

# Session 7 · review round 3 — B1b PR A · fresh reader, before the first CI push

Read-only. Working tree of `Spixi-bot` (diff vs HEAD `77c53f2`, `--ignore-cr-at-eol`), Core k = `Ixian-Core` @ `1ff5435`.
Nothing compiled. pwsh is not installed in the cloud container this round, so the `Scrub`/`Keep` logic was replayed in
Python `re`. The patterns used (character classes, `\b`, `\d`, `{n,}`, alternation) behave the same in .NET and Python.
Files read in full: `tests/Harness/BotProcess.cs`, `ManagedProcess.cs`, `ScenarioRun.cs:60-140`, `Markers.cs`,
`Harness.csproj`, `bot-smoke.ps1:1-45`, Core k `TransactionInclusion.cs:140-156, 912-1017`, `CoreNetworkProtocol.cs:534-542`.

## 1 · Round-2 fixes

| ID | Verdict | Evidence |
|---|---|---|
| R2-2 | **VERIFIED** | `BotProcess.cs:219-226`: lines that match `processing block header\|Processed \d+ block headers` (IgnoreCase) are counted. The first line that contains `Exception occurred while processing block header` (Ordinal; same casing as Core) is kept through `Keep`. That text also matches the count regex, so the nested check is reachable. Output `:232-235` names both items. Core k wording and citations are correct: `Processed {0} block headers in {1}ms.` = TransactionInclusion.cs:993, `"Exception occurred while processing block header: " + e` = :1006 (inside the `catch (Exception)` of `receivedBlockHeaders3`, so the `SequenceEqual` path at :948 lands there), `Requesting block headers` = :1017, TIV lines :408-904. Only the first log line of the exception is kept (`ReadLine`), i.e. type + message, never the stack trace. |
| R2-3 | **VERIFIED** | `Keep` (`:244-248`) cuts to 400, scrubs, then cuts to 200 + `…`. `Scrub` runs only from `Keep` (grep: callers `:212`, `:224` only). Counting regexes on all lines are literal-anchored (`request\w*…`, `error\|warn\|exception`, `seed\|connect`): linear. Replay: 100,000-char run, 400-char hex/colon run, 400 digits → < 1 ms total. |
| R2-6 | **VERIFIED** | `Scrub` last rule `[A-Za-z0-9+/=_-]{25,}` → `<id>` (`:264`). A digit-free base58 token of 58 chars is replaced (replay case 1). No lookaround, so no backtracking blow-up. |
| R2-3/R2-6 compile + no-throw | **VERIFIED** | `string? headerException` is only concatenated after the null test (no CS8600/CS8602; Nullable is on, no TreatWarningsAsErrors in `Harness.csproj`). `Substring` bounds are guarded by the length tests. `Regex.IsMatch/Replace` static overloads with constant valid patterns. `…` is UTF-8 in a UTF-8 file (no BOM; Roslyn's default is UTF-8). The whole body is inside `try … catch (Exception)` → type name only. `HeaderEvidence` cannot throw. |
| Marker / classification | **VERIFIED unchanged** | `:164-170`: `sawZero` gate unchanged. Text = `Markers.Tag(TestnetUnreachable, caseLabel)` = `INFRA-TESTNET-UNREACHABLE[join:store]` etc., same as `harness.yml:152` (seed-none) and the INFRA annotation filter `:277`, `:378` (SimpleMatch). The evidence comes after the marker and is one line (ReadLine strips CR/LF; ANSI stripped), so `Select-String` first-4-lines annotations still carry the marker line. The evidence cannot contain another marker string. |
| Leak check | **VERIFIED for the reachable lines**, 2 theoretical gaps → R3-2, R3-3 | Kept lines are TIV error/warn lines and the first header-exception line. Every Core k TIV error/warn line (:408-904) carries a block number + `Crypto.hashToString(checksum)` (hex 64 → `<hex>`/`<id>`), no endpoint, no address, no key. The exception's first line is type + message. `last` (API body) is the blockheight JSON. No message text reaches the annotation. |
| R2-4 | **VERIFIED** | `ManagedProcess.cs:489-493`: after `Kill(entireProcessTree: true)` a bounded `WaitForExit(2000)`. Exceptions: `Kill` on an already-exited process (race after the 5 s cancel) and `WaitForExit` are inside the outer `try … catch (Exception) {}` (`:482-496`); `WaitForExit(int)` exists on `Process`, `System.Threading` imported. Order: exit wait → `StopTailAsync` (tail's last read after the exit) → `finalState = State()` → `Dispose`. `AddExit` from the stream EOF sees `disposed == 1` → no false `crashed`. Own-console path (`:473-481`) is not touched by this fix. `ScenarioRun.cs:94-97` comment now matches the code (stdin close ignored, kill after 5 s, no stop sequence). The 2 s wait is synchronous inside an async method (blocks one pool thread at most 2 s, at dispose only) — acceptable. |
| R2-5 | **VERIFIED** | `bot-smoke.ps1:8-13` now states f6 vs k hello behaviour; citations correct (k `TransactionInclusion.cs:143-155` stub header, `CoreNetworkProtocol.cs:536-541` `getLastBlock()==null` check; f6 :509-514 per round 2). Comment-based help `<#` line 1 … `#>` line 25 intact, `param(` follows. 208/208 lines CRLF, no BOM (the file has had `§` before; pwsh reads UTF-8). The smoke sends no hello, so the paragraph is context only — correct, not a test claim. |

## 2 · New findings

**No MAJOR.**

### R3-1 · NIT · `<id>` rule masks the exception type that R2-2 was added to show
- Where: `BotProcess.cs:264` with `:224`.
- Mechanism: `.` is not in the class, so `System.` survives, but any type name of 25+ chars is replaced: `InvalidOperationException` (25), `ArgumentOutOfRangeException` (27), `KeyNotFoundException` survives (20), `ArgumentNullException` survives (21). Replay: `…processing block header: System.<id>: Sequence contains no elements`. The message after the type still survives, so the cause is usually still readable. The `:254` comment admits "long CamelCase identifiers are masked too".
- Fix (optional): in the `<id>` replace, use a `MatchEvaluator` that keeps a match `^[A-Z][A-Za-z]*Exception$`, or apply the rule only to tokens that are not followed by `:` after `System.`. Not needed for push 1.

### R3-2 · NIT · IPv4-mapped IPv6 leaks three octets
- Where: `BotProcess.cs:260` runs before the IPv4 rule `:261`.
- Mechanism: `[::ffff:192.168.10.20]:10234` → the `::` rule eats `[::ffff:192` (hex class includes digits) → `<ip>.168.10.20]:10234`; the IPv4 rule then needs four octets and does not match. Replay cases 2 and 3 confirm. .NET prints dual-stack peers in this form.
- Reachability today: none — no kept line (TIV error/warn, header exception first line) carries an endpoint in Core k. Pre-existing since round 1; round 2 did not test this form.
- Fix: move the IPv4 rule (`:261`) above the two IPv6 rules.

### R3-3 · NIT · Cut-before-scrub can leave a short address fragment
- Where: `Keep`, `BotProcess.cs:246-247`.
- Mechanism: the 400 cut can split a token; a tail fragment < 25 chars escapes `<id>`. Scrubbing then shortens the earlier text (each long token → 4 chars), so the fragment can move inside the 200 cut. Replay case 8: 14 long tokens + an address straddling char 400 → `… xxxxxxxABCDEFGHJKLMNPQ` (15-char address prefix) survives. A partial IPv4 at the cut is still caught when it has 4 octets (case 7), not when it has 3.
- Reachability today: none — needs a kept line > 400 chars that carries an address; Core k TIV lines are ~150 chars and carry none.
- Fix: after the 400 cut, drop the trailing partial token (`s = s.Substring(0, s.LastIndexOf(' ') + 1)` when the cut happened), then scrub.

## 3 · Coverage

- Compile-by-reading of all changed lines in `BotProcess.cs` (`HeaderEvidence`, `Keep`, `Scrub`) and `ManagedProcess.DisposeAsync`/`StopTailAsync`; Nullable flow; usings; csproj properties (net10.0, Nullable enable, ImplicitUsings disable, no warnings-as-errors).
- Runtime: no-throw of `HeaderEvidence`; marker text and per-case tag vs CI matrix (`harness.yml:152`) and INFRA annotation steps (`:277-278`, `:378-379`); single-line evidence; Scrub performance on long input; dispose order and exception paths in redirect and own-console modes; `AddExit` after dispose.
- Leak: every Core k TIV log statement :408-904 checked for endpoint/address content; header exception line; replay of 9 inputs (digit-free base58, IPv4-mapped bracket/no-bracket, long exception names, IPv6 forms, host:port, cut-boundary IP and address).
- Smoke: comment-help block boundaries, CRLF count, BOM, citations vs Core k source; Node.start order (API `Node.cs:276`, server `:333` before `NetworkClientManager.start(2)` `:336`) still consistent with the smoke's port/API checks.
- Not covered: actual compile and run (CI); pwsh parse executed (pwsh missing in the container — structure checked by reading).

**Verdict: CLEAN (0 MAJOR)** — 0 MINOR, 3 NIT (R3-1 diagnostics, R3-2 and R3-3 theoretical leaks, none reachable from the lines kept today). R3-2 is a one-line reorder and is worth doing before push 1 if the file is touched again.
