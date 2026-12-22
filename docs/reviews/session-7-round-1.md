# Session 7 · review round 1 — B1b PR A (pre-push, L22)

Readers: three disjoint auditors (A runtime behaviour · B compile-read · C CI + scripts), Opus, read-only.
Brief: `docs/reviews/session-7-brief.md`. Totals: **1 MAJOR · 6 MINOR · 14 NIT**.

## Dispositions (lead; every finding verified against source before fixing)

| ID | Sev | Finding | Verified | Disposition |
|---|---|---|---|---|
| A-1 | MAJOR | `Interrupt()` of the maintenance thread (`Node.cs` performMaintenance `Thread.Sleep`) and the push thread (`PushNotifications.cs` Sleep outside try) → unhandled `ThreadInterruptedException` → process dies on every clean stop (legacy too); Linux stop smoke would be red | yes (lead read both loops; Core k handler only logs, Windows-only) | **fixed**: try/catch(ThreadInterruptedException) around both loops, `running = false` before Interrupt; push inner catches rethrow the interrupt (owner 3 also found the retry loop could spin after stop) |
| A-2 | MINOR | at k the bot accepts hellos once `tiv.start` sets the stub header; "bye: not ready until a header" holds only for legacy | yes (`CoreNetworkProtocol.cs:536-541`, `TransactionInclusion.cs:143-155`) | **fixed** in comments (`BotProcess.cs`); plan H9 + harness.md F4 updated in A9 |
| A-3 | MINOR | D-044 guard cannot tell "testnet down" from "ported TIV gets no header" → would burn pushes on reruns | design gap, accepted | **fixed**: INFRA message carries scrubbed TIV/header/connect evidence from the bot log; classification unchanged |
| A-4 / B-2 | MINOR | `Node.update()` `balances.Values.First()` throws every second for a new wallet (legacy too); balance request and "stalled" check never run | yes | **recorded** (L, §3.2 row); fix in PR B — enabling the stalled check changes behaviour, outside the port |
| A-5 | NIT | legacy keepAlive v1 items requested as keepAlive2, flag set only under the v2 hash; leftovers expire | — | recorded |
| A-6 | NIT | `blockHeaders4`/`pitData2` accepted from any endpoint (legacy) | — | recorded → security batch (roadmap B4–B6) |
| B-1 | MINOR | case report written before process dispose → bot's last log lines missing | yes | **fixed**: report written after dispose |
| B-3 | MINOR | queue drop counts logged before the network stops → undercount | yes | **fixed**: counts logged at the end of `Node.stop`; `Stop()` stays first (D-055) |
| B-4 | NIT | a tx already in activity storage is not re-added to pending | — | recorded (payments stubbed) |
| B-5 | NIT | xUnit1051 warnings (`gate.Wait(TimeSpan)`) | — | recorded (warnings only; test project not warnings-as-errors) |
| B-6 | NIT | two small unit-test gaps (queue name in warning; Dispose timeout) | — | recorded |
| B-7 | NIT | bot lines twice in redirect-mode reports (stdout + log) | — | recorded |
| B-8 | NIT | header store max open DBs `3` unnamed | — | recorded (P5 re-cite pass) |
| C-1 | MINOR | `wire-diff.ps1` can pass vacuously (all code -1, or H4/H6 never observed) | yes (synthetic runs) | **fixed**: fail when a side has no parsed event, when H4 is not observed, when info is on both sides and H6 is not observed (+3 synthetic cases) |
| C-2 | NIT | set comparison can hide a dropped message whose H4 form equals a relayed one | — | accepted plan §4 design (behavioural suite covers it) |
| C-3 | NIT | `Sort-Object -Unique` key collision (32/999 vs 33/-) | yes | **fixed** |
| C-4 | NIT | `break-bot.ps1` header cites legacy lines | — | **fixed** (lead) |
| C-5 | NIT | `wire` hex lines flood case reports/annotations | — | **fixed**: `Dump()` skips them |
| C-6 | NIT | `dotnet-stryker` unpinned | — | recorded (job is non-blocking; pin after the first run shows a working version) |
| C-7 | NIT | wire-diff table only as annotation | — | **fixed**: also `$GITHUB_STEP_SUMMARY` |
| C-8 | NIT | plan says 18 jobs; workflow has 20 (stryker; Linux count) | — | A9 "as built" |
| C-9 | NIT | CRLF working tree vs LF HEAD: check `git diff --stat` before commit | — | in the push commands |

Owner 3 deviation accepted: `MACCATALYST` define removed in PR A (Core k `MemoryInfoProvider.cs` imports `Foundation`
under it); BouncyCastle 2.6.2 → 2.7.0 (Core k's own pin). Owner 2 additions accepted: `decodeInventoryItem` null
guard; legacy keepAlive v1 path kept beside keepAlive2.

---

## Auditor reports (verbatim)


# Session 7 · B1b PR A · review round 1 · Auditor A (runtime behaviour)

Read-only. Sources: working tree of `Spixi-bot` (diff vs HEAD `77c53f2`, `--ignore-cr-at-eol`), Core k = `Ixian-Core` @ `1ff5435`,
Core f6 via `git show f6fb55b:`, redesign app for k-era patterns. Nothing built or run (D-019).

## Findings

### A-1 · MAJOR · The SIGINT stop crashes the bot: the Linux stop smoke will be red on push 1
- **Where:** `SpixiBot/Network/PushNotifications.cs:96` (`Thread.Sleep(Config.pushNotificationInterval)` outside any try) together with `:47` (`pushNotificationThread.Interrupt()`); also `SpixiBot/Meta/Node.cs:463-475` (`performMaintenance`: `Thread.Sleep(1000)` with no try) together with `Node.cs:421-425` (`maintenanceThread.Interrupt(); Join()`). The stop path reaches them through `Program.cs:305` → `Node.stop` → `Node.cs:405` (`Node.pushNotifications.stop()`), then `:423`.
- **Mechanism:** after SIGINT, `Program.onStop` → `Node.stop`. Right after the s2data queue stop, `PushNotifications.stop()` interrupts its thread. That thread spends its life in `Thread.Sleep(30 min)` (`Config.cs:55`, `pushNotificationInterval = 30*60*1000`) at `:96`, which is outside both try blocks (`:59-94`), so `ThreadInterruptedException` is unhandled. An unhandled exception on any thread (background or not) ends a .NET process. The maintenance thread has the same defect (`Thread.Sleep(1000)` with no handler, and `Node.running` is never set to false, so the loop never ends by itself). Core k's own handler only logs (`Utils/ConsoleHelpers.cs:32-41`, and it is installed only on Windows, `:47-50`); it does not keep the process alive.
- **Effect:** on Linux the process dies by SIGABRT (exit 134) with "Unhandled exception. System.Threading.ThreadInterruptedException" on stderr; `Spixi Bot stopped.` (`Program.cs:315`) is never printed. `bot-smoke.ps1 -StopWithSigint` requires exit 0 and the line (`bot-smoke.ps1:151`) → `port-build (ubuntu-latest)` red. D-054's diagnosis (only the `noStart` flag) is incomplete: the line could not print even with A6's local.
- **Evidence it is real, not new:** legacy has the same code (`git diff` shows no change in either loop besides the `using`); the legacy bot was never stopped gracefully in CI (harness kills it, `ManagedProcess.cs:449-470`; the legacy smoke had no stop step). Core k code that is interrupted catches it: `Transaction/TransactionInclusion.cs:189`, `Presence/PresenceList.cs:616,626`, `Network/NetworkServer.cs:243,263`, `Meta/UpdateVerify.cs:122,141`, `Network/NetworkQueue.cs:419,430`.
- **Fix:** (owner 3) in `pushNotificationLoop` wrap the whole `while` in `try { … } catch (ThreadInterruptedException) { }` (as Core `TransactionInclusion.cs:163-194`); (owner 1) the same in `performMaintenance`, and set `running = false` in `Node.stop` before `maintenanceThread.Interrupt()`. Add a row to `b1b-port.md` §3.2 (legacy crashed on every clean stop; now fixed, visible: exit code 0). Note: the D-054 row should cite this second cause.

### A-2 · MINOR · At Core k the bot accepts client hellos before it has any block header; D-044's premise and the harness comments are wrong for the ported bot
- **Where:** `tests/Harness/BotProcess.cs:23-24, 81-83, 113-117` ("the bot answers every client hello with 'bye: not ready' until it has a last block … Core k CoreNetworkProtocol.cs:534-541, unchanged"); `b1b-port.md` H9 ("none new"); `harness.md` F4.
- **Mechanism:** the readiness check is only `IxianHandler.getLastBlock() == null` (k `Network/CoreNetworkProtocol.cs:536-541`). The ported `Node.getLastBlock()` returns `tiv.getLastBlockHeader()` (`Node.cs:566-569`), and k `tiv.start` sets a stub header `{blockNum = start height}` **synchronously** when the store is empty (k `Transaction/TransactionInclusion.cs:143-155`). `tiv.start` now runs before `NetworkServer.beginNetworkOperations()` (`Node.cs:315-333`). So from the first accepted socket on, `getLastBlock()` is non-null and every hello is answered with helloData (block 0, empty checksum, version 0), with or without a seed. D-044 measured the opposite on f6 (12 refusals in 30 s, run 36847424722).
- **Effect on CI:** none for pass/fail — the guard reads the API `blockheight` (k `GenericAPIServer.cs:430, 1557-1563` → `Node.getLastBlockHeight`, `Node.cs:483-490`), which stays 0 with the stub at height 0 (testnet start 0, `Node.cs:318-329`), so `seed-none` still yields `INFRA-TESTNET-UNREACHABLE` and `normal` still waits for a real header. Effect in the field / first test: an isolated bot (seed down) now serves members. The record is wrong in three places.
- **Fix:** correct the comments and H9 ("k: hello accepted at once; the harness guard reads `blockheight`, not hello"); add a §3.2 row (L). No code change needed in PR A.

### A-3 · MINOR · The D-044 guard cannot tell "testnet down" from "the ported TIV gets no header"; a k port defect would be reported as INFRA, "rerun the job"
- **Where:** `BotProcess.cs:122-167`, `harness.yml` "Run scenarios" step (INFRA annotation first).
- **Mechanism:** the header path is new at k and never ran in this repo: k TIV asks with `getBlockHeaders4` (code 49, payload from/count/filter/**verificationMode**, k `TransactionInclusion.cs:1015-1043`); f6 sent `getRelevantBlockTransactions` (also 49, different payload). The answer `blockHeaders4` goes through the bot's handler (`NetworkProtocol.cs:231-249`) into `receivedBlockHeaders3` with a stub whose checksum is null and verification `Minimal`. If any of this fails on testnet (old DLT payload, verification reject, handler bug), `blockheight` stays 0, `sawZero` is true, and all 14 `normal` cases fail with the infra marker and the annotation "testnet unreachable (INFRA, not a bot failure) - rerun the job". That is a mis-diagnosis that costs pushes from the budget of 4 (D-056).
- **Fix:** before throwing `HarnessInfraException`, scan the bot log (`LogTail`) for TIV evidence and put it in the message: count of "Requesting block headers" lines (k `TransactionInclusion.cs:1017`), any "TIV:" error lines, and whether any outgoing connection reached hello. Label "infra" only when no seed connection was made; otherwise "bot: no header although connected". Cheap, harness-only (owner 4).

### A-4 · NIT · `Node.update()` throws every second for a new wallet (pre-existing, kept)
- **Where:** `Node.cs:370` (`IxianHandler.balances.Values.First()`), `Node.cs:142-166` (new-wallet branch never fills `balances`; only the existing-wallet branch does, `:197-201`).
- **Mechanism:** k `balances` is filled nowhere else in Core except `GenericAPIServer.cs:1697`; `addWallet` does not (`IxianNode.cs:357-372`). Every harness/smoke bot is a new wallet, so `mainLoop` logs "Exception occured in mainLoop: System.InvalidOperationException …" once a second (`Program.cs:286-289`), and `getBalance2`/`fetchSectorNodes` and the `stalled` check never run. Legacy identical (`List.First()` on an empty list). No address in the text.
- **Fix:** PR B (P-item): fill `balances` in the new-wallet branch too, or `FirstOrDefault` + return. Record as pre-existing in §3.2 so a reader of the CI log does not chase it.

### A-5 · NIT · Legacy `keepAlive` (type 1) items are requested as keepAlive2 but never flagged processed
- **Where:** `NetworkProtocol.cs:453-465` (new conversion) vs `:383-389` (flag only under the keepAlive2 hash).
- **Mechanism:** the v1 pending item stays under its own hash in `pendingInventory[keepAlive]`; k's client cache returns `false` for keepAlive requests (`Inventory/InventoryCacheClient.cs:30-31`), so it expires after `maxRetries = 2` (`InventoryCache.cs:154`). Bounded; only old nodes send v1. No runtime harm.
- **Fix:** none needed; optionally `InventoryCache.Instance.processInventoryItem(pii)` after the request for the v1 case. Comment it.

### A-6 · NIT · `blockHeaders4` and `pitData2` are accepted from any endpoint, members included (pre-existing)
- **Where:** `NetworkProtocol.cs:231-261`. The redesign checks the presence type and the `from` height (redesign `NetworkProtocol.cs:346-358`, `:227-233`).
- **Mechanism:** a connected member can feed headers to the bot's TIV (Minimal verification) and so move `blockheight` and `status`. Legacy accepted `compactBlockHeaders1` the same way. Out of PR A scope (no behaviour change), but the redesign's guard is a one-line port.
- **Fix:** roadmap security batch (B4/B6), or port the redesign check in PR B.

## Checked and found correct (coverage for the next round)

- **Start order (Linux + Windows):** `Node.start` → ActivityStorage (k ctor, min disk 50 MB) → API → `PresenceList.init` → `NetworkQueue.start` → s2data queue created → `headerStorage.prepareStorage(false)` → `tiv.start` (empty store → stop/delete/prepare + stub, k `TransactionInclusion.cs:143-155`) → network server → client manager → `InventoryCache.init` → keepalive → maintenance → push. TIV started before the network (H9 fixed; `InventoryCacheClient.handleBlock` → `requestNewBlockHeaders` dereferences `lastBlockHeader!`, k `:1086`). `InventoryCache.init` after the client manager is legacy order; the window before a peer's inventory2 arrives is a TCP connect + hello, and the handler catches per message — not a risk.
- **D-044 guard value:** `blockheight` = `Node.getLastBlockHeight` = stub `blockNum` 0 until a real header (testnet start 0, both wallet branches, `Node.cs:315-330`). `seed-none` still marks every case (no other header source: `-n` replaces `seedTestNetNodes`, `Config.cs:340-346`; fresh data dir).
- **Hello at k:** acceptance path `processHelloMessageV6` → `sendHelloMessageV6` unchanged except the stub effect (A-2); whitelist, testnet flag, client limits unchanged.
- **s2data path:** k `readProtocolMessage` drops non-hello codes without presence (same in f6), then s2data → `IxianHandler.parseProtocolMessage` → `Node.parseProtocolMessage` → `TryEnqueue`; other codes → `ProtocolMessage.parseProtocolMessage` as before. Per-endpoint parse loop is sequential, so one member's s2data keep their order in the FIFO; `HistoryCursor` C-step assumption holds (single worker, sends go to the same endpoint queue).
- **SerialWorkQueue runtime:** never blocks the caller; Pulse on 0→1 with a single waiter is correct; completion counted under the lock; worker is background; `Stop` from the worker does not self-join; warn texts carry counts/type names only and contain no `{` (safe as a `Logging.warn` format string).
- **Stop order (D-055):** queue stopped right after `requestShutdown`, with a 5 s join; then UpdateVerify, push (A-1), TIV + header store, keepalive, API (listener stop → `GetContext` throws → loop returns), maintenance (A-1), activity store, NetworkQueue, client manager, server. After the A-1 fix the remaining foreground threads (main loop, Core threads) all end on their stop calls; Main returns → exit 0 (H until the smoke runs). D-054 local `started` in `Program.onStop` is correct.
- **SIGINT on Linux with redirected stdio:** `Console.CancelKeyPress` is raised (PosixSignalRegistration), `e.Cancel = true`, handler only `requestShutdown` (k `IxianNode.cs:286-289`); `dotnet SpixiBot.dll` runs in-process, so `kill -INT $proc.Id` hits the bot.
- **Linux start (L1–L3):** `checkVCRedist` only on Windows; `Console.Clear` and the stats screen skipped when redirected; `Program.mainLoop` reads keys only when stdin is not redirected (harness redirects stdin; smoke stdin is not a TTY); `Settings.saveSettings` no longer re-enters (`Settings.cs:111`). `Console.Title` setter at `IxianHandler.init(…, true)` (k `IxianNode.cs:152-155`): .NET's Unix setter returns when output is redirected (H, first proof = smoke). Colour calls are no-ops when redirected.
- **Payment stub:** `payment` action logs a count and drops; priced posts still go to `pendingMessages` + `getPayment` (onChat unchanged); `logPaidGroupWarning` counts only.
- **C1/C7/C11:** `addIncomingTransaction` filters to own addresses, inserts activity once; `transactionVerified` → `updateStatus(Final, tx.applied)`; other callbacks no-op. No log line with an address added.
- **keepAlive2 (C19), H19 null guards:** `setProcessedFlag(keepAlive2, getHash(lastSeen, address, device))` matches k `InventoryItemKeepAlive2.getHash`; `item == null` and `pii == null` skip; own presence announced as keepAlive2.
- **`blockHeaders4` handler:** payload parse identical to the redesign's `handleBlockHeaders4` (from, count, filter, headers → `receivedBlockHeaders3`).
- **BotInfo (C20):** k ctor + `bi.serverName = …` after; `getBytes` writes `randomId` (null → varint 0) + `hide=false` (H6 as listed).
- **Self-tests on Linux:** all 10 bot needles and the `delete-sign` scope occur exactly once in the new files (`StreamProcessor.cs`, `Messages.cs` unchanged except CRLF); `delete-sign` scope `onMsgDelete` (`:332`) → next `public static` (`:361`) contains the needle once (`:353`). `servername` inline break now hits `bi.serverName = "" /*…*/;` (compiles, same effect). `seed-none` see above. `unknown`: FailFast on Linux prints its message to stderr and exits 134; `patchFired` matches the stderr text (exit-code branch is Windows-only; text branch suffices — H as in plan). `leave` store case: stack overflow on Linux → stderr "Stack overflow." + exit 134 → `stackOverflow=true` (`ManagedProcess.cs:275-276`; H, M4).
- **Harness Linux redirect mode:** bot stdin/stdout/stderr redirected + `ixian.log` tail with a final read after exit; dispose closes stdin, waits 5 s, kills; no synthetic `crashed` after dispose.
- **SimClient `wire` event:** emitted only for s2data from a saved bot endpoint and not during `InjectS2data` (thread-static flag, synchronous inject); parse errors are caught inside `Emit`, so no `error` event that would break `Healthy()`.
- **No new log line with address/key/IP/message text** in the bot: new lines are the queue stop counts, the queue warnings, the payment-drop count, the paid-group count, the stats-screen exception type, "Cannot prepare the block header storage."


# Session 7 · B1b PR A · round 1 · auditor B (compile-read)

Read-only audit, no compiler: every changed or new C# file was read in full and checked by hand against Core k
(`$HOME/mnt/Ixian-Core`, HEAD `1ff5435ab89d…`, = core.pin). Core `file:line` below are at that SHA.
Also checked: the unchanged bot files (APIServer.cs, Messages.cs, QuotaManager.cs, PushNotifications.cs, the rest of
StreamProcessor.cs and NetworkProtocol.cs) against k; csproj/sln; package set vs Core k's external namespaces;
SerialWorkQueue logic; and how well each unit test resists mutation.

## Verdict

**No MAJOR found.** Nothing I can find will stop the bot, SpixiBot.Common, the unit tests, SimClient or Harness
from compiling against Core k. Findings: 0 MAJOR, 3 MINOR, 5 NIT. None blocks push 1. B-1 to B-3 are worth fixing
or recording before CI runs.

## Findings

### B-1 · MINOR · tests/Harness/ScenarioRun.cs:73 (`SafeReport` first in `DisposeAsync`) vs ManagedProcess.cs:163-168, BotProcess.cs:20-22
**Mechanism.** The new redirect+log mode and `StopTailAsync` do a "last read" of `ixian.log` after the process
exits, so that "the case report holds the bot's whole log" (BotProcess doc, ManagedProcess doc). But
`ScenarioRun.DisposeAsync` calls `SafeReport(!passed)` **before** it disposes members and processes. Lines that the
tail adds during dispose (the bot's shutdown lines, plus up to 200 ms of lines from before the stop) are
therefore never written to the report or to the artifacts.
**Evidence.** ScenarioRun.cs: `SafeReport(!passed);` comes first, then the member loop, then `SafeWriteWire()`, then
`p.DisposeAsync()`. ManagedProcess.cs `StopTailAsync` runs only inside `DisposeAsync`.
**Fix.** Do one of these: (a) report after the processes are disposed; or (b) keep the report where it is and fix
the doc claim to "the log up to the report". Option (a) also puts the bot's stop sequence into failure reports.

### B-2 · MINOR · SpixiBot/Meta/Node.cs:370 (legacy defect still present; affects the harness log on the ported bot)
**Mechanism.** The harness always starts the bot with a **new** wallet (`--walletPassword`, BotProcess.cs:56).
`IxianHandler.balances` is filled only on the **existing-wallet** path (Node.cs:196-201). With a new wallet,
`IxianHandler.balances.Values.First()` throws `InvalidOperationException` on every `Node.update()` call, which is
once per second (Program.cs:281). `mainLoop` catches it and logs `"Exception occured in mainLoop: " + e` (full stack)
every second. As a result, `getBalance2`/`fetchSectorNodes` (:374-375) and the stalled check (:378-385) never run.
**Evidence.** Core k `Meta/IxianNode.cs:120` (empty `Dictionary`). Only `API/GenericAPIServer.cs:1697` adds to it. The
legacy bot did the same (`List.First()`, HEAD Node.cs:323, f6 `IxianNode.cs:90`). This is not a regression, so it
is not a compile issue. But it adds one stack trace per second to every ported-bot artifact. It also hides the C12
"stalled" behaviour, which §3.1 lists as L.
**Fix (PR B, or PR A if cheap).** Fill `balances` after `generateWallet` too (move the loop after
`IxianHandler.addWallet`, :255), or use `FirstOrDefault` with a null guard. Record it in b1b-port.md §3.2 if it stays.

### B-3 · MINOR · SpixiBot/Meta/Node.cs:396-401 (stop counts are logged too early)
**Mechanism.** The queue is stopped first (D-055), and its counts are logged at once. The network stays up until
`NetworkServer.stopNetworkOperations()` (:437). s2data that arrives in that window is still sent to `TryEnqueue`
(the field is not nulled) and counted in `DroppedAfterStop`, but the one log line has already been written. The
logged "dropped at stop" therefore understates the real count. The contract says the counts are "logged once at
stop".
**Fix.** Move the `Logging.info` line to the end of `Node.stop` (after `NetworkServer.stopNetworkOperations`). Keep
the `Stop(5s)` call where it is.

### B-4 · NIT · SpixiBot/Meta/Node.cs:537-541 (`addIncomingTransaction` skips known activity)
If the activity already exists (for example after a restart with an unconfirmed incoming payment),
`PendingTransactions.addIncomingTransaction` is never called. TIV then never verifies the transaction, and the
activity stays Pending. Payments are stubbed (A3), so nothing is visible today. Record it for the payments batch.

### B-5 · NIT · tests/SpixiBot.Common.Tests/SerialWorkQueueTests.cs:71,155,193,225,260 (xUnit analyzer)
`gate.Wait(TimeSpan)` is called inside test lambdas while an overload that takes a `CancellationToken` exists, so
xUnit1051 (a warning) is likely. The test project does not treat warnings as errors, so it still builds. Line 22
already uses `TestContext.Current.CancellationToken`. Use it at these lines too, or leave them.

### B-6 · NIT · unit-test mutation gaps (see the table below)
- The text of the handler-failure warning is checked only for the exception type name. Dropping `{name}` from it
  (SerialWorkQueue.cs:197) survives.
- `DisposeTimeout` (SerialWorkQueue.cs:43) is not observable: changing 1 s to 0 survives, because the thread still
  ends and `DisposeEndsTheWorkerThread` joins it separately. This is an equivalent mutant in practice.
- `TryEnqueue`'s `Monitor.Pulse` condition `queue.Count == 1` → `== 2`: `DisposeEndsTheWorkerThread` catches it
  (one item, no pulse, `ran` times out). The FIFO test alone would catch it only sometimes.

### B-7 · NIT · redirect+log mode records each bot line twice
During start-up the bot writes to both the console and `ixian.log`, so in redirect mode the report shows most bot
lines twice (`stdout` and `log`). `WaitFor` still matches the first one, and no test counts bot lines (the only
bot-line waits are BotProcess.cs:94 and :103). Cosmetic only.

### B-8 · NIT · SpixiBot/Meta/Node.cs:30-31, 110-121 comment accuracy
The comments are correct. One remark: `RocksDBStorage(..., maxOpenDatabases: 3, maxBlocksPerDatabase: 1000)` sets
`closeRedactedWindow = true`, because `getRedactedWindowSize(v0) >= 3000` (Core k Storage/RocksDBStorage.cs:1190-1197).
That is harmless for a header store, but the number 3 is unexplained. Name it like `minRequiredDiskSpace`, or add a
comment.

## SerialWorkQueue logic (SpixiBot.Common/SerialWorkQueue.cs) — correct
- One lock guards the queue and `addingCompleted`. `TryEnqueue` checks completed or full and enqueues under that
  lock, so no item is accepted after `CompleteAdding`, and the counts are exact.
- The worker waits only while `Count == 0 && !completed`, inside a `while` loop (safe against spurious wake-ups).
  `Pulse` on the 0→1 transition is enough because there is a single waiter. A pulse sent while the worker is busy
  is not needed, because the worker checks the queue again before it waits.
- `CompleteAdding` adds `queue.Count` to `DroppedAfterStop`, clears the queue, and calls `PulseAll`, all under the
  lock. Calling it again changes nothing. The worker returns on `addingCompleted` before it dequeues, so the item
  that is running finishes and no other item runs (this matches the contract).
- `Stop` from the worker thread returns false with no self-join, so there is no deadlock. `Join(timeout)`
  otherwise. Calling it again returns true and counts nothing.
- The handler and `warn` run outside the lock. Exceptions from `warn` are swallowed (`safeWarn`). A handler
  exception is counted and passed on as the type name only (D-012). The full-queue warning is rate-limited to the
  1st, then every 1,000th drop, and carries counts and capacity only.
- Thread: `IsBackground = true`, `Name = name`. All fields are assigned before `Start()`.
- Warnings-as-errors and Nullable: no nullable warning (`Action<string>? warn` is null-checked; `T item` is
  definitely assigned; every non-nullable field is set in the constructor). `ArgumentOutOfRangeException.ThrowIfNegativeOrZero`
  (.NET 8+) is fine. No obsolete API is used. The doc-comment crefs (`TryEnqueue`, `Stop`, `Dispose`, `Queue{T}`,
  `Monitor`, `HandlerFailures`, `CompleteAdding`, `DroppedAfterStop`) all resolve, and the XML is well-formed. No
  default-on CA rule applies (CA2264 does not fire: `name` and `handler` are reference types).
- Node use: the field is read once into a local (Node.cs:585) and created before
  `NetworkServer.beginNetworkOperations()` (:299 vs :333). When it is null, the code falls back to the synchronous
  call. The tuple type argument `(ProtocolMessageCode, byte[], RemoteEndpoint)` is made of public types.

## Unit tests — would each fail if its behaviour broke?
| Test | Mutation it catches | Mutation it misses |
|---|---|---|
| RunsItemsInFifoOrderOnOneNamedBackgroundThread | a second worker, a wrong order, `IsBackground=false`, a wrong name, a lost pulse (usually) | `Pulse` condition `==1`→`==2` (racy; B-6) |
| FullQueueDropsTheNewItemWithoutBlockingAndWarnsRateLimited | `<`→`<=` capacity, a blocking enqueue, warn cadence (500/2000/≠0 all change the count of 3), item text in the warning, `Count` | — |
| ThrowingHandlerIsCountedAndTheWorkerGoesOn | a missing catch, a missing count, message text in the warning | `{name}` dropped from the failure warning (B-6) |
| ThrowingWarnSinkDoesNotThrowIntoTheCallerOrStopTheWorker | `safeWarn` catch removed (the throw reaches the caller or ends the worker) | — |
| CompleteAddingDropsAndCountsTheRestAndEndsTheThread | the rest not counted or not cleared, the worker drains after completion, the post-completion enqueue not counted | — |
| StopWhileTheHandlerRunsTimesOutThenEndsAndIsSafeToRepeat | `Join`→`true`, no `CompleteAdding` in Stop, double counting on a repeat | — |
| StopFromInsideTheHandlerReturnsFalseWithoutDeadlock | self-join check removed or inverted | — |
| DisposeEndsTheWorkerThread | `PulseAll` removed (the idle worker never wakes) | the `DisposeTimeout` value (B-6) |
| ConstructorRejectsBadArguments | each guard | — |
| ConcurrentProducersLoseNothingBelowCapacity | lost items, false drops | lock removal is nondeterministic (Stryker does not remove locks) |

The tests compile against xUnit v3 3.2.2: `TestContext.Current.CancellationToken`;
`ManualResetEventSlim.Wait(TimeSpan, CancellationToken)`; `Assert.Throws<T>(Func<object?>)` is picked for
`() => new …` (the `Func<Task>` overload does not apply); `Assert.Contains/DoesNotContain(IEnumerable<T>, Predicate<T>)`;
`Assert.Contains(string, string, StringComparison)`; `Assert.False(bool?)`; `Assert.Single` returns `Thread`;
`w => throw …` is a valid `Action<string>`.

## Checked and found correct (compile, against Core k)

**Node.cs.** Every abstract member of `IxianNode` k (`Meta/IxianNode.cs:59-73`) is overridden with a matching
signature. The k bodies use `?` annotations, which are oblivious in the bot (Nullable is off) and only warn with
CS8632. The `getWallet`/`getWalletBalance` overrides are removed (virtual at :85-99). `addTransaction` has 5
parameters (:65). The ctors match: `RocksDBStorage(string, ulong, ulong, int, RocksDBOptimizations, long)`
(Storage/RocksDBStorage.cs:1190; namespace `IXICore.Storage`, imported); `TransactionInclusion(IStorage, callbacks,
TIVBlockVerificationMode)` (:123; the class is internal, which is fine in the same assembly);
`ActivityStorage(string, ulong, ulong, RocksDBOptimizations, long)` (Activity/ActivityStorage.cs:958). Also checked:
`tiv.start(ulong, byte[]?, bool)` (:130); `getLastBlockHeader()` (:1071); `IStorage.prepareStorage/stopStorage/getBlock`
(Storage/IStorage.cs:64,86,304); `PendingTransactions.addIncomingTransaction/addOutgoingTransaction` (:45,58);
`IxianHandler.addTransactionToActivityStorage(IActivityStorage, Transaction, …)` (:486);
`IActivityStorage.getActivityById/updateStatus` (IActivityStorage.cs); `NetworkClientManager.sendToClient(Address, code, byte[])`
(:104); `broadcastProtocolMessage(char[], …, RemoteEndpoint? = null)` with a collection expression (:599);
`fetchSectorNodes` (:1239); `requestShutdown` (:286); `balances[addr] =` and `.Values.First()`;
`InventoryCacheClient(TransactionInclusion)` (:23); `RelaySectors.init(int, byte[])`; `PresenceList.init` (new
optional arg); `NetworkClientManagerStatic(int, …)`; `UpdateVerify.init/start/stop`; `WalletStorage` members;
`ConsoleHelpers` (internal, same assembly); `Block.maxVersion`; `ConsensusConfig.minBlockSignerPowDifficulty`.
Constant `8 << 20` and `32 << 20` convert to `ulong`. The prune flag is the same as legacy (f6 `start(path,0,null,compacted:false)`
→ prune defaults to true, f6 TransactionInclusion.cs:92).

**SpixiBotTransactionInclusionCallbacks.cs.** It implements all 6 members of `TransactionInclusionCallbacks`
(TransactionInclusion.cs:69-77). `updateStatus(byte[], ActivityStatus.Final, ulong)` exists (Activity.cs:59, enum
has `Final`).

**NetworkProtocol.cs.** Checked against k: `InventoryItemKeepAlive2(long, Address, byte[])` and static
`getHash(long, Address, byte[])` (Inventory/InventoryItemKeepAlive.cs:88,134); `InventoryItemKeepAlive.lastSeen/address/deviceId`
(:22-24); `InventoryItemTypes.keepAlive2 = 5`; `broadcastGetKeepAlives(List<InventoryItemKeepAlive2>, RemoteEndpoint)`
(CoreNetworkProtocol.cs:1007); `InventoryCache.add` → `PendingInventoryItem?` (:184; `processed` has a private
setter and is read-only here); `decodeInventoryItem` → `InventoryItem?` (:343); `processInventoryItem(PendingInventoryItem?)`
(:233, no ambiguity with the 2-argument overload); `RemoteEndpoint.sendData(code, byte[], long=0, prio)` (:745);
`ProtocolMessageCode.blockHeaders4 = 50`; `PresenceList.receiveKeepAlive(…, out Address, out long, out byte[], out char, RemoteEndpoint?)`
(:639); `balances.TryGetValue(Address, out Balance)`. Unchanged lines also hold at k: `processHelloMessageV6`,
`sendBye` (5 args), `ProtocolByeCode.bye/expectingMaster`, `NetworkClient.myAddress`, `getConnectedClients(bool)`,
`getMyAddress()`, `forceSendKeepAlive`, `curNodePresence`, `PresenceAddress.lastSeenTime/device/address/type`,
`subscribeToEvents`, `getPresenceByAddress`, `getByteChunks`, `updateFromBytes(byte[], IxiNumber)` (int→IxiNumber
implicit), `receivedBlockHeaders3`, `receivedPIT2`, `processBye`, `processGetKeepAlives`, `Transaction(byte[], bool, bool)`,
`increaseReceivedCount(byte[], Address)`, `maximumKeepAlivesPerChunk`, `maxInventoryItems`,
`sha3_512sqTrunc(byte[], …defaults)`, `InventoryItemBlock(byte[], ulong)`, `RelaySectors.Instance.addRelayNode/getSectorNodes`,
`Peer(string, Address, long, long, long, int)`, `PeerStorage.addPeerToPeerList`, `Address.sectorPrefix`,
`setClientsToConnectTo(List<Peer>)`, `Rejected/RejectedCode` (`IXICore.Network.Messages`), `PendingTransactions.remove(byte[])`
(:101), `Crypto.hashToString`, `IxiNumber(System.Numerics.BigInteger)` (Core's own `BigInteger` is in `IXICore.CryptoKey`,
which is not imported, so there is no ambiguity).

**StreamProcessor.cs.** The `BotInfo` k ctor `(short, byte[]?, bool, string, IxiNumber, long, bool, int, int, bool, long)`
(Streaming/Bot/BotInfo.cs:33) matches the call: `0`→short constant, int→long. `serverName` is a public field (:21).
Removing the payment section leaves no dangling switch-scope locals (`sm` is declared in the other sections it is
used in). `System.Threading.Interlocked` is fully qualified. In `logPaidGroupWarning`: `groups` is a
`Dictionary<string, BotGroup>`, and `messageCost` is an `IxiNumber` compared with `>` against an int (implicit).
Unchanged parts hold: StreamMessage, SpixiMessage, SpixiBotAction, BotUsers, BotGroups, BotChannels, ReactionMessage
(`IXICore`, Streaming/Models), StreamTransactionRequest (internal), and both `NetworkServer.forwardMessage` overloads
(:385,431). `new Dictionary<Address, BotContact>(OrderedDictionary<,>, AddressComparer)` binds to the `IDictionary<,>`
overload (better conversion than `IEnumerable<KVP>`), so there is no ambiguity.

**Unchanged bot files.** APIServer.cs (`GenericAPIServer.start(4 args)` :151; `processRequest` protected virtual :637;
`sendResponse(HttpListenerResponse, JsonResponse)` :743; `JsonError.code/message`; `RPCErrorCode.RPC_INVALID_PARAMETER`;
`IxiNumber(string)`; `Address(string)`; BouncyCastle `Base64`; `foreach` over `OrderedDictionary` gives KVP);
Messages.cs; QuotaManager.cs (`AddressComparer` in `IXICore.Utils`); PushNotifications.cs (`Address.SequenceEqual(Address)`
instance method, Address.cs:367; `connectedClients` is a `List`); Config.cs (the `walletNotify` case is removed
cleanly; `NetworkUtils.seedNodes/seedTestNetNodes`); Settings.cs (`AddOrReplace` extension, IxiUtils.cs:70);
StatsConsoleScreen.cs (`isConnectable`, `isRunning`, `getTotalPresences`, `UpdateVerify.ready/error/serverVersion`,
`IxianHandler.publicPort/getFullPublicAddress`); Program.cs (`requestShutdown`, `Logging.start/setOptions`,
`ConsoleHelpers.prepareWindowsConsole`, `Platform.onMono/onWindows`). The `Node`/`Program`/`Messages` names resolve to
the bot types. No new k type collides with a bot type or with a BCL type in the imported namespaces (I diffed the
type inventories f6→k: the 38 new types are mostly in `IXICore.Storage`/`Streaming`/`Utils`; none is named like a
bot type or a BCL type the bot uses). `IXICore.SpixiBot` vs the global `SpixiBot`/`SpixiBot.Common` namespaces do not
clash. There is no `field`/`extension` identifier (C# 14 contextual keywords) in the bot or the tests.

**Shared-project import and defines.** The bot defines `WINDOWS`/`LINUX`, which SimClient and Core UnitTests never
define. The only Core code under those symbols is `Utils/MemoryInfoProvider.cs:41-100`. I read both branches: they
compile (P/Invoke `GlobalMemoryStatusEx`, `/proc/meminfo` parse). Removing `MACCATALYST` is correct (its branch needs
`Foundation`). There is no `#nullable` in Core, and there is no unconstrained `T?`, so Nullable-off in the bot is
warnings only. `ImplicitUsings` is off in both, like SimClient.

**Packages vs Core k external namespaces.** These are the only ones: `Org.BouncyCastle.*` (incl. `Crypto.Kems`) →
BouncyCastle.Cryptography 2.7.0; `Mono.Nat` → 3.0.4; `RocksDbSharp` → RocksDB 10.4.2.64152; `Newtonsoft.Json` →
13.0.4. `Base58Check` and `Force.Crc32` are in the source. `Android`/`Foundation`/MSTest exist only under
`#if`/UnitTests. These match Core UnitTests @1ff5435 and SimClient.

**csproj/sln.** SpixiBot.Common.csproj: net10.0, Nullable, warnings as errors, ImplicitUsings off, no packages
(so no NuGet-audit warnings can turn into errors). The test csproj matches the Harness package versions and is an
Exe. `ProjectReference` paths are correct. The sln entries are well-formed (SDK C# type GUID, 4 config rows each).
The bot glob does not pick up `SpixiBot.Common/` or `tests/` (they are siblings). CI builds the csproj directly with
`-p:SolutionDir`. The Core import `..\..\Ixian-Core` matches the checkout layout (harness.yml:44,63).

**SimClient.** WireEvent.cs uses `StreamMessage`, `StreamMessageEncryptionCode` (`IXICore`, MessageCrypto.cs:20),
`SpixiMessageCode`, `BinaryPrimitives`, `AsSpan`, `Convert.ToHexString`, and `Events.Emit/Error` (Events.cs:18,36).
Frame offsets match k `SpixiMessage.getBytes` (int32 type, int32 length) and `SpixiBotAction.getBytes` (int16,
int32). The bounds checks keep the reads at :49-50 in range. SimNode: `[ThreadStatic] injecting`, `IsBotEndpoint`;
Program.cs `simNode` is typed `SimNode?`, so `InjectS2data` is reachable.

**Harness.** The ManagedProcess ctor overloads are unambiguous (5-arg own-console vs 6-arg redirect, with the named
`redirect:`). The readonly `tailTask`/`ownConsole` are assigned only in ctors. `catch … when (e is IOException or
UnauthorizedAccessException)` is valid. ScenarioRun has `Regex` and `System.Text.StringBuilder`, and
`OutputLine.Ev/Stream/Text` and `Snapshot()` exist. BotProcess calls the new `StartRedirectedWithLog`.

**Logging (no secrets).** The new log lines carry counts and type names only: Node.cs:399, StreamProcessor.cs:52 and
:481, StatsConsoleScreen.cs:107, and the SerialWorkQueue warnings.


# Session 7 · B1b PR A · review round 1 · auditor C (CI + scripts)

Scope: `.github/workflows/harness.yml`, `tests/smoke/{bot-smoke,wire-diff,break-bot,break-core,annotate}.ps1`, `core.pin`,
markers (`tests/Harness/Markers.cs` + throw sites), wire artifact writer (`tests/Harness/ScenarioRun.cs` WriteWire),
`tests/SimClient/Glue/WireEvent.cs`, csproj paths vs the CI checkout layout. Read-only; nothing in the repo was edited.

Method: read every file in full (HEAD workflow for comparison). Ran in a scratch container with pwsh 7.4.6:
parser check of all four scripts; `actionlint` 1.7.7 on the new `harness.yml`; `break-bot.ps1` for all 10 breaks against
copies of the NEW `StreamProcessor.cs`/`Messages.cs` (CRLF as in the working tree AND LF as a Linux CI checkout);
`wire-diff.ps1` against 9 synthetic data sets built from the f6 and k writers; `bot-smoke.ps1 -StopWithSigint` against a
fake `dotnet` (5 stop behaviours).

**Verdict: no MAJOR. 1 MINOR, 8 NIT.** None of them makes CI red or gives a false pass on the PR A tree as it stands.

---

## Findings

### C-1 · MINOR · wire-diff can pass vacuously (no positive control for the expected rows)
- **Where:** `tests/smoke/wire-diff.ps1:281-310, 352-363`
- **Mechanism:** the expected rows (H4, H6) are *allowed*, never *required*. The only vacuity guard is `Events == 0` on a side
  (`:310`). An event with code -1 counts as an event, and a set that is identical to legacy is "same".
- **Evidence (synthetic runs):**
  - every event `code = -1` on both sides (what you get if `WireEvent` marks every message unreadable, e.g. a wrong
    `encryptionType` test or a StreamMessage parse change): **exit 0**, table `unparsed (-1) | same`. The H4 +2 bytes do not
    cross a length class, so no wire change can be seen at all.
  - ported shapes identical to legacy (no `00 00` tail, no randomId/hide), i.e. the "ported" artifact was not made by a
    Core k bot: **exit 0**, every row `same`. Plan §4 says the ported bot is *expected* to differ on every bot-built message.
    Today the script cannot tell that apart from a correct run.
- **Today:** not triggered. Bot-built messages are unencrypted (`StreamProcessor.cs` 10 × `encryptionType = none`), so
  real runs give parsed rows and H4/H6 hits. This is a missing guard, not a live false pass. The script's own header (`:43`)
  says "a broken pipeline must not pass", and the guard covers only one way to break it.
- **Fix:** fail (exit 1, annotation "expected rows not observed") when (a) either side has 0 events with `code >= 0`, or
  (b) no row is `expected: …H4…`, or (c) key `32/1` is on both sides and no row has H6. These are three lines after `:308`.

### C-2 · NIT · set comparison can hide a dropped bot-built message
- **Where:** `wire-diff.ps1:288-299`
- **Mechanism:** take a key where legacy has a bot-built shape `S` (tail `-`) and a raw-relayed shape `S'` (tail `0000`,
  the member's Core k frame), with the same data class and channel. If the ported bot stops sending its own message, `S` is
  still "explained": its H4 image is `S'`, and `S'` is present. Counts are shown but not compared.
- **Impact:** small. The behavioural suite catches a missing message. Per design (plan §4, sets). If you want it, compare
  shape counts per row when both sides ran the same case list, or print a warning when a ported count drops to 0.

### C-3 · NIT · `Sort-Object -Unique` with a numeric key can silently drop a (code, action) group
- **Where:** `wire-diff.ps1:269-271`
- **Mechanism:** `-Unique` deduplicates on the computed sort key `code*1000 + action`. So `32/999` and `33/-` both map to
  32999, and one group vanishes from the table and the verdict.
- **Evidence:** `@("32/999","33/-","0/-") | Sort-Object -Unique {…}` returns `0/-, 33/-`. `32/999` is lost.
- **Impact:** only a garbage action ≥ 999, or a negative action, can collide. Fix: `$keys = @(@($L.Groups.Keys) + @($P.Groups.Keys) | Select-Object -Unique) | Sort-Object {…}`.

### C-4 · NIT · `break-bot.ps1` header cites legacy line numbers and says "legacy bot"
- **Where:** `tests/smoke/break-bot.ps1:3-22` (the lead owns it, contract §1; plan §6.3 puts this in A9)
- **New lines (NEW tree, counted the way the script counts):** relay `StreamProcessor.cs:449`, ack `:107`, info `:464`,
  cursor `Messages.cs:208` (unchanged), reaction `:371`, delete `:357`, delete-sign `:353` (scope `onMsgDelete`, the
  statement occurs 4× in the file and 1× in scope), admin `:388`, servername `:603` (now `bi.serverName = …`), leave `:222`.

### C-5 · NIT · wire hex lines now fill the case report and the failure annotations
- **Where:** `ScenarioRun.cs` Report → `p.Dump()` (all stdout lines, now including every `wire` event); `harness.yml:281-285`.
- **Mechanism:** the `$fails` context lines (`-Context 0,3`) and the `*.FAILED.log` annotation (it keeps the last ≤ 14 KB)
  now contain hex lines from SimClient. Some failure context is pushed out, and every `harness-test.txt` gets bigger.
- **Fix:** skip `Ev == "wire"` lines in `Dump()`. They are already in `wire/*.jsonl`.

### C-6 · NIT · versions are not pinned for the Stryker tool and the SDK
- **Where:** `harness.yml:502-504` (`dotnet tool install dotnet-stryker` without `--version`), all `dotnet-version: '10.0.x'`.
  Contract §9 says "local tool". The workflow uses `--tool-path` instead. It works, but the run cannot be reproduced. The job
  is report-only (D-053), so this does no harm. Add `--version <x>` to pin the tool.

### C-7 · NIT · the wire-diff table is published only as a plain-text annotation
- **Where:** `wire-diff.ps1:343-344`. An annotation does not render markdown, and newlines become `%0A`. Plan §4 asks for the
  table "as a CI annotation and an artifact". The PR must quote it, so also append `$mdText` to `$env:GITHUB_STEP_SUMMARY`
  (the same pattern as `bot-smoke.ps1:185`).

### C-8 · NIT · job count in plan §6.1 does not match
- Plan: "18 jobs (+1 dependency review); 15 on Linux". Workflow: 2 port-build + 14 harness + legacy + wire-diff = 18, plus
  dependency-review, plus **stryker**. That is 20, and 17 on Linux with stryker and dependency-review. Doc only.

### C-9 · NIT · delivery: the working tree is CRLF, HEAD is LF, and the session's git has no `core.autocrlf`
- `git status` (plain) lists ~60 files as modified that have no content change (LICENSE, html, docs …). On Damir's Windows
  git, `core.autocrlf=true` (Git for Windows default) should normalize them. Check `git diff --stat` before the commit: it
  must show only the 23 changed files plus the new ones, or the PR rewrites every file. CI itself is fine with CRLF:
  `break-bot` was tested on CRLF and LF, and `core.pin` (it has CRLF) is read with `.Trim()`.

---

## Residual hypotheses (not findings; each fails loudly, never falsely)
- **H-C1 SIGINT disposition:** the stop smoke assumes SIGINT is not `SIG_IGN` down the chain runner → pwsh → `dotnet`. If it
  is `SIG_IGN`, `CancelKeyPress` may not fire, and the result is "FAIL (no exit within 30 s)". That is red, not a false pass.
- **H-C2 dependency-review on the fork:** it needs the dependency graph enabled on `Rexoflex/Spixi-Bot`. If it is disabled,
  the action errors on the first PR (red). Check Settings → Code security before push 1.
- **H-C3 upstream PR later:** `legacy-normal` checks out `c44651c` from `github.repository`. In an upstream PR to
  `ixian-platform`, the SHA must be reachable there. This is not a PR A concern.

---

## Checked and found correct
**Workflow (`harness.yml`)**
- `actionlint` 1.7.7: 0 issues. Every `run` step has `shell: pwsh` (the same on Windows and Linux). `runner.os` is used in
  step `run`/`env` (allowed contexts). `fromJSON` contains for the break step is correct.
- Matrix: explicit include list, 14 entries (13 Linux + Windows normal). Each variant's filter → scenario → case labels
  matches its markers (checked against every `[InlineData]` and `caseLabel` format). Job/artifact names are unique:
  `port-build-<os>`, `harness-<variant>-<os>`, `harness-legacy-normal-windows-latest`, `wire-diff`, `stryker-report`.
- needs/if: `wire-diff` `needs: [harness, legacy-normal]` + `if: !cancelled()` runs when a self-test is red, when Windows
  normal is red, and when legacy is red. A missing artifact → the download step fails → "Missing input artifact"
  (`failure() && outcome == 'failure'`) annotates → job red. Artifact present but with no wire file → "Check inputs" red.
  Wire files present but empty → `wire-diff.ps1` red (tested). `dependency-review` job-level `if: pull_request` → skipped on push.
- Artifact paths: upload `harness-out` + `harness-test.txt` → root = workspace → download into `wire-in/<side>` gives
  `wire-in/<side>/harness-out/wire/*.jsonl`. With only `harness-out` present, the root moves to `wire-in/<side>/wire/…`.
  Both match `Directory.Name -eq 'wire'` (step and script). Wire file names start with the case label, never `.`, so
  upload-artifact v4's hidden-file exclusion does not apply. Member names are unique per run (no file overwrite).
- Layout: port-build/harness `Spixi-Bot` + `Ixian-Core` (core.pin) → `SpixiBot/SpixiBot.csproj` `..\..\Ixian-Core\IXICore.projitems`
  and `$(SolutionDir)\..\Ixian-Core\html` resolve. `SpixiBot.Common` ProjectReference resolves inside the checkout.
  SimClient uses `-p:ClientCorePath=…/Ixian-Core-k` (097341a; `git` shows it is the parent of 1ff5435, differing only in
  `UnitTests/Ixian-UnitTests.csproj`). legacy-normal: `legacy/Spixi-Bot` (c44651c, full SHA verified) + `legacy/Ixian-Core`
  (f6fb55b, full SHA verified): the c44651c csproj (net8.0, read via `git show`) imports `..\..\Ixian-Core` →
  `legacy/Ixian-Core`, SolutionDir → `legacy/Ixian-Core/html`. There is no global.json or Directory.Build.* in either tree.
  SDK 10 builds net8.0 with 8 + 10 installed, the same as HEAD's B1a harness job. The bot dir stays `bin/Release/net8.0`.
  The harness/SimClient come from the PR head. The own-console launch path is unchanged for the legacy bot.
- `core.pin`: `1ff5435ab89de45f960d111f5fc853516b877061` = tag `v0.9.8k`. 40-hex check `-cnotmatch`, Trim handles CRLF.
- Timeouts (25/60/45/10/30) cover the worst case of each job. `permissions: contents: read` is enough (download-artifact in
  the same run needs no extra scope). No `DOTNET_TieredCompilation` is set (plan §6.2).
- Self-test logic: `exit != 0` AND every marker present (SimpleMatch). The marker check runs on `harness-test.txt` only
  (annotations are written to the console, not to that file).
- Stryker: `--config-file` is the right flag. Config schema: `stryker-config` → `project`, `test-projects`, `reporters`,
  `thresholds{high,low,break}` (80/60/0 valid). The report path `StrykerOutput/**/mutation-report.json` matches Stryker's
  layout. The score formula matches the mutation-testing-elements schema. Job-level `continue-on-error`; the annotation and
  upload steps are `always()`.

**Markers**
- The 24 markers in the matrix are byte-equal to `Markers.Tag(<const>, caseLabel)` for the 12 constants and the 14 case
  labels. No marker is a substring of another, nor of any other possible `<const>[<label>]` tag (checked programmatically).

**break-bot.ps1 on the NEW sources**
- All 10 breaks exit 0 on CRLF and on LF copies. Each needle occurs exactly once (delete-sign: scope once, needle once in
  scope, 4× in file). The patched lines are all valid C#: the commented statement sits alone on its line. `cursor`/`admin`
  replacements are `last_msg_index = -1;` / `return false;`. `servername` inline: `bi.serverName = "" /* … */;`. The
  `leave`/`ack` cases keep their `break;`. The only side effect is that the BOM is dropped (harmless for csc).
  `break-core.ps1` is unchanged, and its anchors accept CRLF/LF.

**wire-diff.ps1 vs the Core writers**
- SpixiMessage f6 `getBytes` = type, len, data, channel (always written). k adds `WriteIxiBytes(groupAddress)` and
  `WriteIxiBytes(groupSenderAddress)`, where null → varint 0 = `00` each → H4 tail `0000`. SpixiBotAction is byte-identical
  in f6/k (diff empty). BotInfo f6 ends after `userCount`. k adds `WriteIxiBytes(randomId)` + `bool hide` → H6
  `randomId:ixibytes[0] hide:00`, act/data +2. BinaryWriter 7-bit strings and the IxiVarInt prefixes (0xfc/fd/fe; negative
  0xf8-fa → throw → ext `-`) match. The code/action name tables match the k enums (0-53, 0-13).
- Synthetic runs: correct port (H4 on acceptAddBot/msgReceived, H4+H6 on info, raw chat "same") → exit 0. An extra
  unexplained tail → exit 1. Info missing H4 but with H6 → exit 1. Empty side / missing dir / empty files → exit 1. Empty
  hex and 1-byte hex handled. `.json` and `.md` are written. Exit codes propagate through GitHub's pwsh wrapper.
- `WireEvent.cs` parses strictly (Core k's `SpixiMessage(byte[])` swallows errors → it would show as code 0). It skips
  inject. It emits only for the bot endpoint and before Core handles the message. The JSON shape matches what the script reads.

**bot-smoke.ps1 (fake `dotnet`, `-StopWithSigint`, `-StaySec 2 -StopTimeoutSec 5`)**
- clean stop (line + exit 0) → PASS, exit 0. Exit 0 without the line → FAIL. Line + exit 3 → FAIL. SIGINT ignored → FAIL
  "no exit within". Line printed, then hang → FAIL. `$alive` is taken before SIGINT, so a bot that stops by itself fails
  the start smoke. Redirect capture: unbuffered sinks + `Complete-Capture` before the stop-line test; redaction runs after
  the test. `-StopWithSigint` refuses `-OwnConsole` and non-Linux. `dotnet SpixiBot.dll` runs in-process, so the PID is the
  bot. Ported `Program.onStop` keeps `started` before `Node.stop` and prints `Spixi Bot stopped.` after it. The
  `CancelKeyPress` handler sets `e.Cancel = true`.

