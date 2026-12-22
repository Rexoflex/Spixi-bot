# Session 7 · review round 2 — B1b PR A (fresh reader, break-my-verdict)

Fixes after this round: R2-2, R2-3, R2-6, R2-4 (owner 4), R2-5 (CI owner); R2-1 recorded as b1b-port.md H25 (Core, BE); R2-7 recorded for the first hands-on test.

---

# Session 7 · review round 2 — B1b PR A · fresh "break my verdict" reader

Read-only. Working tree of `Spixi-bot` (diff vs HEAD `77c53f2`, `--ignore-cr-at-eol`), Core k = `Ixian-Core` @ `1ff5435`
(tag v0.9.8k), Core f6 via `git show f6fb55b:`. Nothing was compiled. Executed in the cloud container (pwsh 7.5.3,
actionlint 1.7.7) on staged copies: `wire-diff.ps1` on synthetic f6/k-shaped data, all 10 `break-bot.ps1` breaks on
CRLF copies of the current `StreamProcessor.cs`/`Messages.cs`, actionlint on `harness.yml`, and the `Scrub` regexes.

## 1 · Round-1 fixes

| ID | Verdict | Evidence |
|---|---|---|
| A-1 | **VERIFIED** | `Node.cs:470-491` whole `while` inside `try … catch (ThreadInterruptedException) {}`; `Node.cs:423` `running = false` before `Interrupt()`/`Join()`. `PushNotifications.cs`: whole loop wrapped; the three new `catch (ThreadInterruptedException) { throw; }` clauses each come BEFORE their `catch (Exception)` (no CS0160) and `using System.Threading` is present; the inner `throw` inside a catch block propagates to the middle try's TIE clause, then to the outer handler; `sendPushMessage` rethrows the TIE from `.Result` (Task.Wait is interruptible, throws TIE unwrapped). Retry loop guarded by `running`. No other bot thread is interrupted on the stop path (`StatsConsoleScreen.stop` only clears a flag; it is null in redirect mode). Every Core k thread that `Node.stop` interrupts catches TIE: TIV `onUpdate` (TransactionInclusion.cs:163-194), keep-alive (PresenceList.cs:616-626), API loop (`GetContext` catch-all → return, GenericAPIServer.cs:678-689), NetworkQueue (:419,430), NetworkServer (:243,263), UpdateVerify (:122,141), Logging (:310). Remaining foreground threads after `Node.stop`: none (mainLoop ends on `Program.running=false`; NetworkClientManager/RemoteEndpoint/IStorage loops are thread-pool tasks; s2data worker, Logging, UpdateVerify, push are background). Stop cannot hang: every Join targets a thread that catches TIE; queue join has a 5 s cap; `NetworkClientManagerBase.stop` awaits a loop that catches everything (:122-152). SIGINT smoke path traced: with seed `127.0.0.1:1`, `Node.start` sits in `NetworkClientManager.start(2)`'s wait loop (k NetworkClientManagerBase.cs:87-112) until SIGINT sets `forceShutdown`; start then finishes (maintenance/push/keep-alive are created), `Main` skips its wait, `onStop` → `Node.stop` → `Logging.stop` → `Spixi Bot stopped.`, `Main` returns → exit 0. |
| A-2 | **VERIFIED** (code comments) | `BotProcess.cs:17-26,111-125` now state the k behaviour. Residual NIT R2-5 (bot-smoke header). |
| A-3 | **VERIFIED as implemented, but the evidence misses the main failure line** → R2-2 | `HeaderEvidence()` (`BotProcess.cs:183-224`) cannot throw (catch-all, type name only); text is scrubbed before use; `Scrub` regexes are valid .NET syntax and work (run: IPv4:port, IPv6 incl. `::` and `[..]:port`, host:port, hex ≥16, base58/base64 ≥25 → replaced). Leak check: the exception text goes into `harness-test.txt` and the INFRA annotation; only counts, scrubbed TIV lines (≤5 × 200 chars), the seed name and the API body. No address/IP/key observed to survive except the rare case in R2-6. |
| B-1 | **VERIFIED** | `ScenarioRun.cs:77-99`: report in `finally` after all disposes. No path loses the report: `ManagedProcess.DisposeAsync` swallows everything (`:470-498`), `SimMember.DisposeAsync` swallows the quit send, `SafeReport` catches all, `DisposeHttp` = `HttpClient.Dispose` (no throw). A test exception is not masked (nothing in the finally throws). `Dump()` uses `finalState` taken before `process.Dispose()`; `State()` catches the disposed case; `LogTail()` reads files only. Comment overclaims (R2-4). |
| B-3 | **VERIFIED** | Count line moved to the end of `Node.stop` (`Node.cs:447-452`), after `NetworkServer.stopNetworkOperations`; `Stop(5 s)` still first (D-055). Counts only, `{n}` placeholders match 4 args. |
| C-1 | **VERIFIED** (run) | Synthetic legacy (f6 writers: no group tail, BotInfo ends at userCount) vs ported (k: `+00 00` tail, BotInfo `+00 00`): exit 0, rows `expected: H4`, `expected: H4+H6`, relayed member chat (k-built on both sides) `same`. Ported extra shape (`+05`) → exit 1. Missing legacy dir → exit 1. Only a member-built row on both sides → "H4 not observed" → FAIL. |
| C-3 | **VERIFIED** | Keys de-duplicated as strings, then sorted by two numeric keys (`wire-diff.ps1:275-277`). |
| C-4 | **VERIFIED** (run) | All 10 breaks apply exactly once on CRLF copies; the patched lines are exactly the header cites: relay 449, ack 107, info 464, cursor Messages.cs:208, reaction 371, delete 357, delete-sign 353 (scope onMsgDelete), admin 388, servername 603, leave 222. Each patched line still compiles (comment-out of a full statement inside a braced block / `case`; `return false; // …`; `bi.serverName = "" /* … */;`). Set-Content drops the BOM (harmless). |
| C-5 | **VERIFIED** | `Dump()` skips `wire` events and prints their count (`ManagedProcess.cs:445-466`); `WaitFor` and tests are unaffected. |
| C-7 | **VERIFIED** | `wire-diff.ps1:358-360` appends the table to `$GITHUB_STEP_SUMMARY`. |

## 2 · New findings

**No MAJOR.**

### R2-1 · MINOR · Core k storage loop is `async void`: `headerStorage.stopStorage()` does not wait for it
- Where: Core k `Storage/IStorage.cs:81` (`Task.Run(() => threadLoop(token))`) with `:114` `protected virtual async void threadLoop`; stop at `:86-112`; bot call `Node.cs:409`.
- Mechanism: `Task.Run(Action)` completes when the async-void method reaches its first `await` (`:172`), so `stopStorage` returns at once and `shutdown()` closes the RocksDB databases while the loop may still run. If ≥2 header inserts are queued at stop, `insertBlockInternal` fails on the closed DB; after 10 retries the loop throws from an `async void` (`:193`) → unhandled → process crash on stop. New to the bot in PR A because the bot now uses `RocksDBStorage` for headers (legacy used `BlockHeaderStorage`).
- Effect on CI: none (smoke has no seed, no headers; harness kills the bot). Field: rare crash on stop during header sync.
- Fix: record in b1b-port.md §3.2 / be-asks (Core defect, BE-owned); no PR A change. Do not plan on it (D-042).

### R2-2 · MINOR · A-3 evidence misses the line that most likely explains "connected but no header"
- Where: `BotProcess.cs:203-210` counts/collects only lines that contain the text `TIV`.
- Mechanism: Core k logs a header-processing failure as `Exception occurred while processing block header: …` (TransactionInclusion.cs:1006) and progress as `Processed {0} block headers in {1}ms.` (:997). Neither contains `TIV`, nor do the stack-trace lines. A k-port header failure (the A-3 scenario) would therefore produce "header requests N; … no TIV error line" — evidence that points at the network. One concrete trigger to watch: the testnet stub header has `blockChecksum = null` (`TransactionInclusion.cs:154`, bot `tiv.start(0, null, true)`), and the first real header goes through `header.blockChecksum.SequenceEqual(lastBlockHeader.blockChecksum)` (:948). Under C# 14 (net10.0, no LangVersion) this binds to the span overload and returns false (no throw); under the LINQ overload it would throw `ArgumentNullException` on every batch and `blockheight` would never leave 0. The redesign app (net10.0, testnet `tiv.start(0, null, true)`, Spixi `Meta/Node.cs:337-346`) runs the same path, so this is H, not a defect; but if it ever fails, the evidence must show it.
- Fix (harness only): also count lines matching `processing block header|Processed \d+ block headers` and add the first such error line (scrubbed) to the evidence.

### R2-3 · NIT · `Scrub` is quadratic on long tokens and scans every log line
- `BotProcess.cs:235-245`, applied to every line of every `ixian*.log` (`:202`). Measured: a 20,000-char letter or hex run takes ~2.5 s, 200,000 chars > 100 s (lookahead regex and the `::` regex both backtrack). Real bot lines are short, so the INFRA path is not at risk today. Fix: apply `Scrub` only to the ≤5 lines kept, or cap line length before scrubbing, or pass a `matchTimeout`.

### R2-4 · NIT · B-1 comment overclaims "the bot's last log lines"
- `ScenarioRun.cs:95-97`. In redirect mode the bot never reads stdin, so closing it does nothing; dispose waits 5 s and then SIGKILLs (`ManagedProcess.cs:483-488`). The report gets the lines up to the kill, never a stop sequence. Also, in the kill path `finalState` is read right after `Kill()` without a wait, so it can say `running`. Cosmetic; pre-existing 5 s per case.

### R2-5 · NIT · `bot-smoke.ps1` header still states the f6 hello behaviour
- `bot-smoke.ps1:8-9`: "the bot answers hello with 'bye: not ready' until it has a block header". The smoke now runs the ported bot, which accepts hellos at once (A-2). Update the header like `BotProcess.cs`.

### R2-6 · NIT · `Scrub` misses a base58 address with no digit
- The id regex needs a digit and a letter (`BotProcess.cs:243`). A base58 address of ~45 chars has no digit with probability ≈ (49/58)^45 ≈ 5·10⁻⁴. Verified with a digit-free token: it passes unscrubbed. Only reachable on the INFRA path via a `TIV` error line that carries an address. Fix: drop the digit lookahead for tokens ≥ 40 chars in the base58 alphabet.

### R2-7 · NIT · stop-smoke coverage note (no change needed)
- With the unreachable seed, `Node.start` never returns before SIGINT (`NetworkClientManager.start(2)` waits for 2 connections, legacy order). The smoke therefore proves the stop of threads created just after the SIGINT, not of a fully running bot. The harness kills the bot, so a clean stop of a connected bot is never exercised in CI. Worth one line in the handoff for the first hands-on test.

## 3 · Coverage (checked and found correct)

- **Compile (by reading, against Core k):** the new TIE catch ordering; `Settings.cs` `AddOrReplace` (Core `IxiUtils.cs:70`, `using IXICore.Utils` present); `Platform.onWindows/onMono`; `determineHighestNetworkBlockNum`; `PendingInventoryItem.lastRequested` is a public field; `InventoryItemKeepAlive2` ctor/fields; switch-section locals `iika`/`iika2`/`iib` do not clash; `SerialWorkQueue` with Nullable + warnings-as-errors (definite assignment of `item`, nullable `warn`); unit-test project and xUnit v3 calls; `BotProcess` usings for the new code; `ScenarioRun` `HarnessConfig.ArtifactsDir`; SimClient `[ThreadStatic] injecting` + `InjectS2data`.
- **Runtime:** start order and the stub header; D-044 guard value (`getLastBlockHeight` = TIV header, stub 0) and the green path (requests from block 1, stub-first-block branch; parity with the redesign app); SIGINT path on Linux (CancelKeyPress with redirected stdio, `dotnet SpixiBot.dll` in-process PID, `e.Cancel`, exit 0 when no foreground thread is left); `Logging.stop` joins a TIE-safe loop; the stop line is written after `Logging.stop` with Console autoflush; `Node.stop` never throws on the smoke path (IStorage/ActivityStorage stop, UpdateVerify, NetworkClientManager, NetworkServer checked).
- **Unit tests:** every test is deterministic (gates, no sleeps), no timing assert tighter than 2 s for 2,000 non-blocking calls; markers in warnings contain counts only.
- **Wire event + wire-diff:** SimClient emits only for s2data on a saved bot endpoint, not for inject; encrypted → code -1; k and f6 `SpixiMessage.getBytes` and `BotInfo.getBytes` match the H4/H6 rows exactly (`WriteIxiBytes(null)` = one `00`); `BotContact`/`BotChannel` writers identical in f6 and k (no length-class drift); member-built relays carry the k tail on both sides → `same`; annotations hold shapes and counts only (no payload text).
- **CI:** actionlint clean; artifact names upload → download match (`harness-normal-windows-latest`, `harness-legacy-normal-windows-latest`); checkout paths match the csproj import for the ported (`Ixian-Core`) and legacy (`legacy/Ixian-Core`) builds; `core.pin` (CRLF) is trimmed and matches tag v0.9.8k; `CORE_CLIENT_SHA` 097341a is the parent of 1ff5435; self-test marker check unchanged; wire-diff runs after failures (`!cancelled()`), fails on missing/empty inputs; stryker non-blocking.
- **Log hygiene:** new bot lines (queue counts, payment-drop count, paid-group count, stats-screen exception type, header-store error) carry no address, key, IP or message text; new annotations (stop smoke, wire-diff, INFRA evidence) carry counts, shapes and scrubbed text.

**Verdict: CLEAN (0 MAJOR)** — 2 MINOR (R2-1 record as a Core item; R2-2 a cheap harness fix, recommended before push 1 because it protects the push budget), 5 NIT.
