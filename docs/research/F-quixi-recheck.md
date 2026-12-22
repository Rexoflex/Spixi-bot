# F — QuIXI re-check (session 7): claims re-verified after the lead's challenge

2026-10-01. Trigger: the lead said our claims about what QuIXI cannot do are wrong and that the Spixi protocol is
decentralized. Method: three independent read-only readers (Opus) over fresh clones — QuIXI `fd2e0dc` (qxc-0.9.4a;
`development` = `master`), Spixi store app `0e85a4b8` (0.9.22; `development` = `master`), Ixian-Core `1ff5435`,
Ixian-S2 `6b4dfe6` — plus the lead's own spot check of the routing evidence (S2 `IxianS2/Network/StreamProcessor.cs:41-64`,
Core `Streaming/CoreStreamProcessor.cs:667-683, 764-782`, QuIXI `QuIXI/Network/NetworkProtocol.cs:84-96`).
Nothing built or run. Supersedes the listed rows of `C-quixi-evaluation.md`; see `ERRATA.md`.

## 1 · Verdicts

| # | Claim (research C / session 7) | Verdict | Correct statement |
|---|---|---|---|
| C1 | QuIXI has no inbound listener; apps cannot connect to it | **PARTLY — we were wrong on reachability** | QuIXI has no listener (`Node.cs:191,394-398`; `serverPort`/`externalIp` unused), but apps reach it like any Spixi user: QuIXI advertises its S2 relay's IP:port in its presence (`NetworkProtocol.cs:84-96`) and the relay forwards to it. The store app is reached the same way (`Spixi/Meta/Node.cs:194`). Transport is symmetric and decentralized (relays, presence, sectors); the only central piece is offline push (`ipn.ixian.io`). |
| C2 | QuIXI cannot host a bot channel / group | **TRUE for host, FALSE for take part** | It cannot run a bot or own a group today; it can be a group **member** (GroupCapabilites default, `Config.cs:78`; auto-join, `CoreStreamProcessor.cs:1572-1582`). |
| C3 | Core rejects unencrypted signed member→bot messages | **TRUE in QuIXI; PARTLY as stated** | Core drops unencrypted messages from a **known non-bot** contact (`CoreStreamProcessor.cs:764-782`); unknown senders pass. The app's join starts with a contact request that makes the member a normal contact, so later bot traffic is dropped in QuIXI. |
| C4 | `botGetMessages` unknown in QuIXI | TRUE | `StreamProcessor.cs:288-290`; never reached (C3). |
| C5 | MQ publish-only | TRUE | no subscriber; commands only via the HTTP API. |
| C6 | MQ has no auth/TLS | TRUE | driver/host/port only; fixed MQTT client id `Ixian`. |
| C7 | All REST endpoints are GET | **FALSE — we were wrong** | any HTTP method; JSON-RPC body accepted (`GenericAPIServer.cs:226-283`); JSON params must be strings. |
| C8 | No API to create a group | TRUE (no endpoint) | raw `createGroup` via `sendSpixiMessage` makes members join a group QuIXI does not track; it then drops the group traffic (`CoreStreamProcessor.cs:818-832`). |
| C9 | Core P2P groups give late joiners no history | **TRUE, and stronger** | no history path; no add-member after creation (`AddParticipant`/`RemoveParticipant` unused); ≤ 10 invitees + owner (`CreateGroupMessage.cs:58-62`); invitees must be the owner's contacts; owner leaves → group deleted. |
| C10 | Friend-per-member is a poor fit for thousands | PARTLY | a scaling concern (Friend + files, linear lookup), not a hard limit. |
| C11 | Bot channels need a direct app→bot connection | **PARTLY — overstated** | member→bot works through relays. Bot→member relayed channel traffic does not: the bot re-sends the original bytes (recipient = bot) and S2 routes by recipient (`S2 StreamProcessor.cs:41-64`); the app treats a message as channel traffic only when recipient = the bot (`CoreStreamProcessor.cs:667-683`); history sync starts after a direct hello (`Spixi NetworkProtocol.cs:106-113`). So a bot host must be directly reachable — a property of the message format, not of the transport. |
| C12 | (implied) a central server model | **corrected** | see C1. |
| C13 | QuIXI CI pins .NET 8 vs net10 | TRUE as configured | outcome depends on the runner's preinstalled SDKs. |
| C14 | QuIXI has no tests | TRUE | — |

## 2 · Lead's design (QuIXI middleware + group server) — what it takes

Store app 0.9.22 unchanged and no Core change are possible for both models; QuIXI needs new code in both
(estimates by reading, not built).

| | **A · bot-channel protocol, QuIXI = the bot address** | **B · Core P2P group, QuIXI = owner** |
|---|---|---|
| Works today | app → QuIXI via relay; join request reaches MQ | Core owner relay; MQ shows real sender + group; server can post/delete as owner via REST |
| Minimal QuIXI change | ~200–280 lines: inbound listener + own IP:port in presence; bot receive path to MQ; REST to send unencrypted signed bot messages and forward stored originals | ~180–260 lines: REST create group / add-remove member; replay history to one member; a filter before Core's auto-relay |
| Server | implements the bot protocol (legacy ≈ 1,000 lines as reference) | group policy + history store + replay |
| Late joiners | **the app already asks** (`botGetMessages`) | the app never asks; the server pushes a replay (shows as read, arrival order) |
| Scale / limits | ~1 send per member per post; offline members sync on reconnect | ≤ 10 named members (else blind mode: senders shown as addresses); receipts relayed to all (~1M relays/post at 1,000 members unless filtered); any member can delete any post unless filtered; no add-member in Core/UI; no push for offline members; QuIXI keeps ≤ 6 relay connections |
| Fit | public/community channel (thousands) | small closed groups |

## 3 · Side findings
QuIXI: `p2pTxMode` cannot parse; `sendChatStreamMessage` NRE on unknown address; `acceptContact` reports success on
refusal; fanout RabbitMQ exchange; README documents `testnetApiPort`, `walletNotify` (not implemented). App/Core:
member clients do not verify relayed chat signatures (`CoreStreamProcessor.cs:969-986`, commented out); expired pending
message still sent (`PendingMessageProcessor.cs:319-335`); `StreamClientManager.getClient` self-recursion on bot leave
(known, D-047 W12).

---
## Appendix — reader reports (verbatim)

### dd1-quixi

# DD1 — What QuIXI can do (source dive, read-only)

Sources: QuIXI `fd2e0dc` (qxc-0.9.4a), Ixian-Core `1ff5435`, Spixi app `0e85a4b8` (0.9.22, only where needed).
Paths: `Q/` = /home/claude/work/QuIXI/QuIXI, `C/` = /home/claude/work/Ixian-Core, `S/` = /home/claude/work/Spixi/Spixi.
All 21 QuIXI .cs files, README, Examples/README + all 3 example dirs, csproj, sln, workflow, rebuild.sh read in full.
Nothing was built or run; every statement below is from code reading. Where behaviour depends on a
component we have no source for (the S2 relay node binary), it says so.

---

## 1. Verdicts

| # | Verdict | Correct statement + evidence |
|---|---|---|
| C1 | **PARTLY** (first half TRUE, second half FALSE) | QuIXI is a `'C'` client with no listener: `PresenceList.init(publicIP, 0, 'C', …)` `Q/Meta/Node.cs:191`; `NetworkServer` is never started (no `beginNetworkOperations` anywhere in QuIXI); `isAcceptingConnections()` returns false `Q/Meta/Node.cs:394-398`; `serverPort` is parsed but never used `Q/Meta/Config.cs:33,296-297`; `externalIp` is parsed but never applied either (`Config.cs:60,315,450`, no reader). **But Spixi apps do reach it** — exactly the way they reach any other Spixi user (the store app is also `'C'`, port 0: `S/Meta/Node.cs:194`). QuIXI dials out to S2 relay (`'R'`) nodes; on the first relay hello it sets its own public address to the relay's `IP:port` (`Q/Network/NetworkProtocol.cs:84-98`, setter chain `C/Meta/IxianNode.cs:450-455` → `PresenceList.myPublicAddress`), so its signed presence/keep-alive advertises the relay. A sender looks up that presence and connects to the relay; the relay forwards `s2data` down QuIXI's outbound socket (`C/Network/NetworkServer.cs:385-422` is the forwarding primitive). See §2.3. "Cannot connect directly" is true; "cannot reach / message it" is false. |
| C2 | **TRUE for "host", FALSE if read as "cannot take part in a group"** | QuIXI has no bot-server code (C3, C4) and cannot own a Core group (C8). But QuIXI **can be a member** of a Core P2P group created by a Spixi user: it advertises `GroupCapabilites` by default (`Q/Meta/Config.cs:78`), the store app only offers contacts with that flag for group creation (`S/Pages/Wallet/WalletRecipientPage.xaml.cs:211-214`), Core auto-joins on `createGroup` (`C/Streaming/CoreStreamProcessor.cs:1572-1582`), and QuIXI then receives and sends group chat (§3). The creator's phone stays owner/relay. |
| C3 | **TRUE** (line refs slightly off: `C/Streaming/CoreStreamProcessor.cs:764-782`) | If the sender is a known Friend and the StreamMessage is unencrypted, Core drops it unless the local Friend is `bot`, or the type is `requestAdd`/`requestAdd2`/`acceptAddBot`. A Spixi app that treats a contact as a bot sends everything unencrypted+signed (`C/Streaming/CoreStreamProcessor.cs:314-318`, and `sendGetMessages`/`sendGetBotInfo`/`requestBotUser` set `encryptionType = none`, `:2473,2563,2580`). On QuIXI the user's Friend is never `bot` (no API sets it), so all bot-mode traffic from apps (chat, botAction, botGetMessages, …) is dropped at Core level before QuIXI sees it. Unknown senders (`friend == null`) pass this check, but their chat is then discarded because `FriendList.addMessageWithType` needs a Friend (`C/Streaming/Friends/FriendList.cs:197-202`). |
| C4 | **TRUE** | No `botGetMessages` case in QuIXI's switch → `default: Logging.warn("Unknown SpixiMessageCode")` `Q/Network/StreamProcessor.cs:288-290`; topic is commented out `Q/MQ/IMessageQueue.cs:30`; Core has no case either (falls to default `C/…/CoreStreamProcessor.cs:1589-1590`). In practice it never gets that far (C3). |
| C5 | **TRUE** (in effect) | `IMessageQueue` declares `SubscribeAsync` (`Q/MQ/IMessageQueue.cs:81`) and MQTT/RabbitMQ/Memory drivers implement it, but QuIXI never subscribes to anything (only call site is inside `MqttQueue.cs:87`). All commands enter via the HTTP API. |
| C6 | **TRUE** | MQTT: `WithClientId(name).WithTcpServer(host,port).WithCleanSession()` only — no credentials, no TLS (`Q/MQ/Drivers/MqttQueue.cs:24-28`). RabbitMQ: `ConnectionFactory{HostName,Port}` only → library default guest/guest, no SSL (`Q/MQ/Drivers/RabbitMqQueue.cs:23-27`). Config has only `mqDriver/mqHost/mqPort` (`Q/Meta/Config.cs:71-73,349-357`). Mitigation possible only by running the broker on localhost/private network. |
| C7 | **FALSE** | README says "All APIs are GET" (`README.md:114`), but the server is method-agnostic: Core `GenericAPIServer.onUpdate` reads the body; if non-empty it parses JSON-RPC `{"method","params"}`, else it takes method from the URL path and params from the query string (`C/API/GenericAPIServer.cs:226-283`). The bundled examples use **POST JSON** (`Examples/RasPi/*/helpers.sh:43-50`, `GateControl/sendImages.sh:56-60`). Caveat: QuIXI casts every param with `(string)` (e.g. `Q/API/APIServer.cs:195,230,342-344`), so JSON params must be strings; a JSON number throws → HTTP 500. |
| C8 | **TRUE** | No QuIXI endpoint calls `GroupChat.CreateGroup` (only callers: `S/Pages/Home/HomePage.xaml.cs:561` and Core unit tests). Raw `sendSpixiMessage type=52` (createGroup) to contacts would make each recipient `JoinGroup` with QuIXI as creator/owner (`C/…/CoreStreamProcessor.cs:1575`, `C/Streaming/GroupChat.cs:62-107`), but QuIXI itself has no local group Friend, so every group-tagged message it receives fails `GroupChat.ValidateAndGetGroup` and is dropped (`C/…/CoreStreamProcessor.cs:818-832`), and it never relays. `sendSpixiMessage` also cannot set `groupAddress`/`groupSenderAddress` (`Q/API/APIServer.cs:346-353` builds `new SpixiMessage(type, data, channel)`). So: no owner, no relay. (Only an out-of-band hack — hand-writing a group `Acc/<addr>/account.ixi`+`meta.ixi`, loaded at start by `C/…/FriendList.cs:585-619` — could give it one; unsupported, not evaluated.) |
| C10 | **PARTLY** (direction right, it is a judgement, no hard limit) | Each contact = in-memory `Friend` + folder `Acc/<address>/` with `account.ixi`, `meta.ixi`, message history (`C/Streaming/Friends/Friend.cs:1054-1110`, `FriendList.cs:36-41`). `FriendList.getFriend` is a linear scan of a `List` (`FriendList.cs:47-56`) and runs several times per inbound message; `updateFriendStatuses` walks all friends under lock every 2.5 s (`Q/Meta/Node.cs:276,285-324`); `/contacts` returns the whole list. As group **member** QuIXI needs only the owner as a Friend; as 1:1 "bot" with N users it needs N Friends, each with its own handshake and pending queue. Fine for tens–hundreds; thousands is untested and O(n) on hot paths. |
| C13 | **TRUE** (as configuration) | `.github/workflows/dotnet.yml:29-32` → `setup-dotnet@v3`, `dotnet-version: '8.0.x'`; `QuIXI.csproj:5` → `net10.0`; README/rebuild.sh require .NET 10 (`README.md:19,27`, `rebuild.sh:8-18`). Whether CI actually fails depends on whether the runner image already has SDK 10 (no `global.json`, so the newest installed SDK is used) — not verifiable here. CI only restores + builds; it checks out Ixian-Core at the same branch name (`dotnet.yml:22-27`). |
| C14 | **TRUE** | `QuIXI.sln` has only `QuIXI.csproj` + the IXICore shared project; no test project, CI runs no tests. (Ixian-Core has its own `UnitTests/`, incl. `TestGroupChat.cs`, not run by QuIXI CI.) |

---

## 2. Capability map

### 2.1 HTTP API (QuIXI-specific, `Q/API/APIServer.cs`)

Transport: `HttpListener`, default bind `http://localhost:8001/` (`Q/Meta/Node.cs:205-210`), plain HTTP; optional Basic auth (`addApiUser`), IP allow-list (`apiAllowIp`), extra binds (`apiBind`) (`C/API/GenericAPIServer.cs:176-179,642-701`). One thread handles requests sequentially (`apiLoop`). Any HTTP method; query-string or JSON-RPC body (C7).

| Method (line) | Params | What it does, down into Core |
|---|---|---|
| `contacts` (79) | – | Returns `FriendList.friends` serialised (Friend objects: address, pubkey, nick, type incl. `Group`, state, online, `users` member list for groups, metaData). Keys are `[JsonIgnore]` (`C/…/Friend.cs:176-229`). |
| `addContact` (85) | `address` | `FriendList.addFriend(Normal, RequestSent)` → `save()` → `CoreStreamProcessor.sendContactRequest` = `requestAdd2`, unencrypted, signed (`C/…/CoreStreamProcessor.cs:2481-2507`) → local `requestAddSent` entry. Error if already a contact. |
| `acceptContact` (116) | `address` | `friend.approved=true` → `sendAcceptAdd2` (ECDH+ML-KEM key exchange start, sets state Approved, saves) (`C/…:2221-2265`). Returns success even if Core refused (handshakeStatus>1). |
| `removeContact` (141) | `address` | `FriendList.removeFriend` — local only, peer is not told. |
| `sendChatMessage` (163) | `address`, `message`, `channel` (all required) | Stores local `FriendMessage` → `sendChatMessage` → `sendSpixiMessage(chat, pending=true, server=true, push=true)` (`C/…:2201-2209`). **If `address` is a group, Core fans out** (`C/…:282-286,323-413`). Returns the stored FriendMessage (with id). Max 64 000 chars (`CoreConfig.maxChatMessageSize`). |
| `sendChatStreamMessage` (205) | `address`, `message`, `channel`, opt. `isStream`, `messageId` (base64), `sequence` | Sends `chatStream` (53): new message, replace, or append chunk (`C/Streaming/Models/ChatStreamMessage.cs`), stores locally. Group fan-out as above. Bug: `friend.getMessage(...)` at line 248 runs before the `friend == null` check at 264 → NPE (HTTP 500) for unknown address with `messageId` and no `sequence`. |
| `sendSpixiMessage` (280) | `address`, `type` (int), `data` (**hex**, `Crypto.stringToHash`), `channel`; opt. `addToPendingMessages`(false), `sendToServer`(false), `sendPushNotification`(false), `removeAfterSending`(true) | `CoreStreamProcessor.sendSpixiMessage(friend, new SpixiMessage(type,data,channel), null, null, …)`. **Any SpixiMessageCode 0-53 or custom 0xF0-0xFF can be sent**, but: no id, no encryption choice, no `groupAddress`/`groupSenderAddress` (group address is filled automatically when `address` is a group, `C/…:337-340`). Encryption follows Core's per-friend rule (unencrypted+signed only if QuIXI's Friend is `bot`). Returns the Friend, not a message id. What it can usefully send: see §2.5. |
| `sendAppData` (359) | `address`, `appId` **or** `protocolId`, `data` (UTF-8 string) | `appId` → `session_id = sha3_512sqTrunc(appId)` → `sendAppData` (code 21); `protocolId` → `sha3_512Trunc(protocolId)` → `sendAppProtocolData` (code 45) (`C/…:3087-3136`). One address per call ("TODO multi addresses"). |
| `getLastMessages` (414) | `address`, opt. `count`(10), `channel`(0) | `friend.getMessages(channel,count)` → reads QuIXI's **own local** history from disk (`C/…/Friend.cs:899-923`). Works for a group address (history since QuIXI joined). |

Inherited Core endpoints (`C/API/GenericAPIServer.cs:313-595`, served when QuIXI's switch returns null): `shutdown, reconnect, connect, isolate, resumenetworkoperations, addtransaction, createrawtransaction, decoderawtransaction, signrawtransaction, sendrawtransaction, calculatetransactionfee, gettotalbalance, mywallet, mypubkey, clients, servers, status, blockheight, activity, activity2, getactivity, generatenewaddress, getwalletbackup, getviewingwallet, loadwallet, unloadwallet, sign, verify, listwallets, validateaddress, blacklistpeer, clearpeerblacklist, getpresence, pauseClient, resumeClient, registerName, extendName, updateNameCapacity, recoverName, updateNameRecord, decodeNameData, decodeTransaction, pl, relaySectors, getSectorNodes, extendAddress, resolveExtendedAddress, getBlockHeader, pendingTransactionSendResponse, resources`; `/` with no method serves the embedded web wallet. (Wallet backup/signing is exposed on the same unauthenticated-by-default port.)

### 2.2 MQ topics (all publish-only, payload = Newtonsoft JSON)

Drivers: `none` (DummyQueue, logs only — the default), `mqtt`, `rabbitmq` (`Q/Meta/Config.cs:199-217`; `Memory` exists but is not selectable). MQTT: fixed client id `"Ixian"` (`Q/Meta/Node.cs:121` → `MqttQueue.cs:25`) — two QuIXI on one broker kick each other; QoS 0, no retain. RabbitMQ: **fanout** exchange `app_exchange`, topic only as routing key (`RabbitMqQueue.cs:34,66,79`) — every consumer queue gets every topic; filter on `RoutingKey`. `PublishAsync` is never awaited (fire-and-forget) and `ConnectAsync` is not awaited at start (`Node.cs:129`): messages can be lost silently; delivery is at-most-once. Topic names have no sub-levels (examples subscribe `Chat/#`, which matches `Chat`).

**StreamMessage payload** (all "protocol" topics): `{version, type, sender, recipient, data:{type, channel, data:<decoded model or bytes>, groupAddress, groupSenderAddress}, encryptionType, id, timestamp, requireRcvConfirmation}` — `data` is decoded by `StreamMessageDataConverter` + `SpixiMessageObjectMap` (`C/Streaming/StreamMessage.cs:22-79`, `C/Streaming/SpixiMessageObjectMap.cs`); chat text is at `.data.data`.

| Topic | Published when (QuIXI file:line) | Payload |
|---|---|---|
| `Chat` | `chat` received **and** stored as new (contact must exist; duplicates not republished) `StreamProcessor.cs:192-201` | StreamMessage |
| `ChatStream` | each new/updated `chatStream` chunk `:203-234` | StreamMessage |
| `RequestAdd2` | `requestAdd`/`requestAdd2` accepted by Core (new Friend in state RequestReceived) `:127-135` | StreamMessage |
| `AcceptAdd2` | `acceptAdd`/`acceptAdd2` `:137-145` | StreamMessage |
| `AcceptAddBot` | a **bot** accepted QuIXI (QuIXI as bot client) `:155-159` | StreamMessage |
| `BotAction` | Core `onBotAction` succeeded — only when the sender Friend **is a bot** (`C/…:2645-2651`), i.e. QuIXI as client of a legacy bot `:161-163` | StreamMessage |
| `MsgTyping`, `MsgReceived`, `MsgRead`, `MsgDelete`, `MsgReaction`, `Nick`, `Avatar`(<500 KB), `LeaveConfirmed` | matching code `:165-178,236-262` | StreamMessage |
| `RequestFunds`, `SentFunds`, `RequestFundsResponse` | legacy funds codes `:52-56,180-190` | StreamMessage |
| `FileHeader`, `AcceptFile`, `RequestFileData`, `FileData`, `FileFullyReceived` | file transfer codes `:58-86` (QuIXI does no file handling itself) | StreamMessage |
| `AppData`, `AppProtocolData`, `AppRequest`, `AppRequestAccept`, `AppRequestReject`, `AppEndSession`, `AppRequestError`, `GetAppProtocols`, `AppProtocols` | mini-app codes `:88-125,264-270` | StreamMessage |
| `TransactionRequest`, `TransactionSendRequest`, `TransactionSendResponse` | `:272-286` | StreamMessage |
| `Transaction` | `transactionSend` (`:276-278`), incoming tx (`NetworkProtocol.cs:349-352,440-443`), own outgoing tx (`Node.cs:451`) | Transaction |
| `MessageSent` / `MessageExpired` | pending-queue send/expiry `Q/Network/ICPendingMessageProcessor.cs:315-327` | message id (base64) |
| `FriendStatusUpdate` | online/offline flip `Node.cs:304-321` | Friend |
| `TransactionStatusUpdate`, `BlockHeader`, `BlockReorg` | `Q/Meta/ICTransactionInclusionCallbacks.cs:172-293` | `{txid:status}` / Block |

**Not published** (fall to `default: warn`, `StreamProcessor.cs:288-290`): `getNick, requestCall/acceptCall/rejectCall/callData, botGetMessages, getAvatar, getPubKey, pubKey, msgError, leave, msgReport, keys/keys2 (handled internally), openSecureConnection, closeSecureConnection, createGroup, custom 0xF0-0xFF`. So the server is **not told** when QuIXI is added to a group (createGroup) or when a member leaves (poll `contacts`), and custom message types cannot be received.

### 2.3 Inbound path: how a Spixi app's message reaches QuIXI without an inbound port

1. **QuIXI dials out.** `NetworkClientManager` (DLT/relay sector nodes for its own address prefix, max 3, `Config.cs:25`, `NetworkProtocol.cs:561-611`) and `StreamClientManager` (S2 stream connections, max 6, `Node.cs:76`, `Config.cs:26`). No listener (C1).
2. **QuIXI attaches to a relay and advertises it.** On `helloData` from an `'R'` stream peer and no primary yet: `primaryS2Address = relay`, `publicPort/publicIP = relay's incomingPort/address`, pin it, force a keep-alive (`NetworkProtocol.cs:84-98`). Presence type stays `'C'`; presence address = relay `IP:port`. (Code comment: "TODO TODO do not set if directly connectable".)
3. **Sender finds QuIXI.** The app (same Core) runs `fetchFriendsPresence`: `getSectorNodes` for QuIXI's address prefix, then `getPresence2` to those sector nodes; `updatePresence`/keep-alive sets `friend.relayNode = presence address` (`C/…/CoreStreamProcessor.cs:2987-3057`; QuIXI's mirror handlers `NetworkProtocol.cs:478-538`).
4. **Sender delivers.** `PendingMessageProcessor`: if friend online → `StreamClientManager.connectTo(friend.relayNode)` and send `s2data` (`C/Streaming/PendingMessageProcessor.cs:436-470`); else keep in pending queue and re-fetch presence; optional push/"server" path for offline (`send_to_server`).
5. **Relay forwards** to the connected client whose presence wallet = recipient (`C/Network/NetworkServer.cs:385-422`; the relay binary itself is not in our clones).
6. **QuIXI receives** `s2data` (bypasses the network queue, `C/Network/CoreNetworkProtocol.cs:157-161`) → `ProtocolMessage.parseProtocolMessage` → `Node.streamProcessor.receiveData` (`NetworkProtocol.cs:145-149`) → Core `receiveData` (decrypt, group/owner logic, per-type checks) → QuIXI switch → MQ.
7. **Replies** go the same way in reverse (QuIXI connects out to the user's relay).

So the network is symmetric and relay-mediated: a phone and QuIXI are the same kind of node. Nothing "central" is required beyond the public relay/DLT network.

### 2.4 Inbound behaviour by message family

- **requestAdd/requestAdd2** (unencrypted, signed): Core verifies sig & address, creates Friend `RequestReceived` (allowed: `FriendList.init(..., true)` `Node.cs:89`), asks for nick (`C/…:1745-1879`). QuIXI publishes `RequestAdd2`, resubscribes, fetches presence. Acceptance needs `acceptContact` (the LED example auto-accepts via MQ+REST, `Examples/RasPi/LED/ixiAutoAccept.sh`). If the Friend already exists and is approved, Core re-sends acceptAdd automatically.
- **acceptAdd2**: Core finalises keys (`handleAcceptAdd2`), QuIXI publishes `AcceptAdd2`; then Core exchanges `keys2`, nick, avatar automatically.
- **Group messages** (`spixi_message.groupAddress != null`): only chat/chatStream/reaction/delete/read/received/leave/avatar/file*/app* allowed (`C/…:784-812`); group must exist locally and sender must be in `group.users` (`:818-832`). Non-owner: trusts `groupSenderAddress` only if the hop is the owner (`:879-892`). Owner (never QuIXI today): rewrites `groupSenderAddress` (hashed in blind mode) and re-sends to all (`:837-874`). QuIXI then stores under the **group** Friend and publishes `Chat` etc.; it also sends `msgReceived` to the group (fan-out) (`StreamProcessor.cs:197-200` with `friend` = group).
- **createGroup** from a contact: Core `JoinGroup(creator = sender)` — QuIXI becomes a member silently (no MQ topic) (`C/…:1572-1582`).
- **leave**: Core removes the member, or deletes the group if the owner left (`C/…:1600-1610`); no MQ topic.
- **Bot protocol from apps** (botAction/botGetMessages/unencrypted chat to a "bot"): dropped (C3). `botAction` sent encrypted would still fail `onBotAction` (sender not a bot, `C/…:2647-2651`).
- **QuIXI as client of a legacy bot**: supported by Core (acceptAddBot → bot mode → getBotInfo/channels/users/getMessages automatically, `C/…:2072-2098,2645-2736`; `NetworkProtocol.cs:133-139`). This is the inverse of what we need (QuIXI joining someone else's bot).
- **Temporary / Payment friends**: whitelisted types only (`C/…:897-952`).

### 2.5 What `sendSpixiMessage` can do in practice

It can put any code on the wire to an existing contact or group. Whether the receiver acts on it is the receiver's Core logic:
- `chat`(0), `chatStream`(53), `msgReaction`(34), `msgDelete`(33), `msgTyping`(35), `nick`(2), `avatar`(24), `appData`/`appProtocolData`, file codes: accepted by the app as from QuIXI.
- `createGroup`(52) with a valid `CreateGroupMessage` (hex): recipients join a group **owned by QuIXI's address**, but QuIXI has no group record → it drops all group traffic (C8). Not usable.
- `acceptAddBot`(19): accepted by the app only while its handshake status ≤1 (`C/…:2082-2085`); afterwards the app talks bot protocol unencrypted and QuIXI's Core drops it (C3). Not usable.
- `botAction`(32): the app rejects it unless the app holds QuIXI as a bot (`C/…:2647-2651`). Answers to `botGetMessages` cannot be produced meaningfully (requests never arrive).
- Custom 0xF0-0xFF: can be sent; the store app has no handler; QuIXI cannot receive them (not published).

### 2.6 Can QuIXI be a group owner?

No (C8). Core's automatic owner behaviour — relaying when `groupSenderAddress` is set or blind mode is on, hashing sender addresses in blind mode, and sending only to the owner when contacts are missing (`C/…:342-406,834-874`) — runs only on the node that holds the group Friend **and** is `users.getOwner()`. Today that is always the Spixi user who created the group (`S/Pages/Home/HomePage.xaml.cs:539-576`).

---

## 3. Can a server using QuIXI REST + MQ today …

Scenario that works today: a Spixi user who has QuIXI as an approved contact creates a group that includes QuIXI. QuIXI is a member; the creator's phone is the owner.

| Need | Answer | How / limits |
|---|---|---|
| (a) receive every chat message of a group | **Yes, as a member of a Core group; no for a legacy bot channel it hosts** | MQ `Chat` / `ChatStream` with `.data.groupAddress == <group>`. Limits: only messages after QuIXI joined; channel 0 only (`JoinGroup` creates no channels; `BotChannels.hasChannel(0)` is always true, `C/Streaming/Bot/Channels/BotChannels.cs:135-140`); members who are not QuIXI's contacts (and all members in blind mode) reach QuIXI only via the owner's phone relay, so delivery depends on that phone being online or on its pending queue; MQ is at-most-once and fire-and-forget → reconcile with `getLastMessages?address=<group>&count=N&channel=0`. No MQ event for join/leave. |
| (b) know who sent it | **Yes, with a rule; pseudonym only in blind mode** | Real sender = `.data.groupSenderAddress` if set (owner-relayed), else `.sender` (direct). In blind mode `groupSenderAddress` = `DeriveGroupAddress(member, randomId)` (`C/…:843`), a per-group hash QuIXI cannot reverse. Member list (non-blind) via `contacts` → group `users`. |
| (c) send to one member / all members | **All: yes. One: only if that member is QuIXI's own contact** | All: `sendChatMessage?address=<groupAddress>&channel=0&message=…` (or `sendChatStreamMessage`, `sendSpixiMessage`, not `sendAppData`'s multi-address) → Core fan-out to members it knows, or everything via the owner if any member is missing/blind (`C/…:342-413`). One: `sendChatMessage?address=<member>` — needs a Friend with a completed handshake; otherwise `addContact` and wait for the user to accept in the app. No "whisper inside the group". |
| (d) answer a member's request (e.g. history) | **Only as ordinary messages / mini-app data, not as protocol history** | Request arrives as a chat text (MQ `Chat`) or mini-app `AppProtocolData`/`AppData`. Reply with `sendChatMessage` / `sendAppData` to the member (if contact) or to the group (everyone sees it). History source: QuIXI's local store via `getLastMessages`. There is no Core-group history request the store app sends or understands (`botGetMessages` is bot-only and dropped, C3/C4), so replayed history shows up as new messages from QuIXI, not as back-filled messages from their original senders (sendSpixiMessage cannot set sender/id). |

---

## 4. Other defects seen while reading (QuIXI)

- `p2pTxMode`: value is lower-cased then compared with `"primaryAddress"` → never matches, throws (`Q/Meta/Config.cs:220-235`).
- `externalIp`, `serverPort` parsed, never used; README documents `testnetApiPort`, `walletNotify` which `readConfigFile` does not know (`Config.cs:294-400`).
- csproj `VersionPrefix 0.9.3.0` vs `Config.version qxc-0.9.4a`.
- `sendChatStreamMessage` NPE (see 2.1); `acceptContact` reports success when Core refused.
- MQTT fixed client id, RabbitMQ fanout, un-awaited publishes (see 2.2).

### dd2-spixi

# DD2 — How Spixi actually works (transport, bots, P2P groups)

Sources read (read-only):
- App: `/home/claude/work/Spixi` 0e85a4b8 spixi-0.9.22 (2026-06-16). Abbrev `S/` = `Spixi/Spixi/`.
- Core: `/home/claude/work/Ixian-Core` 1ff5435. Abbrev `C/`. The Core that matches 0.9.22 is xcore-0.9.8j (95fc725, 2026-06-16). After it, only `FriendList.cs`, `CoreConfig.cs` and unit tests changed (git log --since 2026-06-10), so every Core line cited below is the code the store app ships.
- S2 relay node (extra, to settle routing): cloned `https://github.com/ixian-platform/Ixian-S2` 6b4dfe6 xs2c-0.9.5e (2026-08-03) into scratchpad `Ixian-S2/`. Abbrev `S2/` = `Ixian-S2/IxianS2/`.
- Legacy bot: device `$HOME/mnt/Spixi-bot`, `git show HEAD:` (77c53f2). Abbrev `B/` = `SpixiBot/`.
- QuIXI touched only for C3: `/home/claude/work/QuIXI` fd2e0dc.

Bottom line first:
- Spixi is **decentralized in routing, not storage-free**. There is no central chat server. Discovery uses the signed presence list. Delivery goes over **one S2 relay hop** (the recipient's chosen S2 node), or over a direct socket when one exists. Offline delivery uses the sender's local retry queue **plus a central HTTP push/IPN service** (`ipn.ixian.io`). If our earlier text implied "centralized server", it was wrong for chat routing. It was partly right for offline storage (IPN).
- **C11: PARTLY TRUE.** Members *can send* to a bot through an S2 relay. They *cannot receive the bot's relayed channel traffic* through S2. The cause is the protocol format, not a Core limit. The app also actively opens a direct connection to the bot. Details in §2.
- **C9: TRUE, and stronger than stated.** A Core P2P group has no history transfer. In the 0.9.22 store app there is also no way at all to add a member after creation. Groups are capped at 10 participants on the receive side.
- **C3 (client side): PARTLY TRUE.** The app sends unencrypted, signed messages to bots. Core rejects unencrypted messages only when the sender is a *known non-bot friend*. Unknown senders pass. But Core's own `requestAdd2` handler turns the sender into a known non-bot friend, so the next unencrypted chat is rejected.
- **C12:** corrected model in §1.

---

## 1. Transport model (C12)

### Who is who
- Node types in presence: `C` client, `R` S2 relay, `M`/`H` DLT masters (`C/Presence/PresenceList.cs:40-44`).
- The app is a pure **outgoing** client. It never starts a listener: there are no `NetworkServer.` calls in `Spixi/`, and `IxianHandler.enableNetworkServer` defaults to false (`C/Meta/IxianNode.cs:147`). It still advertises `StreamCapabilities.Incoming|Outgoing|IPN|Apps|AppProtocols|GroupCapabilites` (`S/Meta/Node.cs:93`).
- Stream connections are managed by `StreamClientManager` → `NetworkClientManagerStream` (`S/Meta/Node.cs:90`, `C/Network/StreamClientManager.cs:34-41`). It keeps up to `maxConnectedStreamingNodes = 6` (`S/Meta/Config.cs:84`) and connects to a random `R` node when it has no primary (`C/Network/NetworkClientManagerStream.cs:29-79`).

### Step list: A sends a chat to B
1. **A picks a home S2 relay.** On the first `helloData` from an `R` node, A sets it as `primaryS2Address`, pins it, and sets `IxianHandler.publicIP/publicPort` to that **relay's** address (`S/Network/NetworkProtocol.cs:76-89`). `publicIP` feeds `PresenceList.myPublicAddress` (`C/Meta/IxianNode.cs:447-456`, `:470-478`).
2. **A announces presence.** Every `clientKeepAliveInterval = 100` s (`C/Meta/CoreConfig.cs:110`), A signs a KeepAlive with `hostName = myPublicAddress`, which is its relay's host:port (`C/Presence/PresenceList.cs:470-505`). A client only sends a KeepAlive while it is connected to that relay (`:566-571`). The KeepAlive goes to all `R` nodes and all stream clients (`:590-596`). So **a client's presence says "reach me via relay X"**, not "my IP".
3. **Sectors.** Each address has a `sectorPrefix = sha3_512Trunc(address,10)` (`C/Address/Address.cs:68-76`). Relays are placed in a prefix tree, randomized by a block hash (`C/Presence/RelaySectors.cs:26-80`). A asks DLT masters for B's sector nodes (`C/Network/CoreNetworkProtocol.cs:1239-1265`). It stores them in `friend.sectorNodes` (`S/Network/NetworkProtocol.cs:547-604`) and connects to its own sector's relays (`:594-597`).
4. **A finds B's relay.** `fetchFriendsPresence` sends `getPresence2` to B's sector nodes, or first connects to 1–2 of them (`C/Streaming/CoreStreamProcessor.cs:2987-3058`). The `updatePresence`/`keepAlivePresence` reply sets `friend.relayNode = Peer(pa.address, wallet=null)`, which is B's relay host:port (`S/Network/NetworkProtocol.cs:455-524`, lines 477 and 515). If A's chat screen is open, A connects to that host at once (`:480-483`, `:518-521`). `Node.updateFriendStatuses` marks B online when B's presence exists and `relayNode != null` (`S/Meta/Node.cs:418-456`).
5. **Encrypt.** Normal contacts do a PQ-hybrid handshake: requestAdd2 → acceptAdd2 → keys2, with ECDH + ML-KEM and HKDF to AES and ChaCha keys (`C/Streaming/CoreStreamProcessor.cs:1919-1971`, `:2221-2292`). Chat after the handshake is `spixi2` (AES then ChaCha with AAD) (`C/Streaming/MessageCrypto.cs:20-27`, `:126-133`; upgrade logic in `C/Streaming/PendingMessageProcessor.cs:373-417`). Handshake messages are `rsa2` and are signed (`:398-416`). Symmetric messages are authenticated by the AEAD key, not by a signature.
6. **Queue, then send.** `sendMessage` writes the message to the local `MsgQueue/<recipient>/` folder if `add_to_pending_messages` is set (`C/Streaming/PendingMessageProcessor.cs:286-317`). It then tries in this order (`:435-466`):
   (a) an existing *inbound* socket from B or from B's relay (`NetworkServer.getClient`; only nodes with a listener have these);
   (b) else `StreamClientManager.connectTo(relayNode.hostname)` plus `sendToClient(relayNode, s2data)`. This is the normal app path;
   (c) else any stream client whose server wallet == B, which covers a **direct connection to B** if one exists (`:464`).
   `CoreStreamProcessor.sendMessage` also pre-connects to B's relay (`C/Streaming/CoreStreamProcessor.cs:139-153`).
7. **S2 relays exactly one hop, by recipient address.** The S2 node checks `!isMyAddress(message.recipient)` → `NetworkServer.forwardMessage(message.recipient, s2data, bytes)` (`S2/Network/StreamProcessor.cs:41-64`). `forwardMessage` sends only to a **directly connected** endpoint whose `presence.wallet == recipient` (`C/Network/NetworkServer.cs:385-422`). If B is not connected, S2 returns a `StreamMessageCode.error` to A (`S2/Network/StreamProcessor.cs:58-62`; `C/Network/CoreNetworkProtocol.cs:1269-1287`). A then marks B offline, clears `relayNode` and sets `forcePush` (`C/Streaming/CoreStreamProcessor.cs:717-727`). S2 does not store messages and does not forward relay-to-relay.
8. **B receives.** `s2data` → `receiveData` (`S/Network/NetworkProtocol.cs:125-129`). If the sender was offline, B sets `relayNode` to the endpoint the message came in on (`S/Network/StreamProcessor.cs:212-223`). Chat triggers a `msgReceived` confirmation back to A (`:410-416`). That confirmation removes A's pending file (`C/Streaming/CoreStreamProcessor.cs:486-517`).
9. **Offline path (IPN).** If B is offline or the send failed, and B advertises `IPN`, A POSTs the **already-encrypted** StreamMessage to `https://ipn.ixian.io/v2/push.php` (`C/Streaming/PendingMessageProcessor.cs:481-526`; `C/Streaming/OfflinePushMessages.cs:45-83`; URL at `S/Meta/Config.cs:36`). B polls `fetch.php` from its main loop and feeds each blob into `receiveData`, then `remove.php` (`C/Streaming/OfflinePushMessages.cs:91-195`; `S/Meta/Node.cs:325-328`). A also keeps the message in its local queue and retries every 2.5 s until confirmed or 5 days pass (`C/Streaming/PendingMessageProcessor.cs:572-597`, `:319-335`; `C/Meta/CoreConfig.cs:227`). On expiry the message is marked as an error (`S/Network/SpixiPendingMessageProcessor.cs:25-35`).

### Who stores what
| Party | Stores |
|---|---|
| Sender device | Pending queue `MsgQueue/<addr>/` until `msgReceived` or 5 days (`C/Streaming/PendingMessageProcessor.cs:46,288-312`) |
| Recipient device | Chat history per friend/channel (`C/Streaming/Friends/Friend.cs:522-545`) |
| S2 relay | Nothing. It forwards or returns an error (`S2/Network/StreamProcessor.cs:41-64`) |
| IPN service (central, Ixian-run HTTP) | Encrypted StreamMessage blobs keyed by recipient tag, until fetched (`C/Streaming/OfflinePushMessages.cs:63-64,120,185`) |
| DLT masters / relays | Presence list (signed KeepAlives) and sector map |

**Correction to "centralized server" thinking.** Routing is peer-to-relay-to-peer. Relays are interchangeable, chosen by sector, and stateless. The single central component is the IPN push/offline store. It is **disabled for bots** (`C/Streaming/PendingMessageProcessor.cs:486-490`).

---

## 2. Bots / channels: how the app adds and reaches a bot (C11)

### Add
- **Any address can turn out to be a bot.** The user adds it like a normal contact (`S/Pages/Contacts/ContactNewPage.xaml.cs:195-201`), or the onboarding "join" button adds the hard-coded official bot `419jmKRK…` "Spixi Group Chat" (`S/Pages/Home/HomePage.xaml.cs:598-613`, `:642-649`; `S/Resources/Raw/html/onboarding.html:36`).
- The app sends `requestAdd2`, unencrypted and signed (`C/Streaming/CoreStreamProcessor.cs:2481-2507`).
- If the peer answers `acceptAddBot`, Core calls `setBotMode()` (bot=true, plus users/groups/channels stores). It then sends a nick and `getInfo` (`C/Streaming/CoreStreamProcessor.cs:2072-2098`; `C/Streaming/Friends/Friend.cs:250-265`). The UI converts the chat (`S/Network/StreamProcessor.cs:366-377`).

### Connect
- **Direct, on purpose.** On every main-loop tick (2.5 s), `connectToBotNodes()` calls `StreamClientManager.connectTo(bot.relayNode.hostname, bot.walletAddress)` (`S/Meta/Node.cs:293-311`, `:362`). Passing the bot's wallet makes the hello check fail with `addressMismatch` when the host is not the bot itself (`C/Network/CoreNetworkProtocol.cs:339-345`). So this call can only succeed against the bot's own listener.
- On a direct `helloData` from a `C` node that is a known bot, the app sends `getInfo` (`S/Network/NetworkProtocol.cs:106-113`).
- The legacy bot advertises its **own** IP:port with a listener: `PresenceList.init(publicIP, Config.serverPort, 'C')` and `NetworkServer.beginNetworkOperations()` (`B/Meta/Node.cs:56,261,267`).

### Send chat to the bot
- `sendSpixiMessage`: for a bot, `encryptionType = none`, signed with the primary key (`C/Streaming/CoreStreamProcessor.cs:314-318`).
- `sendMessage` forces `send_to_server=false`, so there is no IPN for bots (`:124-137`).
- The pending processor skips a bot while `!online` (`C/Streaming/PendingMessageProcessor.cs:223-226`). It does not upgrade encryption for a bot without both keys (`:375-395`).
- Transport is the generic step 6: inbound socket, else `connectTo(relayNode.hostname, wallet=null)`, else any client with server wallet == bot (`:440-466`). Because this path uses `walletAddress=null` from presence (`S/Network/NetworkProtocol.cs:477,515`), **member → bot can work through an S2 relay** if the bot's presence names a relay (client-mode bot). The S2 routes by recipient = bot (`S2/Network/StreamProcessor.cs:58`).

### botGetMessages (history cursor)
- getInfo → bot replies `info` → app sends getGroups, getUsers (<500 users), getChannels (`C/Streaming/CoreStreamProcessor.cs:2676-2708`).
- For each `channel` reply the app sends `botGetMessages(lastReceivedMessageId[channel])`, unencrypted, no pending (`:2660-2673`, `:2553-2566`).
- The legacy bot answers by re-sending every stored message after that id (`B/Messages/Messages.cs:196-220`), using `forwardMessage(recipient=member)` on the direct socket (`B/Network/StreamProcessor.cs:607-621`).
- This is triggered on add and on **each direct re-connect** (`S/Network/NetworkProtocol.cs:106-113`).

### Receive relayed channel traffic
- The bot re-broadcasts the **original raw bytes** of a member's message (`B/Network/StreamProcessor.cs:~410-418`: `NetworkServer.forwardMessage(ProtocolMessageCode.s2data, raw_message)` to all connected sockets). Those bytes keep `recipient = bot`, `sender = author`.
- The app recognizes channel traffic **only** by `FriendList.getFriend(message.recipient)` being a bot friend. It then sets `group_sender_address = sender` and `sender_address = bot` (`C/Streaming/CoreStreamProcessor.cs:667-683`).
- An S2 relay routes by `message.recipient` (`S2/Network/StreamProcessor.cs:41-58`). A message whose recipient is the bot is therefore routed **back to the bot**, never to a member.
- The app's other group path (`spixi_message.groupAddress`) requires `FriendType.Group` (`C/Streaming/GroupChat.cs:120-140`), and bot friends are `FriendType.Normal`+`bot`. So it cannot carry bot-channel traffic either.
- Side finding: for bot-relayed `chat`, signature verification is **commented out**. Members trust the bot for authorship of chat (`C/Streaming/CoreStreamProcessor.cs:969-986`). Nick, avatar and reaction from the bot path are verified against the bot's user list (`:1015-1024`, `:1079-1088`, `:1377-1386`).

### Verdict C11: PARTLY TRUE
- "Members cannot reach a bot through S2" is **false as stated**. The member → bot direction uses the generic presence/relay path and can transit one S2 hop.
- The true part: with the current protocol, **bot → member delivery of channel traffic needs a direct socket from the member to the bot.** Relayed messages are addressed `recipient=bot`, and S2 routes by recipient. The app also hard-wires direct connects to the bot (`S/Meta/Node.cs:305`) and starts history sync only on a direct hello (`S/Network/NetworkProtocol.cs:106-113`).
- So a bot host must be **directly reachable at the IP:port in its presence**.
- The bot's own addressed replies (acceptAddBot, botAction, pubKey, nick; `recipient=member`) *would* route via S2. Only the relay of other members' messages cannot.
- Correct statement: "Bot channels as implemented require members to hold a direct connection to the bot's advertised IP:port to receive channel traffic and history. Member-to-bot sends can go through an S2 relay. The cause is the message format (relayed messages keep `recipient=bot`), not Core transport."

---

## 3. Core P2P groups (C9)

### Model
- **Address.** `DeriveGroupAddress(creator, randomId16)` = version-1 virtual address (`C/Streaming/GroupChat.cs:13-25`). Only the creator can mint a given group address: the receiver derives it from the sender's pubkey (`C/Streaming/CoreStreamProcessor.cs:1572-1582`).
- **Create.** `CreateGroup` makes a `FriendType.Group` friend, adds the creator as first user, and adds each participant. **Each participant must already be a contact** or it throws (`C/Streaming/GroupChat.cs:27-60`). `BotInfo.admin = true` for the creator (`:56`). The app then sends `createGroup`, encrypted, to each participant through the group fan-out (`S/Pages/Home/HomePage.xaml.cs:559-574`; `C/Streaming/CoreStreamProcessor.cs:337-340`).
- **Join = auto-accept.** On `createGroup` from a contact, `JoinGroup` creates or updates the group with no user prompt. It **clears the user list and replaces it**, has replay protection by timestamp, and sets `admin=false` (`C/Streaming/GroupChat.cs:62-107`; call site `C/Streaming/CoreStreamProcessor.cs:1574-1576`).
- **Size cap.** The receive-side parser throws if participants > 10 or channels > 10 (`C/Streaming/Models/CreateGroupMessage.cs:58-62`, `:83-87`). The exception is caught and logged (`C/Streaming/CoreStreamProcessor.cs:1593-1596`). The creator side has no matching check (`C/Streaming/GroupChat.cs:27-60`). So **max 10 invitees + owner**.
- **Membership changes.** `GroupChat.AddParticipant/RemoveParticipant` exist but are **instance methods on a class with a private constructor, and nothing calls them** (`C/Streaming/GroupChat.cs:11,109-118`; grep finds no callers in Spixi or Core). The only change paths:
  - `leave`: a member is removed; if the **owner** leaves, every member deletes the group (`C/Streaming/CoreStreamProcessor.cs:1584-1586`, `:1600-1610`).
  - re-sending `createGroup`: no UI does this.
- **Allowed in-group message types:** chat, chatStream, reaction, delete, read, received, leave, avatar, file*, app*. Anything else that carries `groupAddress` is rejected (`C/Streaming/CoreStreamProcessor.cs:784-812`). The sender must be in the member list (`GroupChat.ValidateAndGetGroup`, `C/Streaming/GroupChat.cs:120-140`).

### Delivery and owner role
- **Normal mode, sender knows every member as a contact.** The sender fans out one 1:1 encrypted message per member (pending + IPN each). The owner is not involved (`C/Streaming/CoreStreamProcessor.cs:354-413`). This is fully peer-to-peer over S2.
- **Missing contact.** If the sender lacks any member as a contact, it sends **only to the owner** with `groupSenderAddress = self`. The owner re-fans-out (`C/Streaming/CoreStreamProcessor.cs:395-407`, `:834-874`).
- **Members trust `groupSenderAddress` only when the message comes from the owner** (`C/Streaming/CoreStreamProcessor.cs:875-893`).
- **Blind mode (`hideParticipantAddresses`).**
  - Non-owners send only to the owner (`:342-353`).
  - The owner rewrites the author to `DeriveGroupAddress(author, randomId)` before forwarding (`:840-844`).
  - The invite carries only hashed participant addresses (`C/Streaming/Models/CreateGroupMessage.cs:115-125`).
  - The UI blocks file send and accept in blind mode (`S/Pages/Chat/SingleChatPage.xaml.cs:650-656`, `:731-739`).
- **Owner offline.**
  - Normal mode with full contacts: no effect.
  - Blind or missing-contact mode: messages wait in the sender's pending queue and in IPN for the owner (5-day expiry). When the owner returns, its receive path forwards them (forwarding runs inside `receiveData`, so it also runs for IPN-fetched blobs: `C/Streaming/OfflinePushMessages.cs:160`).
  - So the result is delay, not loss, up to 5 days. Owner gone for good means the group is dead in those modes. Owner `leave` deletes the group for all.

### Late joiner and history: every candidate path checked
| Candidate | Finding |
|---|---|
| Join message | `CreateGroupMessage` = randomId, name, blind flag, participants, channels. **No messages or cursor** (`C/Streaming/Models/CreateGroupMessage.cs:24-28`) |
| `botGetMessages` in group | Not in the allowed group types → rejected (`C/Streaming/CoreStreamProcessor.cs:784-812`). Only sent to bots on a `channel` botAction (`:2660-2673`), and `onBotAction` requires `bot.bot` (`:2647-2651`) |
| Owner or member re-sends history | No code. Owner forwarding only handles live incoming messages (`:834-874`) |
| Pending/IPN | Only messages addressed to that member at send time. Fan-out uses the member list *at send time* (`:354-413`) |
| Add member later | No API or UI caller (see Membership changes) |
| App group-history UI | None. The chat page loads local history only; groups reuse the bot chat modes 1/2 (`S/Pages/Chat/SingleChatPage.xaml.cs:494-547`) |

**Verdict C9: TRUE.** A Core P2P group gives a late joiner no history. In 0.9.22 there is also no supported way to join late at all. Extra limits worth recording:
- ≤10 invitees (receive-side cap);
- every invitee must be the owner's contact;
- auto-join without consent;
- owner-leave deletes the group for everyone.

---

## 4. What the store app 0.9.22 exposes in UI

Both models are exposed.

**Bot channels**
- Onboarding "join official group chat" (`S/Resources/Raw/html/onboarding.html:36` → `S/Pages/Home/OnboardPage.xaml.cs:36-38` → `S/Pages/Home/HomePage.xaml.cs:642-649`, `:598-613`).
- Home `ixian:joinBot` (`S/Pages/Home/HomePage.xaml.cs:394-397`).
- Any contact that answers `acceptAddBot` (`S/Network/StreamProcessor.cs:366-377`).
- Chat mode 3 (`S/Pages/Chat/SingleChatPage.xaml.cs:494-497`). Kick/ban are bot actions (`:909-917`). Leave sets `pendingDeletion` and sends leave (`:293-310`).

**P2P groups**
- Home "+"/FAB → `ixian:newchat` (`S/Resources/Raw/html/index.html:61,71,389`) → `WalletRecipientPage(multiContactMode=true)` (`S/Pages/Home/HomePage.xaml.cs:215-218`, `:525-533`).
- Selecting ≥2 contacts shows "New group" (`S/Resources/Raw/html/wallet_recipient.html:68`, `:293-312`). The modal asks for name, avatar and a blind-mode switch (`:91-130`) → `HandlePickSucceeded` → `GroupChat.CreateGroup` + `createGroup` (`S/Pages/Home/HomePage.xaml.cs:540-575`).
- Only contacts with `GroupCapabilites` that are not bots are selectable (`S/Pages/Wallet/WalletRecipientPage.xaml.cs:211-224`; JS `wallet_recipient.html:251`).
- Chat modes 1 (open) and 2 (blind) (`S/Pages/Chat/SingleChatPage.xaml.cs:498-508`). Leave = `sendLeave` + remove (`:298-302`).
- There is **no "add member" UI** for an existing group.

---

## 5. Any designed role for a "service node" / QuIXI in groups?

There is **no explicit service-node role** in Core, the app or S2. I grepped for service node, group server and history/sync in `Streaming/`, `Network/` and the app network/meta folders. Nothing matched. What does exist:
- **The P2P group owner *is* the relay/hub role**, as plain Core code. The owner forwards, rewrites authors in blind mode, and is trusted for `groupSenderAddress` (`C/Streaming/CoreStreamProcessor.cs:834-893`). Any Core-based node (QuIXI included) runs this code when it is the owner. A QuIXI owner would have the limits above: ≤10, contacts only, no history, no add-member, IPN is the only offline buffer.
- Groups reuse bot data structures: `BotInfo`, `BotUsers`, `BotChannels`, the `admin` flag (`C/Streaming/GroupChat.cs:56,103`; `C/Streaming/Friends/Friend.cs:256-265`). `StreamCapabilities.GroupCapabilites = 32` means "sharing user list and bot actions". A `Channels = 64` capability is still a TODO (`C/Streaming/CoreStreamProcessor.cs:40-45`).
- `CreateGroupMessage` carries a `channels` list (`C/Streaming/Models/CreateGroupMessage.cs:27,83-97`), but `JoinGroup` ignores it (`C/Streaming/GroupChat.cs:62`; call `C/Streaming/CoreStreamProcessor.cs:1575`). This hints at planned multi-channel groups.
- `ISectorProvider` lets a node supply sector nodes (`C/Streaming/ISectorProvider.cs:17-21`; injected `C/Streaming/CoreStreamProcessor.cs:82-94`). `IXISocket` opens ephemeral secure sessions via the peer's relay, used for payments (`C/Streaming/IXISocket.cs:317-389`; `C/Streaming/CoreStreamProcessor.cs:3307-3343`). Neither is group-specific.
- The legacy bot (and the bot-channel protocol) remains the only design with server-side history (`B/Messages/Messages.cs:196-220`) and >10 members. It depends on direct sockets (§2).

---

## C3 from the client side (and Core receive)
- **App → bot is unencrypted + signed.** Covers chat and data (`C/Streaming/CoreStreamProcessor.cs:314-318`), nick and avatar (`:2306-2310`, `:2348-2352`), msgReport (`:2870-2874`). `getInfo`/`getChannels`/`getUsers`/`getGroups`/`botGetMessages`/`requestBotUser` are `none` and **unsigned** (`:2553-2638`, `:2462-2479`). `sendBotAction` signs only when `sign=true` (`:2826-2850`).
- **Core receive filter.** If `friend != null && encryptionType == none && !friend.bot`, everything except requestAdd/requestAdd2/acceptAddBot is rejected (`C/Streaming/CoreStreamProcessor.cs:764-782`). If the sender is **unknown** (`friend == null`) the filter is skipped. Separately, a message whose `recipient` is a known non-bot friend is rejected (`:667-683`).
- **The trap for a Core-based bot host.** The app's join starts with `requestAdd2`. Core's `handleRequestAdd2` adds the sender as `FriendType.Normal` (not bot) when `allowAddRequests` is on (`:1829-1838`). After that, the user's unencrypted chats hit the reject at `:777`. QuIXI calls `base.receiveData` first, so it inherits this filter (`QuIXI/QuIXI/Network/StreamProcessor.cs:20-22`).
- **Verdict C3: PARTLY TRUE.** The rejection is real for senders the host knows as normal friends, which Core's own add handler creates. It does not apply to unknown senders.

## Side findings (not asked, worth a ticket)
- `StreamClientManager.getClient(Address,bool)` calls itself: infinite recursion (`C/Network/StreamClientManager.cs:118-121`). It is reached from `leaveConfirmed` on a bot pending deletion (`C/Streaming/CoreStreamProcessor.cs:1408`), so a stack overflow is likely.
- `processMessage` calls `onMessageExpired` (which removes the message) and then still sends it (`C/Streaming/PendingMessageProcessor.cs:319-335`).
- Bot-relayed chat authorship is not verified (`C/Streaming/CoreStreamProcessor.cs:969-986`).

### dd3-middleware

# DD3: QuIXI as middleware with a group server behind it: what works in source today, and what is missing

Read-only source walk. Nothing was built or run (D-019).

**Sources**
- QuIXI `fd2e0dc` (qxc-0.9.4a).
- Ixian-Core `1ff5435` (v0.9.8k).
- Spixi `0e85a4b8` (spixi-0.9.22).
- Store app 0.9.22 was built against Core **v0.9.8j** (`95fc725`, same day). Between v0.9.8j and HEAD, `Streaming/` and `Network/` differ in only one file, `Friends/FriendList.cs`. That change is local (sender-address handling), not on the wire. The protocol below is therefore the store app's protocol.
- Extra source: Ixian-S2 `6b4dfe6` (xs2c-0.9.5e), cloned to the scratchpad. It shows how relays route `s2data`.
- Legacy bot: Spixi-bot `HEAD`.

Paths below are relative to their repository. QuIXI paths start at `QuIXI/QuIXI/`.

---

## 0. Facts that decide everything

| # | Fact | Evidence |
|---|---|---|
| F1 | QuIXI reaches the network through an S2 relay. It advertises **the relay's** IP:port as its own presence address. Apps reach QuIXI through that relay. No direct connection is needed for app → QuIXI. | `Network/NetworkProtocol.cs:84-96` (sets `IxianHandler.publicIP/publicPort` to the primary S2), `Meta/Node.cs:191` (`PresenceList.init(publicIP, 0, 'C')`). App side: the presence address becomes `friend.relayNode` (Spixi `Network/NetworkProtocol.cs:466-485`). Sending goes through `StreamClientManager.connectTo(relayNode)` (Core `Streaming/PendingMessageProcessor.cs:457-465`). |
| F2 | An S2 relay forwards `s2data` **only by `message.recipient`**, and only to a client that is connected to that relay. | Ixian-S2 `IxianS2/Network/StreamProcessor.cs:41-65`. Core `Network/NetworkServer.cs:385-421`. |
| F3 | In the bot protocol, the app identifies the author of a channel message as follows. The message is the **original member-signed StreamMessage with `recipient = bot`**. The app sees `recipient` = its bot friend and takes `sender` as the group sender. There is no other attribution path for a bot friend. | Core `Streaming/CoreStreamProcessor.cs:667-683`. `spixi_message.groupSenderAddress` is used only when `groupAddress` is set, and that path needs a `FriendType.Group` (`:784-832`). |
| F4 | F2 + F3 together: a bot **cannot relay member A's message to member B through an S2 relay**. The relay would route it to `recipient` = the bot itself. The legacy bot works because members open a **direct TCP connection to the bot**. The bot pushes raw bytes with `NetworkServer.forwardMessage`. | Legacy `SpixiBot/Network/StreamProcessor.cs:418, 607-623`. Legacy `Meta/Node.cs:56, 66-67, 72, 261 (PresenceList.init(publicIP, serverPort,'C')), 267 (NetworkServer.beginNetworkOperations)`. App: on a direct hello from a bot it sends `getInfo` (Spixi `Network/NetworkProtocol.cs:108-110`). |
| F5 | QuIXI has no inbound listener. `serverPort`, `externalIp`, `exposePublicIP` and `maximumStreamClients` are parsed or declared but **never used**. `isAcceptingConnections()` returns false. | `Meta/Config.cs:23,33,60,76` (grep: no other use). `Meta/Node.cs:394-398`. |
| F6 | Core's receive path drops unencrypted messages from a known non-bot friend, except `requestAdd`, `requestAdd2` and `acceptAddBot`. A bot member sends everything unencrypted+signed. | Core `CoreStreamProcessor.cs:764-782` (receive), `:314-318` (send to bot). |
| F7 | Core's `botAction` handler is the **client** side only. On QuIXI, a member's `getInfo`/`getChannels`/... is rejected: "onBotAction for a non-bot". It is never published to MQ. `botGetMessages` reaches QuIXI's `default:` branch and is only logged. | Core `CoreStreamProcessor.cs:1338-1347, 2645-2651`. QuIXI `Network/StreamProcessor.cs:161-163, 288-290`. |
| F8 | In a Core P2P group, **the owner relays automatically inside Core**. This happens when a member uses blind mode (`hideParticipantAddresses`) or lacks some members as contacts. A member then sends only to the owner. The owner re-encrypts the message to every member that is in its FriendList. | Members: `CoreStreamProcessor.cs:342-353, 395-407`. Owner: `:834-874` (via `sendGroupSpixiMessage` `:323-413`). |
| F9 | The QuIXI MQ JSON of a received message has the decrypted SpixiMessage, including `groupAddress` and `groupSenderAddress`. The JSON also has `StreamMessage.sender`, which is the real member address on the owner. | Core `Streaming/StreamMessage.cs:33-79`. |
| F10 | QuIXI REST also accepts JSON-RPC POST bodies, not only GET query strings. QuIXI never calls `SubscribeAsync` on its MQ, so MQ is outbound only. Commands go through REST. | Core `API/GenericAPIServer.cs:232-243`. QuIXI `MQ/IMessageQueue.cs:81` (no callers outside `MQ/`). |
| F11 | QuIXI REST `sendSpixiMessage` can send **any** SpixiMessageCode to an existing Friend, with a hex payload. It cannot set `groupAddress`, `groupSenderAddress`, message `id`, `timestamp` or `encryptionType`. | `API/APIServer.cs:280-356` (`new SpixiMessage(type, data, channel)` at `:347`). |

---

## Model A: Spixi bot channel protocol, with QuIXI as the bot address

### S1. Bot identity is published
- **Works today:** QuIXI has a wallet address and sends presence keepalives (`Meta/Node.cs:191,199`). An app can add that address.
- **Missing:** The app gets the bot's name, channels and groups from `botAction` replies (`info`, `channel`, `user`, `groups`). QuIXI cannot receive the requests (F6, F7), and REST cannot send unencrypted+signed replies (F11, and see S2). → **QuIXI change.**

### S2. A member joins (app UI: add contact by address/QR, or the onboarding "join group chat", Spixi `Pages/Home/HomePage.xaml.cs:598-614`)
1. The app sends `requestAdd2`, unencrypted+signed (Core `sendContactRequest`, `CoreStreamProcessor.cs:2481-2508`). It reaches QuIXI through the relay (F1). **Works today.**
2. QuIXI Core `handleRequestAdd2` creates a `Normal` Friend in state RequestReceived (`:1810-1852`; `allowAddRequests=true`, `Meta/Node.cs:89`). QuIXI publishes MQ `RequestAdd2` (`Network/StreamProcessor.cs:127-135`). **Works today.**
3. The app expects **`acceptAddBot`** (code 19). Its payload becomes `aesKey`, and the app switches to bot mode (`:2072-2098`).
   - REST `sendSpixiMessage(type=19)` builds a StreamMessage with the default `spixi1/2` encryption (`StreamMessage.cs:153-157`).
   - The Friend has no symmetric keys, so the pending processor fails to encrypt and silently drops the message (`PendingMessageProcessor.cs:396-412`).
   - REST `acceptContact` sends `acceptAdd2` instead. That makes QuIXI a normal 1:1 contact, not a bot. → **QuIXI change.** Add an `encryptionType` (`none`/`rsa2`) parameter, or a dedicated `botAccept`: ~10–20 lines.
4. After the handshake, the app sends `nick`, `botAction getInfo`, `getChannels`, `getUsers` and `getGroups`, all unencrypted+signed. QuIXI Core drops all of them (F6, F7). → **QuIXI change.** QuIXI needs a "bot mode" receive path that bypasses `CoreStreamProcessor` for members. Design it like the legacy bot: verify the signature, then publish to MQ (raw bytes + parsed type/data) for the server, or answer in-process. ~80–120 lines (pass-through), or ~800+ (in-process port of legacy `StreamProcessor.cs`, 796 lines).

### S3. A member posts
- App → QuIXI goes through the relay: **works** (F1). QuIXI Core accepts unencrypted chat only if the member is unknown or a bot (F6). → QuIXI change (same as S2.4).
- **Relay to the others:** the message must reach B as A's original bytes with `recipient = bot` (F3). That is impossible through an S2 relay (F2, F4). → **QuIXI change:**
  1. Run an inbound listener: `enableNetworkServer`, `configureNetwork(externalIp, serverPort)`, `PresenceList.init(publicIP, serverPort, 'C')`, `NetworkServer.begin/stopNetworkOperations`, `isAcceptingConnections=true`, wire `maximumStreamClients` → `CoreConfig.maximumServer*`.
  2. **Stop** advertising the relay as own address (`Network/NetworkProtocol.cs:84-96`).
  3. Add REST `botForward(raw, recipients|all)` → `NetworkServer.forwardMessage`.

  Size: ~40–60 lines (listener and presence) + ~30 lines (forward REST). This also needs a public IP and an open inbound port (operations).
- Fallback that needs no listener: QuIXI re-sends the text as its **own** message. Every post then shows the bot as author (F3). Attribution is lost; that is a product change, not a protocol change.
- No receipt fan-out: the legacy bot drops `msgReceived`/`msgRead` (legacy `StreamProcessor.cs:166-176`). Cost is O(N) per post.

### S4. A member is offline and comes back
- The app does not queue for an offline bot (`PendingMessageProcessor.cs:223-226`; `send_to_server=false` for bots, `CoreStreamProcessor.cs:124-137`).
- On reconnect, the app opens a direct connection (`Spixi Network/NetworkProtocol.cs:108-110`) and sends `getInfo`. The bot answers `info`. Each `channel` reply makes the app send `botGetMessages(channel, lastReceivedId)` (`CoreStreamProcessor.cs:2660-2673, 2553-2566`). The bot replays everything after that id as original bytes (legacy `Messages.cs:196-219`).
- **Needs:** S2.4 receive path + S3 listener + a REST to send stored raw messages (the same `botForward`). The server stores the raw bytes it got from MQ. No extra QuIXI code beyond S2/S3.

### S5. A new member joins late and must see earlier messages
- **The app already asks.** `botGetMessages` with `lastReceivedId = null` → full history from the start (`:2663-2672`). This is the bot protocol's native late-joiner path.
- QuIXI cannot see the request today (F7, `default:` at `Network/StreamProcessor.cs:288-290`). The server cannot answer with the needed `recipient=bot` raw bytes through a relay (F4).
- **Needs:** S2.4 (publish `botGetMessages` to MQ) + S3 (listener + `botForward`). With these, the server answers through QuIXI.

### S6. Admin deletes a message / removes a member
- **Delete:** the legacy bot broadcasts a bot-signed `msgDelete` with `recipient = sender = bot` (legacy `StreamProcessor.cs:301-327`). The app verifies the bot signature for bot `msgDelete` (`CoreStreamProcessor.cs:1349-1354`). **Needs:** S3 (direct push) + a REST to send a bot-signed unencrypted message (~40–50 lines, `botSend`).
- **Remove:** `botAction kickUser`/`banUser` to the member. The app shows "kicked"/"banned" (Spixi `Network/StreamProcessor.cs:790-808`). The server enforces by ignoring the member and no longer forwarding. **Needs:** `botSend`.
- Roles and admin rights live in the server. The app reads groups and roles through `getGroups`/`getUsers` (served by the server through `botSend`).

### S7. Scale: 1,000 members
- No Friend record per member if QuIXI bypasses Core for members. The legacy bot used one `BotUsers` file.
- Delivery is O(N) per post, **only to currently connected members**. Each online member holds a TCP connection to QuIXI. `CoreConfig.maximumServerClients=200` by default (`Meta/CoreConfig.cs:137`); legacy raised it to 10,000 (legacy `Config.cs:53`, `Node.cs:66-67`).
- The app fetches the user list only if `userCount < 500` (`CoreStreamProcessor.cs:2687`). Above that, it resolves users on demand (`FriendList.cs:219-228` → `requestBotUser`). The protocol is designed for this.
- History is pulled on reconnect. There is no per-member pending queue on the bot.

---

## Model B: Core P2P group (`FriendType.Group`), with QuIXI as the owner

### S1. The group is created
- **Not possible through REST today.** No endpoint calls `GroupChat.CreateGroup` (the app does it in `Pages/Home/HomePage.xaml.cs:540-575`).
- The server could push `createGroup` (52) bytes to members with REST `sendSpixiMessage`. Members would join the group, whose address derives from QuIXI + randomId (`GroupChat.cs:62-107`). But QuIXI itself has no group record. Every member message to the group is then dropped by `ValidateAndGetGroup` (`CoreStreamProcessor.cs:818-832`).
- → **QuIXI change:** REST `createGroup(name, blind)` → `GroupChat.CreateGroup(self, {}, name, blind)` (participants must already be Friends, `GroupChat.cs:47-51`; an empty list is fine). ~30–40 lines.

### S2. A member joins (app UI: add QuIXI as a contact; the app has no "join group" UI, groups arrive by push)
1. The app sends `requestAdd2` → QuIXI MQ `RequestAdd2` → the server calls REST `acceptContact` → `sendAcceptAdd2` → full `keys2` handshake. **Works today** (`Network/StreamProcessor.cs:127-135`; `API/APIServer.cs:116-138`; Core `:1810-1879, 1973-2008`).
2. The owner adds the member: `group.users.setUser(BotContact(pubKey))` + send `createGroup` to that member. → **QuIXI change:** REST `groupAddMember`/`groupRemoveMember`. `GroupChat.AddParticipant/RemoveParticipant` are instance methods and unused (`GroupChat.cs:109-118`); call `users.setUser/delUser` directly. ~40–50 lines.
3. The member's app auto-joins on `createGroup` from a Friend, with no prompt (`CoreStreamProcessor.cs:1572-1582`; Spixi `Network/StreamProcessor.cs:527-531`).
   - **Limit:** `CreateGroupMessage` refuses more than **10 participants** (`Models/CreateGroupMessage.cs:58-61`).
   - Each `createGroup` **replaces** the member's user list (`GroupChat.cs:86`).
   - Workable only in **blind mode**: members need only the owner in their list. The owner keeps the full list locally.
4. MQ: the server learns of the join from `RequestAdd2` plus its own REST call. `createGroup` itself is not published (falls to `default:`).

### S3. A member posts
- The app sends to the owner only (blind mode, `CoreStreamProcessor.cs:342-353`), encrypted with the QuIXI keys.
- QuIXI Core decrypts, validates membership and **relays automatically** to all other members (`:834-874`). The relay sets `groupSenderAddress` = the derived address (`:843`). Members trust it because it comes from the owner (`:879-892`). **Works today, once S1/S2 exist.**
- The message is then stored on QuIXI (`Network/StreamProcessor.cs:192-201` → `Meta/Node.cs:502-533`) and published as MQ `Chat`. The JSON has `groupAddress` and the real `sender` (F9). **Works today.**
- **The server cannot veto.** The relay happens inside `base.receiveData`, before QuIXI's override sees the result. Pre-moderation needs a QuIXI pre-filter (S6) or a Core change.
- The server can post as owner today with REST `sendChatMessage`/`sendSpixiMessage` to the **group address**. This fans out through `sendGroupSpixiMessage` (`API/APIServer.cs:163-203, 280-356`).

### S4. A member is offline and comes back
- The owner relay uses `add_to_pending_messages=true` for chat (`:854-863`). QuIXI stores one pending file per recipient per message (`PendingMessage.cs:94-97`) and retries with presence lookups (`PendingMessageProcessor.cs:207-261`). **Works today.**
- **Limits:**
  - No IPN/push. `ICPendingMessageProcessor(..., false)`, `Meta/Node.cs:79`.
  - Messages expire after **5 days** (`Meta/CoreConfig.cs:227`). On expiry they are removed and published as MQ `MessageExpired` (`Network/ICPendingMessageProcessor.cs:22-27`).
  - After that, the server must replay (S5 mechanism).

### S5. A new member joins later and must see earlier messages
- **The app does not ask.** It never sends a history request for a `FriendType.Group`; `botGetMessages` is sent only to bot friends (`:2553-2566, 2672`). The only path is a **server push**.
- Existing REST cannot do it (F11). To the member address, the message lands as a 1:1 message from QuIXI. To the group address, it goes to everyone and is attributed to the owner.
- → **QuIXI change:** REST `sendGroupMessageTo(group, recipient, senderAddress, messageId, timestamp, text, channel)`. It builds `SpixiMessage(chat, ..., groupAddress, groupSenderAddress)` (ctor `SpixiMessage.cs:89`) and a StreamMessage with the original `id`/`timestamp` (public field, `StreamMessage.cs:134`). It sends with `CoreStreamProcessor.sendMessage(memberFriend, ...)`. ~50–70 lines.
- App behaviour, by source:
  - Accepted as owner-relayed (`:879-892`).
  - Old timestamps (< group added time) are marked read, so there is no unread storm (`FriendList.cs:331-339`).
  - Messages are **appended** in arrival order, not sorted (`FriendList.cs:326`). Replay must finish before live traffic interleaves.

### S6. Admin deletes a message / removes a member
- **Admin delete:** REST `sendSpixiMessage(address=group, type=33, data=msgIdHex)` → fan-out from the owner → `handleMsgDelete` (`:1349-1366`). **Works today** (after S1).
- **Risk:** Core has **no authorization** on group deletes. `Friend.deleteMessage` blanks any id (`Friend.cs:949-979`), and the owner relays `msgDelete` from any member (`:857`). Any member can delete anyone's message. A QuIXI-only fix needs a pre-filter (below).
- **Remove member:** `users.delUser` on QuIXI. Later posts by that member are dropped (`:818-832`). To remove the group from the member's app, send `leave` (37) **with `groupAddress`** to that member only. `handleLeave` then deletes the group when the sender is the owner (`:1600-1610`). Needs a `groupAddress` parameter on a send REST. ~10–20 lines (with S2.2).
- Roles and moderation state live only in the server. The app has no UI for group roles.

### S7. Scale: 1,000 members
- **Receipt storm: O(N²) per post.** Each member's app sends `msgReceived` for every group message to the **group** (Spixi `Network/StreamProcessor.cs:410-416`; the group Friend has `bot=false`, `Friend.cs:250-265`). In blind mode that goes to the owner. The owner relays each receipt to all members with `add_to_pending=true` (`:865-871`). `msgRead` behaves the same.
  - At N=1,000, one post gives ~999 relays plus ~999 × 998 ≈ **1.0 M receipt relays**.
  - Each relay writes a pending file on QuIXI.
  - QuIXI also sends its own receipt to all members (`Network/StreamProcessor.cs:197-199`).
- QuIXI-only mitigation: a pre-filter in QuIXI's `receiveData` override. It decrypts a copy and parses the SpixiMessage. If `groupAddress` is set, the type is `msgReceived`/`msgRead`/`msgDelete`(unauthorized), and QuIXI is the owner, it handles the message locally and does **not** call `base`. ~60–90 lines. The same hook could hold chat for server approval (more work, ~+50).
- Per-member cost:
  - One Friend + `Acc/<addr>/` files (`Friend.cs:1063,1093`).
  - Linear `getFriend` (`FriendList.cs:47-57`), called per recipient.
  - A status loop over all friends every 2.5 s (`Meta/Node.cs:238-324`).
  - Stream connections are capped at **6** (`Meta/Config.cs:26`, `Meta/Node.cs:76`). Extra connections are shuffled off (`NetworkClientManagerBase.cs:168-186`). Fan-out to members on many relays causes connection churn. Throughput is **unmeasured**.
- **UX at scale:** senders show a (derived) address unless they are among the ≤10 names in the last `createGroup`. `resolveNick` (Spixi `Pages/Chat/SingleChatPage.xaml.cs:1149-1180`). `nick` is not allowed in group context (`CoreStreamProcessor.cs:786-804`).

---

## Conclusion table

| | **Model A: bot channel (QuIXI = bot)** | **Model B: Core P2P group (QuIXI = owner)** |
|---|---|---|
| Works today | App → QuIXI transport through the relay (F1). `requestAdd2` arrives and goes to MQ. QuIXI identity and presence. **Nothing of the bot protocol after the handshake.** | Member handshake through REST `acceptContact`. Once a group exists in QuIXI: automatic owner relay, MQ copy with real sender, server posts and admin deletes to the group through existing REST, pending retry for offline members (5 days). |
| Late joiners (S5) | **App already requests** (`botGetMessages`). Needs QuIXI to see it and push raw bytes directly. | **App never requests.** Server push only, through a new REST. Old messages are marked read. Append order. |
| Minimal QuIXI changes | (1) Inbound listener + self-advertised presence, ~40–60. (2) Bot-mode receive pass-through to MQ, ~80–120. (3) REST `botAccept`/`botSend` (unencrypted signed) + `botForward` (raw, direct), ~80–100. **≈ 200–280 lines in QuIXI**, plus a server that implements the bot protocol (legacy equivalent ≈ 1,000 lines: `StreamProcessor.cs` 796 + `Messages.cs` 222). | (1) REST `createGroup`, ~30–40. (2) `groupAddMember/RemoveMember` + targeted `createGroup`/`leave`, ~40–60. (3) REST `sendGroupMessageTo` (history replay), ~50–70. (4) Receipt/delete pre-filter (needed at scale and for delete authorization), ~60–90. **≈ 180–260 lines in QuIXI.** The server keeps history, roles and the moderation list. |
| Core / app changes | **None needed** for the full feature set, provided QuIXI accepts direct connections (the legacy-bot model). The no-listener fallback (bot re-sends as itself) also needs no Core change, but loses authorship. | **None needed** for function in blind mode. Optional Core changes (need BE approval): owner-side receipt suppression or delete authorization in `CoreStreamProcessor.cs:834-874`; a history request for groups; more than 10 participants or `nick` in group context. These would replace the QuIXI pre-filter or fix UX. |
| Store app 0.9.22 unchanged? | Yes (same wire protocol as the legacy bot). | Yes, in blind mode. Names are limited to ≤10 per `createGroup`. |
| Risks | Needs a public IP/port for QuIXI; legacy needed the same. Only online (connected) members get live pushes. The rest sync on reconnect. One TCP connection per online member (cap is config). The server must re-implement the bot protocol: info, channels, users, groups, getMessages, pubKey, nick/avatar, delete, reactions, leave, payments. | O(N²) receipt relays unless pre-filtered. Any member can delete any message unless pre-filtered. A Friend + files + pending files per member. Stream-connection cap of 6 → delivery churn (unmeasured). No push for offline members; 5-day expiry. Senders mostly shown as addresses. No veto before the relay without the pre-filter. |
| Effort basis | Line counts of analogous code: QuIXI REST handlers run 40–75 lines each (`API/APIServer.cs:163-278`); legacy bot files as listed; the listener plumbing mirrors legacy `Meta/Node.cs:56-72, 261-267`. Not built or measured. | Same handler basis; group creation mirrors `HomePage.xaml.cs:548-575` (~25 lines); the pre-filter copies the decrypt and parse of `CoreStreamProcessor.cs:693-762`. Not built or measured. |

## Side verdicts on the dispute list (from this walk only)
- **C1:** TRUE (no listener: F5).
  - **Corrected statement:** apps *can* reach QuIXI through its S2 relay (F1). The gap is QuIXI → member delivery of others' bot messages (F4).
- **C3:** TRUE (`CoreStreamProcessor.cs:764-782`).
- **C4:** TRUE (`default:` branch).
- **C5:** TRUE (F10).
- **C7:** FALSE: POST JSON-RPC is accepted (F10).
- **C8:** PARTLY. There is no REST to create a group, but the owner relay already exists in Core (F8). Missing is only ~30–40 lines of REST.
- **C9:** TRUE for the protocol (the app never requests history). FALSE as "impossible": an owner can push history with a ~50–70-line REST.
- **C10:** TRUE for Model B. Not applicable to Model A with a bypass receive path.
- **C11:** PARTLY.
  - App → bot works through relays.
  - Bot → member relay of other members' messages needs a direct connection (F2–F4).
