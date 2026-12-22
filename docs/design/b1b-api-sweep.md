# B1b · Introduced-vs-inherited sweep — bot API surface at Core k

Session 7, 2026-10-01. Batch B1b, PR A item A9 (`docs/design/b1b-port.md` §5.1 A9, §3.2 H14, §11.2 row
"Threat model check"). Gate: `docs/process.md` "Security gate" — before every upstream PR, an introduced-vs-inherited
sweep over the delta: does this exposure exist in the legacy baseline? No → fix before the PR.

**Purpose.** Porting the bot from Core `f6fb55b` (f6) to Core `v0.9.8k` = `1ff5435` (k) changes the set of Core
default API methods that the bot's HTTP API answers. This sweep lists every method the bot API exposes at k that it
did not expose at f6, and classifies each one against the exposure class that already exists at f6.

**Baseline exposure class (f6, research B §0.1 #8).** The bot API is a full hot-wallet API on localhost with optional
auth: default bind `http://localhost:<apiPort>/` (bot `Node.cs:270-276` in the PR A tree, `:238-244` at HEAD
`77c53f2`; `apiPort` 8501 / testnet 8601, `Config.cs:23-24`); auth only when `addApiUser` is set (f6
`GenericAPIServer.cs:527-538`, k `:642-653`); every method also accepts a GET query string (f6 `:162-187`, k
`:246-282`), so CSRF applies (threat T4). At f6 this surface already includes `shutdown` (`:229`), `reconnect`
(`:234`), `connect` (`:239`, outbound connect to any host, handler `:803-816`), `isolate` (`:244`), `addtransaction`
(`:249`), `sendrawtransaction` (`:269`), `status` (`:336`), `blockheight` (`:341`), `activity2` (`:351`, handler
`:1444-1500`), `generatenewaddress` (`:356`), `getwalletbackup` (`:361`), `loadwallet` (`:371`), `sign` (`:381`,
signs any hash with the bot's primary private key, handler `:1608-1637`) and `resumeClient` (`:422`). The auth,
listener and GET handling are unchanged at k (same code at k `:168-181`, `:223-307`, `:642-670`, `:673-721`).

**Method.**
1. Reachability. The bot's `APIServer` overrides only `processRequest` (`SpixiBot/API/APIServer.cs:22`): it answers
   the `sb_*` names and returns `false` for anything else (`:114-117`; `sb_saveAvatar` also returns `false` after it
   writes the file, `:101-111`). Core then calls `processGenericRequest` (f6 `:203-206`, k `:287-290`), which calls
   `processDefaultRequest` (f6 `:225-480`, k `:309-594`) and handles `resources` (f6 `:489`, k `:604`); a request with
   no method segment gets the embedded wallet page (`sendWallet`, f6 `:162-166`/`:757`, k `:246-250`/`:848`). The bot
   overrides none of these, so the whole Core default dispatch is reachable through the bot API. `APIServer.cs` has no
   change in the PR A tree other than line endings (`git diff -w --ignore-cr-at-eol` is empty).
2. Delta. Every `methodName.Equals("…")` name in f6 `GenericAPIServer.cs` (49 matches: 43 active default methods,
   5 commented-out multisig methods, `resources`) diffed against k (55 matches). Result: **6 added, 0 removed**. No
   other route into the dispatch was added or removed.
3. Each added method: handler read at k; classified read-only or state-changing; matched against the f6 class above.

**Sources.** Core k `API/GenericAPIServer.cs`, `Network/Network.cs`, `Streaming/CoreStreamProcessor.cs`,
`Activity/ActivityStorage.cs`, `Meta/CoreConfig.cs` at `1ff5435`; Core f6 via `git show f6fb55b:API/GenericAPIServer.cs`;
bot `SpixiBot/API/APIServer.cs`, `SpixiBot/Meta/Node.cs`, `SpixiBot/Meta/Config.cs` (PR A working tree on `rework/bot`,
HEAD `77c53f2`); research B §0.1 #8. All `file:line` below are Core k `API/GenericAPIServer.cs` unless named.

## 1 · Methods added at k (reachable through the bot API)

| Method | Core k file:line | Read-only / state-changing | What it can do (concrete) | Exposure class present at f6? | Class | Action |
|---|---|---|---|---|---|---|
| `resumenetworkoperations` | dispatch `:333-336`; handler `:920-927`; `Network/Network.cs:656-661` | State-changing | Calls `NetworkClientManager.resume()`, `NetworkServer.resume()`, `StreamClientManager.resume()`: undoes `isolate` and reconnects the bot to the network. | Yes: network control — f6 `isolate` (`:244`), `reconnect` (`:234`), `resumeClient` (`:422`), `shutdown` (`:229`). It adds the inverse of an existing f6 call. | inherited class | None before the upstream PR. Roadmap B6 allow-list (S7): not on it. |
| `getactivity` | dispatch `:445-448`; handler `:1639-1668`; `Activity/ActivityStorage.cs:1313` | Read-only | Returns one activity object by txid (`id`), with its transaction (`getActivityById(id, null, true)`); not filtered by wallet seed hash, unlike `activity2` (`:1630-1634`). The bot's activity store holds only the bot wallet's activity (one wallet). | Yes: f6 `activity2` (`:351`, handler `:1444-1500`) lists the same store for the bot wallet. | inherited class | None before the upstream PR. B6 allow-list: not on it. |
| `extendAddress` | dispatch `:574-577`; handler `:2592-2649` | Read-only | Builds an extended-address string from the bot's primary address + `flag` + `tag` (or a given `paymentAddress`). Pure computation: no storage, no network. | Yes: f6 `mywallet`/`mypubkey` (`:316`, `:321`) already return the bot address and key; `generatenewaddress` (`:356`) even changes the wallet. | inherited class | None before the upstream PR. B6 allow-list: not on it. |
| `resolveExtendedAddress` | dispatch `:579-582` (`.Result`, blocks); handler `:2651-2691`; `Streaming/CoreStreamProcessor.cs:3307-3344`, `:3198-3207` | State-changing (network side effect) | For an `End2End` address: opens an outbound `IXISocket` to the routing address and sends a `transactionSendRequest` stream message under the bot's identity, then waits for the reply. The `.Result` call blocks the single API thread (`apiLoop`, `:673-721`) for the connect/reply time. On failure it logs the extended address at error level (`CoreStreamProcessor.cs:3338`) — an address in the log (rule S6). | Yes: f6 `connect` (`:239`, handler `:803-816`) makes the bot connect to any host; f6 `sign` (`:381`) signs any hash with the bot key, a stronger act than one signed request; f6 `addtransaction`/`sendrawtransaction` send signed data to the network. | inherited class | None before the upstream PR. B6 allow-list: not on it. S6 log note goes with the existing Core-log redaction item (S6, BE ask). |
| `getBlockHeader` | dispatch `:584-587`; handler `:2693-2727`; bot `SpixiBot/Meta/Node.cs:621-625` (PR A tree) | Read-only | Returns a block header (JSON or raw bytes) from the bot's TIV header store. Public chain data. | Yes: f6 `blockheight` (`:341`) and `status` (`:336`) expose chain state. | inherited class | None before the upstream PR. B6 allow-list: not on it. |
| `pendingTransactionSendResponse` | dispatch `:589-592`; handler `:2729-2758`; `Meta/CoreConfig.cs:229` | State-changing (dormant in the bot) | Only in `P2PTransactionMode.Custom`: removes a pending payment request and sends payment instructions (an extended address) to the requester (`CoreStreamProcessor.cs:3209-3231`). The default mode is `PrimaryAddress` (`CoreConfig.cs:229`) and the bot never sets `p2pTransactionMode` (no reference under `SpixiBot/`), so the call returns `RPC_INVALID_REQUEST` (`:2731-2734`). | Yes: payment/wallet class — f6 `addtransaction` (`:249`), `sendrawtransaction` (`:269`) move funds, a stronger act. | inherited class | None before the upstream PR. B6 allow-list: not on it. |

## 2 · Methods removed at k

None. All 43 active f6 default methods, the 5 commented-out multisig methods and `resources` are present at k under
the same names (k `:313-570`, `:375-398`, `:604`).

## 3 · Conclusion

**0 introduced, 6 inherited class.** Every new k method falls in an exposure class the bot API already had at f6
(full hot-wallet API on localhost, auth optional, GET-callable). No fix is needed before the upstream PR. The fix for
the whole class stays where it is planned: rule S7 (token on first run, loopback, POST-only, Origin check,
wallet-spending methods off) in roadmap B6, as an allow-list of the methods the bot needs; none of the six is on it.
Two notes go with that work: `resolveExtendedAddress` blocks the single API thread and logs an address (S6), and
`resumenetworkoperations` lets an API caller undo an operator's `isolate`.
