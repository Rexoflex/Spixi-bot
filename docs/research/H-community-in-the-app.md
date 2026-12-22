# H — A community as a native room in the new Spixi app (way C)

2026-12-22, session 8. Read-only study; nothing built, nothing changed in the Spixi repository.
**Rev 2, same day:** Damir's decisions on the first cut (D-066) are folded in: addresses visible, emoji reactions,
channel management through an admin panel page; tips next.
Sources: new Spixi app `c014a027` (branch `work/artbuild`; `A/` = `Spixi/Spixi/`), Ixian-Core `1ff5435` (`C/`),
QuIXI `fd2e0dc` (`Q/` = `QuIXI/QuIXI/`), the community service of spike 1 (`Spixi-Community`, D-062, walked D-064).
Confidence: **V** read at source · **H** hypothesis, needs the spike of §6.

## 0 · Answer

Damir's target (D-065): a member scans or pastes an address and is in a group chat with channels, in the native
chat screen, with no Mini App; admins manage it from the app; anyone can host a community; QuIXI stays as is.

It is reachable **with a change in the new Spixi app only** — no change to QuIXI, to Ixian-Core or to the wire
protocol. The screens exist. What is missing is the wiring behind them: today they are fed by the old bot protocol.
The design below gives the screens a second data source, the community service of spike 1.

First cut (scope of D-066) ≈ 800–1,000 lines of C# in the app plus tests, about 20 touch points in the chat page;
on our side protocol v2 in the service ≈ 350–450 lines plus tests and an admin panel page ≈ 150–200 lines (all
estimates by reading, not built). Its risks are in §5. It must start with a spike in the Spixi project (§6), and
the client change needs the lead's approval (CLAUDE.md §1).

## 1 · What the new app has (V)

| Screen or function | Where | Fed by |
|---|---|---|
| "Room" as one idea for bot rooms and Core groups | `A/Pages/Chat/SingleChatPage.xaml.cs:4232` (`isRoom = friend.bot \|\| friend.type == FriendType.Group`), same test at `:1595, :1843, :3010, :4951, :6723` | `Friend.bot`, `Friend.type` |
| Chat mode: 3 bot room, 2 blind group, 1 open group | `:1874-1886`, pushed with `setChatMode` at `:1976` | `friend.metaData.botInfo` |
| Channel selection | `:843-849`, `:1989-1998` | `friend.channels` |
| Author per message, names | sender address kept for every non-normal friend (`C/Streaming/Friends/FriendList.cs:240-242`); nick from `friend.users` | `friend.users` |
| Members, chat info | `A/Pages/Contacts/ContactDetails.xaml.cs`, `SingleChatPage.xaml.cs:1754` | `friend.users` |
| Kick, ban | `SingleChatPage.xaml.cs:4835, :4845`; `ContactDetails.xaml.cs:1176, :1194` | `StreamProcessor.sendBotAction(kickUser/banUser)` — old bot only |
| Admin flag | `setChatMode` argument 4 | `botInfo.admin` |
| Hidden member addresses | `A/Utils/Utils.cs:89-96` (`hidesParticipants`) | `botInfo.hideParticipantAddresses` on a Group |
| Capability exchange per contact | `A/Utils/SpixiProtocols.cs:21-51` (ids such as `spixi.reply.1`; the app asks each contact and caches) | `getAppProtocols` (43) / `appProtocols` (44) |

The app tests `friend.bot` in about 100 code lines and `FriendType.Group` in about 75 (C# under `Pages`, `Network`,
`Meta`, `Utils`); 51 and 35 of them are in the chat page.

## 2 · Why "mark the community contact as a bot" does not work (V)

| Fact | Evidence |
|---|---|
| Core sends everything to a bot friend **unencrypted and signed**. QuIXI's Core drops unencrypted traffic from a known contact. So the transport to QuIXI would stop. | `C/Streaming/CoreStreamProcessor.cs:314-318`; `:764-782` |
| The app dials every bot directly on each loop tick, and asks for bot info on a direct hello. | `A/Meta/Node.cs:475-491`; `A/Network/NetworkProtocol.cs:111` |
| Core asks the "bot" for an unknown author. | `C/Streaming/Friends/FriendList.cs:207-229` |

So the contact that carries the transport must stay a normal, encrypted contact, and the room must be a
**second, local** object. Core groups already work this way: the group is a virtual friend beside the owner contact.

## 3 · Design C1 — a local room, fed by an adapter (recommended)

```
QuIXI contact (normal, encrypted)  ←— app protocol "community" —→  community service (spike 1, unchanged)
        │ transport only
        ▼
CommunityAdapter (new, C# in the app)  ──fills──►  local room = an open Group friend (real addresses)
                                        ◄─routes──  sends from the chat page (post, delete, reaction, kick, ban …)
```

1. **Recognise.** The service answers the app's `getAppProtocols` with one more id (`spixi.community.1`). QuIXI
   publishes the request on the MQ topic `GetAppProtocols` (`Q/Network/StreamProcessor.cs:264-266`); the service
   answers with REST `sendSpixiMessage`, type 44. QuIXI as is. **H**: that the app accepts this answer sent as a
   normal data message.
2. **Create the room.** `GroupChat.JoinGroup(creator = the contact, randomId, participants, name, hide = false, …)` is
   a public Core call that builds a local Group friend with users, groups and channels stores
   (`C/Streaming/GroupChat.cs:62-107`). It is local only: it sends nothing. It has no member limit when it is called
   locally (the 10-participant limit is in the network parser, `C/Streaming/Models/CreateGroupMessage.cs:58-61`).
   Channels: `BotChannels.setChannel` (`C/Streaming/Bot/Channels/BotChannels.cs:190`). Admin: `botInfo.admin`
   (`C/Streaming/Bot/BotInfo.cs:25`).
3. **Members — addresses visible (D-066).** The service sends each member's address in the member record
   (protocol v2; this replaces the hidden ids of D-062 for the native room). `friend.users` holds the real addresses,
   so the room renders as an open group: names, addresses, "add contact" from the member list. This is what the
   current bot does (it sends every member record to every member, `Spixi-Bot/SpixiBot/Network/StreamProcessor.cs:533-552`).
   A hidden mode stays possible later as a setting per community (the app has the blind-group path), at the price the
   app sets for blind rooms: no tips (`SingleChatPage.xaml.cs:4959-4964`), no voice, media or files (`:9057`, `:3138`,
   `:4023`). The join text must tell a new member that the address is visible to all members.
4. **Incoming.** Today protocol data reaches only an open Mini App page (`A/Network/StreamProcessor.cs:1199-1214`).
   One branch before that lookup hands data with the community id to the adapter. The adapter stores each message
   with the app's own call (`Node.addMessageWithType`, sender = the member's address, id from channel +
   sequence). Unread counts, the chat list and in-app notifications then come from existing code — also while the
   room is closed. This removes the largest limit of spike 1.
5. **Outgoing.** The chat page sends through Core at three places (`SingleChatPage.xaml.cs:2315, :3925, :9418`),
   plus delete, reaction, read receipt, typing, leave, and kick / ban (four places). For a community room each of
   them is routed to the adapter (post, delete, emoji reaction, kick, ban) or switched off for now (tips, edit,
   receipts, typing, files, voice, media — an open group offers all of these, so each needs its own switch). The
   app sends every reaction at one place (`sendSilentReaction`, `:5403-5411`; like = `like:` + emoji,
   `A/Utils/ReactionSet.cs:26-29, :68`). A send that is missed goes to QuIXI as group traffic and is dropped there,
   so the list must be complete; that is a review item, not a guess.
6. **Protocol.** The revision and retry rules of `community-client.js` move to C# unchanged (the contract test of
   spike 1 then runs against a C# client too).

Service side for the first cut (protocol v2, no dependency on the app): the `appProtocols` answer · the member's
address in the member record · emoji reactions (one per member per message and emoji, stored in the event log, inside
the per-channel revision so that the repair rule covers them) · kick and ban · channel management for admins (create,
rename, delete; the channel list moves from the config file to the event log and is pushed to online members).
Channel management has no screen in the new app (it has a selector only) and none in the current solution either (the
old bot has an API on the server, `Spixi-Bot/SpixiBot/API/APIServer.cs:295-332`). First cut: the room page of spike 1
becomes the **admin panel page** — a "manage channels" part that only admins see. Later: pin, roles, tips.

## 4 · The alternative — C2, a built-in room page

The room page of spike 1 ships inside the app and opens when the member taps the community row. The app change is
small (recognise, open, a background receiver for unread: ≈ 250–350 lines) and the chat page is not touched. But it
is a second chat screen: replies, edit, reactions, images, voice and every later chat feature would be built twice,
and it does not use what the new app already has. Keep it as the fallback if the spike of C1 fails.

| Criterion | C1 local room + adapter | C2 built-in page |
|---|---|---|
| Uses the screens the app has | yes | no |
| Risk to the existing chat page | medium: ≈ 20 touch points in a 10,685-line file | none |
| App work, first cut | ≈ 800–1,000 lines + tests | ≈ 250–350 lines + the page restyled |
| Later features (reply, edit, images, voice) | wiring per feature | built again in HTML |
| Unread, chat list, in-app notice | existing code | new code |

## 5 · Risks and open points

| # | Risk | Note |
|---|---|---|
| R1 | A missed send path leaks group traffic to QuIXI (dropped, error line) or shows a control that does nothing. | Full list of Core send calls for a Group friend before the build; a pin per call site. |
| R2 | A local Group friend gets Core behaviour meant for real groups (read receipts on open, `leave`, backup, mute). | `SingleChatPage.xaml.cs:7311`, `:4721`; each must be checked in the spike. |
| R3 | Message ids: the page stores a post locally before the echo arrives. | Client id = the local message id; the echo confirms the stored row instead of adding one. |
| R4 | The room exists only in the new app. The store app shows a plain contact. | A welcome text in the contact chat; the Mini App of spike 1 stays as the fallback and becomes the admin panel page. |
| R5 | No phone push (QuIXI has it off, `Q/Meta/Node.cs:79`). Unread and in-app notices work; a closed app gets nothing. | The one candidate for an "absolutely necessary" QuIXI addition (D-059 rule 2). |
| R6 | Capacity of one QuIXI with many contacts is unmeasured. | Load test before more than about 30 testers. |
| R7 | The Spixi repository has its own process (work sessions, review loop, walks on four platforms). | This study belongs to its main chat as one item; it is not built from the bot project. |
| R8 | Visible addresses: any person who joins an open community can read every member's address (an IXI address is a wallet address; its balance is public) and can send contact requests. | Same as the current bot. Join text says it; the hidden mode is a later setting and must exist before the open-source release (closed groups). Addresses still never reach logs or metrics (threat model). |
| R9 | An open Group friend with real addresses offers tips, voice, media and files through Core's group path. | Each control is switched off for a community room in the first cut (R1 list); spike row 5 covers it. |

**Decided by Damir (D-066):** addresses visible · first cut = read, post, channels, delete, emoji reactions, kick, ban,
channel management (admin panel page) · next = tips (a money path, own review) · later = pin, roles, edit, files,
voice, hidden mode, a native admin screen in the app.

## 6 · The spike that must come first (Spixi project, throw-away branch, desktop only)

| # | Proves | Pass |
|---|---|---|
| 1 | Recognition | the contact of the spike-1 community is flagged as a community after `getAppProtocols` |
| 2 | Room | a local room appears in the chat list with the two channels; its header and channel switch work |
| 3 | Incoming | posts from the second account show with the author's name, raise the unread count while the room is closed, and survive an app restart |
| 4 | Outgoing | a post from the native composer reaches the service and the other account; no group traffic reaches QuIXI (its log stays clean) |
| 5 | Side effects | opening, reading, muting and leaving the room send nothing through Core's group path; the tip, voice, media and file controls are off |
| 6 | Reaction | an emoji reaction from the native menu reaches the service and shows on the other account |
