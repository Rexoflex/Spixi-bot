# B1b PR A — owner contract (session 7)

Written before the build (L25, `b1b-port.md` §5.1). Slots marked **[Qn]** wait for the session-7 interview.
Status: ✅ fixed at "go" (session 7); built and reviewed CLEAN (`docs/reviews/session-7-brief.md` §5). Every owner edits only the files listed for it; anything else goes to the
lead as a question.

## 1 · Owners and files

| Owner | Items | Files (exclusive) |
|---|---|---|
| 1 Node | A1, A2 hook + stop call | `SpixiBot/Meta/Node.cs`, `SpixiBot/Meta/SpixiBotTransactionInclusionCallbacks.cs` |
| 2 Network | A3, A4, the C7 caller at `NetworkProtocol.cs:323` | `SpixiBot/Network/NetworkProtocol.cs`, `SpixiBot/Network/StreamProcessor.cs` |
| 3 Build/start | A5, A6 | `SpixiBot/SpixiBot.csproj`, `SpixiBot/Program.cs`, `SpixiBot/Meta/Config.cs`, `SpixiBot/Meta/Settings.cs`, `SpixiBot/Meta/StatsConsoleScreen.cs`, `SpixiBot/Network/PushNotifications.cs`, `SpixiBot.sln` |
| 4 Library + harness | A2 library, A2t, A7 | `SpixiBot.Common/**` (D-053), `tests/SpixiBot.Common.Tests/**`, `tests/SimClient/**`, `tests/Harness/**`, `tests/smoke/wire-diff.ps1` |
| CI | A0, A8 | `core.pin`, `.github/workflows/harness.yml`, `tests/smoke/**` except `wire-diff.ps1` and `break-bot.ps1` (`patch-linux-start.ps1` is removed by Damir's `git rm` in the push commands: the session cannot delete files) |
| Lead | A9, needle check | `docs/**`, `break-bot.ps1` header cites (needle texts change only with the lead) |

## 2 · `SerialWorkQueue<T>` (owner 4 builds, owner 1 calls)

```csharp
namespace SpixiBot.Common;                       // assembly SpixiBot.Common, net10.0, Nullable enable, TreatWarningsAsErrors
public sealed class SerialWorkQueue<T> : IDisposable
{
    public SerialWorkQueue(string name, int capacity, Action<T> handler, Action<string>? warn = null);
    public bool TryEnqueue(T item);              // never blocks; false = full or completed → item dropped, counted
    public void CompleteAdding();                // no new items; the worker drains nothing more after Stop
    public bool Stop(TimeSpan timeout);          // CompleteAdding + join; items not yet run are dropped, counted; true = thread ended
    public long DroppedFull { get; }             // TryEnqueue on a full queue
    public long DroppedAfterStop { get; }        // TryEnqueue after CompleteAdding + items left at Stop
    public long HandlerFailures { get; }         // handler threw; worker continues
    public int Count { get; }
}
```

Rules: one background thread (`IsBackground = true`, name = `name`); FIFO; the handler runs on that thread only;
an exception in the handler is counted and passed to `warn` as type name only (no message text: it may carry an
address, D-012); `warn` on a full queue is rate-limited (first drop, then every 1,000th) and carries counts only.
No Core reference. Capacity 10,000 at the call site (D-049).

Bot side (owner 1):
- `Node.parseProtocolMessage` (`Node.cs:499`): `code == ProtocolMessageCode.s2data` →
  `s2dataQueue.TryEnqueue((code, data, endpoint))`; every other code → `ProtocolMessage.parseProtocolMessage` as today.
- Handler = `ProtocolMessage.parseProtocolMessage(code, data, endpoint)` (unchanged; it already catches per message,
  `NetworkProtocol.cs:303-306`). Handlers read `endpoint.presence` when they run.
- Created in `Node.start` before `NetworkServer.beginNetworkOperations()`; stopped **first** in `Node.stop`, right after `forceShutdown` (D-055), with
  `Stop(TimeSpan.FromSeconds(5))`; the drop counts are logged once at stop.

## 3 · `wire` event (owner 4)

SimClient emits, for every StreamMessage it **receives from the bot's endpoint** (not for `inject`-ed messages):
`{"ev":"wire","t":…,"code":<SpixiMessageCode int>,"action":<SpixiBotActionCode int|null>,"len":<int>,"hex":"<lowercase hex of StreamMessage.data>"}`.
`action` is set only when `code == botAction` and the inner action parses. A failed SpixiMessage parse emits
`code = -1` with the hex. `wire-diff.ps1` reads the harness artifacts of both jobs and applies `b1b-port.md` §4.

## 4 · Needle rule (§6.3)

After every owner's change each `break-bot.ps1` needle text (and the `delete-sign` scope) occurs exactly once in its
file. C20 keeps `Node.settings.getOption("serverName", "Bot")` once. Owner 2 must not reformat needle lines. The lead
runs all 10 bot breaks on a scratch copy before push 1.

## 5 · Stop smoke (CI)

Linux `port-build`: start the bot, wait for ready, send SIGINT, expect the stdout line `Spixi Bot stopped.` within
30 s and exit code 0. Today that line is never printed (`Node.stop` sets `Program.noStart = true` at `Node.cs:344`,
then `Program.onStop` tests it at `Program.cs:299`) → A6 keeps the value in a local before `Node.stop` (D-054).

## 9 · Cross-owner interfaces (fixed before the build)

| Interface | Producer | Consumer | Exact form |
|---|---|---|---|
| Library project | owner 4 | owner 3, CI | `SpixiBot.Common/SpixiBot.Common.csproj` (net10.0, `Nullable` enable, `TreatWarningsAsErrors` true, `ImplicitUsings` disable, no package refs); tests `tests/SpixiBot.Common.Tests/SpixiBot.Common.Tests.csproj` (net10.0, xUnit v3 3.2.2, `Microsoft.NET.Test.Sdk` 18.8.1, `xunit.runner.visualstudio` 3.1.5 — the Harness versions; `OutputType` Exe as xUnit v3 needs) referencing `..\..\SpixiBot.Common\SpixiBot.Common.csproj` |
| Bot → library | owner 3 | owner 1 | `SpixiBot.csproj` gets `<ProjectReference Include="..\SpixiBot.Common\SpixiBot.Common.csproj" />`; owner 3 adds both new projects to `SpixiBot.sln` |
| Stats screen | owner 1 / owner 3 | — | owner 1: `Node.cs:83` creates `StatsConsoleScreen` only when `!Console.IsOutputRedirected`; null guards at `Node.cs:257,384`. Owner 3: `Program.cs:142` `Console.Clear()` only when `!Console.IsOutputRedirected`; null guard `Program.cs:262`; try/catch in `StatsConsoleScreen.threadLoop` |
| Wire artifacts | owner 4 | CI (`wire-diff` job) | the harness writes every SimClient `wire` line verbatim to `$HARNESS_ARTIFACTS/wire/<run-dir-name>.<member-name>.jsonl` (passed and failed cases). `tests/smoke/wire-diff.ps1 -Legacy <dir> -Ported <dir> -OutDir <dir>` reads `<dir>/**/wire/*.jsonl`, writes `wire-diff.md` + `wire-diff.json` to `-OutDir`, emits annotations through `annotate.ps1`, exits 1 only on an unexpected shape difference |
| Harness env | CI | owner 4 | unchanged names (`HARNESS_BOT_DIR`, `HARNESS_SIMCLIENT_DLL`, `HARNESS_ARTIFACTS`, `HARNESS_BOT_CONSOLE`, `HARNESS_BOT_SEED`); `HARNESS_BOT_CONSOLE=0` on Linux (redirect mode), `1` on Windows (own console, until P7) |
| Stop smoke | CI | owner 3 (the line) | `bot-smoke.ps1 -StopWithSigint` (Linux only): after ready, `kill -INT <pid>`; pass = stdout contains `Spixi Bot stopped.` and exit 0 within 30 s |
| Unit tests in CI | owner 4 | CI | `dotnet test tests/SpixiBot.Common.Tests/SpixiBot.Common.Tests.csproj -c Release` |
| Stryker | owner 4 (config) | CI | `tests/SpixiBot.Common.Tests/stryker-config.json` (project `SpixiBot.Common.csproj`, reporters html + json + progress, no break threshold); CI installs `dotnet-stryker` as a local tool step and runs it in `tests/SpixiBot.Common.Tests` |

Session-7 amendments (lead, before the build): the C7 caller line `NetworkProtocol.cs:323` belongs to owner 2 (one
writer per file; plan §5.1 gave it to owner 1). Paid-group start warning (A3): owner 2 adds
`public static void logPaidGroupWarning()` to `StreamProcessor` (counts only: number of groups with `messageCost > 0`);
owner 1 calls it once in `Node.start` after the bot's groups are loaded. C8 min-disk value: owner 1 passes a named
constant in `Node.cs` (no new config option in PR A; P-items may add one).

## 6 · Not allowed

No change to the wire format beyond what Core k writes (§4); no address, key, IP or message text in any new log line;
no new package other than those in C22/C23 and the test project's; no attribution lines in commits (D-046).

## 7 · Delivery (D-056)

Branch `b1b/port` → `rework/bot`; one commit per push; push budget 4, then stop and report. Before push 1: the
adversarial review loop is CLEAN (L22) and the lead's needle check passes (§4).

## 8 · Lead's review checks (known risks, not owner tasks)

- D-044 guard on the ported bot: `blockheight` must stay 0 until a real header arrives. Core k sets a stub header at
  the start height in `tiv.start` (H9); testnet start height is 0 (C10), so the guard holds only if the ported
  `getLastBlockHeight` reads the TIV header and the stub is at 0 — verify in source and by the `seed-none` self-test.
- Linux harness bot runs in redirect mode (`ManagedProcess` stdout path, `BotProcess.cs:55-57`); "Public Node
  Address" reaches stdout during start-up (`BotProcess.cs:84-86`). `ixian.log` is copied into the artifact.
- `dotnet.yml` runs only on `master`/`development` pushes, so it does not gate PR A (P7 updates it).
