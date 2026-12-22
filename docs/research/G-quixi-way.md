# G — The QuIXI way for a group community

2026-12-22. Trigger: the lead said the QuIXI way is superior to the old bot and can carry everything we expect from a
group community; the "hub bot" proposal of the same day (members as 1:1 contacts, author as text) was rejected by
Damir. Method: one reader, source only, nothing built or run (D-019). Fresh clones today, `master` = `development`
in all of them, no commit since October: QuIXI `fd2e0dc` (v0.9.4a), Ixian-Core `1ff5435` (v0.9.8k), Spixi `0e85a4b8`
(0.9.22), Ixian-S2 `6b4dfe6`, Spixi-Mini-Apps `d95140c`, ixi-docs `4e33b42`, Spixi-Bot `a5a3442`. Also read: all of
our research A–F, DECISIONS D-001–D-058, `docs/design/base-options.md`, the roadmap, and from the Spixi project
`docs/ixian-agent-strategy-reference.md` (2026-10-14), `docs/agent-hub-note.md`, `docs/release-readiness.md`.
Paths: `Q/` = QuIXI/QuIXI, `C/` = Ixian-Core, `S/` = Spixi/Spixi. Supersedes the conclusion of
`C-quixi-evaluation.md` and the framing of `F-quixi-recheck.md` §2 (the facts of F stand; see §2 below).

## 0 · Answer

The lead is right about the direction, and our earlier grading asked the wrong question. "The QuIXI way" is not
"QuIXI hosts the old bot protocol". It is: **a Core Group Chat in privacy mode, with an always-online QuIXI node as
the group owner (the relay), a small service behind QuIXI's REST + MQ for policy, and Mini Apps for anything richer.**
The store app already shows such a group as a real group screen with one author per message. The old bot protocol,
its listener, its public IP and its unencrypted traffic are not needed.

It is not complete in today's released code. Nine gaps are listed in §4, each with `file:line`. Five are small QuIXI
additions (≈ 150–200 lines, by reading). Two are owner-side rules that only run on the QuIXI node. Two need a Core
change plus an app release, and only the lead can decide those: names for more than 10 members, and channels.

## 1 · What "the QuIXI way" is — evidence

| Evidence | Source |
|---|---|
| Core got "Private Group Chat capabilities" on 2026-05-17 and "app support in group chats" + chat streaming on 2026-05-30. | Core `8bf3d5a`, `1f36c7e` |
| The lead's own architecture page calls privacy mode the mode "for larger or public groups": members send only to the owner; the owner verifies, masks the sender with a derived address and forwards. It contrasts this with "a server [that] holds the group state". | ixi-docs `contents/docs/architecture/group-chats.mdx` (added `6fa77a3`, 2026-06-01) |
| QuIXI commit "added group chat support" (2026-06-13): QuIXI advertises `GroupCapabilites`; `/sendSpixiMessage` gets pending / push parameters. | QuIXI `5381bfd`; `Q/Meta/Config.cs:78` |
| The owner relay is plain Core code and runs on any node that owns the group, QuIXI included. | `C/Streaming/CoreStreamProcessor.cs:834-874` |
| All three official QuIXI examples are "QuIXI unchanged + a script on MQTT + REST". One of them pairs QuIXI with a Spixi Mini App over an app protocol. | `Examples/RasPi/*`; Mini App `com.ixilabs.spixi.gate-control` |
| Our own strategy already says it: "Build a Spixi community/agent bot anyone can run against their own QuIXI node"; open the community to the first 20–30 testers, "find out at 20, not at 200". | Spixi `docs/ixian-agent-strategy-reference.md` §8.5, §10 Q3, §14.4 |
| The redesign app already carries private-group work (cap 10 picker, "you were added", owner avatar). Kick and ban are "N/A: no bot room, on no platform". | Spixi `docs/release-readiness.md` V-4, V-9, line 252 |

## 2 · Where our earlier work misread it

| Earlier statement | Problem |
|---|---|
| Research C and base option B: "Rebuild on QuIXI = port the bot server into QuIXI". Graded 30 of 50, last. | It judged QuIXI as a host for the **old** protocol. Nobody proposed that. |
| base-options §1: Core groups are "a closed-mode strategy, not a base", because they relay "through the owner's device". | True for a phone owner. A QuIXI owner is a server that is always online. |
| F §2 Model B: "fit: small closed groups", judged at 1,000 members. | The first target is 20–30 testers (strategy §14.4). The 1,000-member numbers are real (§5) but they are a later gate, not a reason to drop the model. |
| Hub bot (2026-12-22): members as 1:1 contacts, "Nick: text". | Throws away the group screen the app already has. |

The source facts of F (DD1–DD3) were re-checked today on the rows used below and hold.

## 3 · Expectations against the QuIXI way

Expectations come from CLAUDE.md §1 (goal), D-014, D-058 and the strategy reference §6.6, §7.3, §8.5.
"Today" = QuIXI v0.9.4a + Core k + store app 0.9.22, no code change. Gap ids refer to §4.

| # | Expectation | Today | Gap |
|---|---|---|---|
| 1 | A real group screen, one author per message | **Yes.** Chat mode 2 for a privacy group (`S/Pages/Chat/SingleChatPage.xaml.cs:494-508`); the owner relay sets `groupSenderAddress` (`C/…CoreStreamProcessor.cs:840-844`); members trust it only from the owner (`:879-892`). | — |
| 2 | Author **names** | Only for the ≤ 10 participants named in `createGroup`; everyone else shows as a derived address (`S/…SingleChatPage.xaml.cs:1149-1180`). | C1 |
| 3 | Messages arrive while a member is offline | Kept in QuIXI's pending queue and retried, 5 days (`C/…CoreStreamProcessor.cs:854-863`). **No push**: QuIXI turns the push server off (`Q/Meta/Node.cs:79`, TODO at `:93`). | Q4 |
| 4 | Join is fast and simple | Step 1 works: add the community address → `RequestAdd2` on MQ → `acceptContact`. Step 2 (put the member into the group) has no API. The app then joins with no prompt (`C/…:1572-1582`). Time unmeasured. | Q1, Q2 |
| 5 | History for late joiners (D-058) | The app never asks for group history; no replay path. | Q3 |
| 6 | Moderation: delete | Admin delete works: `sendSpixiMessage` type 33 to the group address. But **any member can delete any message** — no author check (`C/…:1349-1366`, `C/Streaming/Friends/Friend.cs:949`), and the owner relays it (`:857`). | O2 |
| 7 | Moderation: remove / ban | `removeContact` already cuts a member off both ways (unknown sender cannot be decrypted, `:697-742`; fan-out skips a missing contact, `:354-413`). Clean removal (group disappears in the member's app) has no API. | Q2 |
| 8 | Admins by IXI address | Service config; MQ shows the real sender address to the service (`C/Streaming/StreamMessage.cs:33-79`). No role UI in the app for groups. | — (service) |
| 9 | Member list is not a directory of users (strategy §7.3) | **Yes, better than the old bot.** Members only ever see derived addresses (`C/Streaming/Models/CreateGroupMessage.cs:115-125`). | — |
| 10 | An official agent in the room, streaming | **Yes.** `sendChatMessage` / `sendChatStreamMessage` to the group address fan out from the owner (`C/…:282-286, 323-413`). | — |
| 11 | Reactions | Yes, relayed with pending (`:855-863`). | — |
| 12 | Channels | No. `createGroup` has a `channels` field but `JoinGroup` ignores it (`C/Streaming/GroupChat.cs:62`; call `C/…:1575`); the app pins channel 0 (`S/…SingleChatPage.xaml.cs:529`). | C2 |
| 13 | Images / files | No in privacy mode (`S/…SingleChatPage.xaml.cs:650-656, 731-739`). Same as the old bot room. | — (parity) |
| 14 | Encryption | Each hop is encrypted with the post-quantum hybrid; the owner node reads the text to relay it. The old bot gets signed plaintext. | — (better) |
| 15 | Self-hosting safe by default | No inbound port, no public IP (`Q/Meta/Node.cs:191`); API on localhost by default (`:205-210`). MQ has no auth or TLS (`Q/MQ/Drivers/MqttQueue.cs:24-28`) → broker on localhost only. | doc rule |
| 16 | Scale | Fine in the tens. Receipts make each post cost ≈ 2·N² sends (§5). | O1 |
| 17 | Rich features later (archive, search, roles UI, polls) | Mini Apps run in group chats and 1:1 with the QuIXI contact; data only flows while the Mini App page is open (`S/Network/StreamProcessor.cs:597-613`). | — (later) |

## 4 · The gaps

Estimates are by reading analogous code (QuIXI REST handlers are 40–75 lines each). Not built.

**QuIXI additions — small, in QuIXI's API layer; no protocol change, no app change.**

| Id | What is missing | Evidence | Size |
|---|---|---|---|
| Q1 | Create a group owned by QuIXI. `GroupChat.CreateGroup` exists in Core; its only caller is the app (`S/Pages/Home/HomePage.xaml.cs:561`). QuIXI has no group code at all. | grep of `Q/`: no `CreateGroup`, `createGroup`, `JoinGroup` | 30–40 |
| Q2 | Add / remove a member: update `group.users`, send `createGroup` to the new member, send `leave` with the group address to a removed one. `AddParticipant` / `RemoveParticipant` exist but nothing calls them (`C/Streaming/GroupChat.cs:109-118`). Core already accepts a newer `createGroup` as an update (`:77-84`, unit test `JoinGroup_UpdatesExistingGroup`). | — | 40–60 |
| Q3 | Replay history to one member: a group message with the original author, id and timestamp. `/sendSpixiMessage` builds `new SpixiMessage(type, data, channel)` with no id and no group fields (`Q/API/APIServer.cs:346-353`). The app marks old messages read and appends in arrival order (`C/Streaming/Friends/FriendList.cs:326-341`). | — | 50–70 |
| Q4 | Push for offline members: pass the flag and init `OfflinePushMessages` with the push URL. Core's owner relay already asks for push on chat (`C/…:860-862`); QuIXI blocks it (`C/Streaming/PendingMessageProcessor.cs:485`). | `Q/Meta/Node.cs:79, 93` | 10–20 |
| Q5 | MQ events for `createGroup` and `leave`; both fall to "Unknown SpixiMessageCode" (`Q/Network/StreamProcessor.cs:288-290`). Without them the service polls `/contacts`. | — | ~10 |

**Owner-side rules — code that only runs on the owner node. No app change. Core (lead) or a QuIXI pre-filter.**

| Id | Rule today | Consequence | Evidence |
|---|---|---|---|
| O1 | The owner relays every member's `msgReceived` and `msgRead` to all members, with pending. | ≈ 2·N² sends per post (§5). | `C/…CoreStreamProcessor.cs:865-871`; the app sends a receipt for every group message (`S/Network/StreamProcessor.cs:410-416`) |
| O2 | The owner relays any member's `msgDelete`; members apply it with no author check. | Any member can delete any message. | `C/…:857, 1349-1366` |

A pre-filter inside QuIXI is possible (decrypt a copy before `base.receiveData`, F/DD3: 60–90 lines) but duplicates
Core's decrypt path; the clean place is the owner branch in Core.

**Core + app release — the lead decides; the store app has these compiled in.**

| Id | Rule today | Evidence |
|---|---|---|
| C1 | `createGroup` refuses more than 10 participants, and names travel only there; `nick` is not an allowed group message. So at most 10 members have names. | `C/Streaming/Models/CreateGroupMessage.cs:58-61`; `C/…CoreStreamProcessor.cs:786-804` |
| C2 | One channel per group. | row 12 above |

## 5 · Scale — numbers from the code, not measured

Privacy mode, N members, one post: N−1 relays of the post, then each receiver's `msgReceived` and later `msgRead`
is relayed to the others.

| N | Sends per post (≈ (N−1) + 2·(N−1)(N−2)) |
|---|---|
| 10 | ≈ 150 |
| 30 | ≈ 1,650 |
| 100 | ≈ 19,500 |
| 1,000 | ≈ 2,000,000 |

Each relayed receipt is also a pending file until it is confirmed. QuIXI keeps at most 6 stream connections
(`Q/Meta/Config.cs:26`) and one `Friend` + folder per member with a linear lookup
(`C/Streaming/Friends/FriendList.cs:47-56`). Conclusion: the first 20–30 testers are plausible without O1; 100 is
not; O1 is the gate for growth. All of this must be measured on testnet before any promise (CLAUDE.md rule 2).

## 6 · Our earlier work — keep or retire

| Item | Verdict |
|---|---|
| Process, CI gates, review loop, lessons L1–L36 | Keep. |
| Threat model | Keep the method; rewrite the rows (new trust model: owner reads text; MQ on localhost; API users). |
| Research F (DD1–DD3) | Keep; it is the source walk this document stands on. |
| SimClient (out-of-process member on the client Core, `--app store\|redesign`) | Keep the idea and most of the code: the client Core joins and reads groups by itself. Needs group scenarios. |
| Research A, B, D; B1a suite (14 cases, 12 self-tests); wire diff | Retire with the old bot. They describe the old protocol. |
| PR A (`b1b/port`, built, reviewed CLEAN, never pushed, still uncommitted in the working tree) and the B1b plan | Retire. Park on a local branch; do not push. |
| D-020 (base C), D-022–D-027, D-049–D-057, roadmap rev 4, most of `be-asks.md` | Superseded when the new direction is locked. |
| Old production bot | Unchanged until cutover. Its runtime (.NET 8) has been out of support since 2026-11-10 (D-041 accepted this). |

## 7 · The other two patterns, and where they fit

| Pattern | Use |
|---|---|
| The QuIXI address as a normal contact (1:1 with the agent) | It exists anyway: it is how a member joins. Use it for the welcome, for admin commands and for anything private. Not for the room itself. |
| A community Mini App over an app protocol (`sendAppData` / MQ `AppProtocolData`) | The way to add an archive, search, a roles screen or polls without touching Core. Later; it needs the mini-app sandbox items closed first (strategy §7.1). |

## 8 · What is still a hypothesis

- That this model is what the lead means. The evidence in §1 is strong, but he has not confirmed it, and the seven
  questions of session 7 were never sent.
- Every size estimate, and all behaviour under load.
- Join time, and how the two chat rows (the community contact and the group) feel on a fresh install.
- Whether the push gateway accepts messages from a QuIXI node.
