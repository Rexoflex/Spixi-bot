# Status log

One entry per session, newest last. `CLAUDE.md` §6 only points at the latest handoff.

## Session 1 — 2026-10-01 — process + research + base design

- FORGE process set up: `CLAUDE.md`, `DECISIONS.md` (D-001…), `docs/process.md`, templates,
  examples, lessons.
- Research audit (5 parallel Opus agents, source-verified): delivery & storage (A), security &
  moderation (B), QuIXI evaluation (C), client contract (D), external best practice (E).
- Base designs graded, threat model, test strategy — see `docs/design/`, `docs/threat-model.md`,
  `docs/test-strategy.md`.
- Adversarial review round 1: NOT CLEAN (13 MAJOR, 13 MINOR, 4 NIT) → rev 2 of design, threat model,
  test strategy, roadmap, process; research errata.
- Round 2: 0 old MAJOR open, 1 new MAJOR (B0 check insufficient) → rev 3. Round 3: 1 MAJOR (B0 missed
  `leave`) → fixed; round-4 check CLEAN → `docs/reviews/session-1-verdict.md`.
- No code changed. Cloud cannot reach nuget.org → no build here (D-019).

## Session 2 — 2026-10-01 — B0 dropped to a check, BE asks, harness graded

- Reverse interview: D-021 confirmed, D-027 amended (no migration), D-035…D-040 recorded, then superseded by D-041 when
  Damir asked whether B0 was worth doing: no B0 code, a ~10-minute operator check, "we moved" post at cutover.
- `docs/be-asks.md` (32 asks by blocking batch), `docs/design/harness.md` (D1: out-of-process driver wins, 41/50),
  `docs/design/b0-check.md`; roadmap rev 4, threat model, test strategy synced.
- Review: round 1 NOT CLEAN (3 MAJOR: admin-page XSS in the check, API open to local callers without a login, harness
  join path) → fixed; round 2 CLEAN (0 MAJOR). No code changed.

## Session 3 — 2026-10-01 — harness spike proves itself in CI

- Reverse interview (3 rounds): measure startup first, permanent self-test job, no wallet pool, Core pinned by SHA,
  both app modes as two cross cases, stop-and-report if F4/W9 fail, ≤ 8 CI pushes, CI read in the browser.
- PR #1 on the fork (`spike/harness` → `rework/bot`), 8 pushes: legacy build (Linux + Windows), start smoke,
  `tests/SimClient` (Core k, .NET 10, store|redesign), `tests/Harness` (xUnit v3), `Join_Post_Receive`.
- Findings: the old bot cannot run on Linux (registry; settings-save recursion hangs the API) → harness on Windows
  (D-043); F4 refuted — the bot needs a block header, interim source = testnet seeds (D-044); W9, W10 verified.
- Green: Join_Post_Receive passes in both cross cases; the self-test removes the relay and both cases fail with
  `W8-RELAY-MISSING[case]`. D-031 locked (A, 39/50). Review: round 1 NOT CLEAN (3 MAJOR) → fixed; round 2 CLEAN.
- No bot code changed (CI-only patches exist for Linux start and the W8 break).

## Session 4 — 2026-10-01 — D-044 guard and B1a items 1–3

- Reverse interview (2 rounds): guard = red INFRA job via the bot API; one CI job per deliberate break; scope = guard
  + join, relay/echo/ack, history cursor; both apps per scenario; Join_Post_Receive grows into Relay_Echo_Ack;
  ≤ 8 pushes (6 expected).
- PR #2 (`b1a/characterization` → `rework/bot`): `ScenarioRun`, `Markers`, three scenario classes, SimClient
  `refresh`/`set-cursor`, `break-bot.ps1`, self-test matrix (D-045).
- CI run 36856754230 (push 1): all green — normal 6/6; each self-test failed every case with its own marker.
- Review: pre-push r1 (1 MAJOR, 3 MINOR) fixed before push; r2 NOT CLEAN (INFRA label without proof that the API
  works) → fixed with link proofs for every marker; r3 CLEAN.
- Damir: no AI attribution in commits; fork history rewritten after the merge (D-046, `docs/sha-map.md`).
  Push 2: run 36859197427 green. No bot code changed.

## Session 5 — 2026-10-01 — B1a items 4–7 and W12

- Reverse interview (2 rounds): SimClient inject for messages the legacy bot never sends; client-Core break for "no
  crash"; breaks reaction, delete, delete-sign, admin, servername, leave, unknown; 4 scenarios; hazard characterized and
  recorded; ≤ 4 pushes.
- Built with two parallel agents on a written contract (SimClient / harness+CI); pre-push review by three parallel
  reviewers: r1 0 MAJOR, 7 MINOR fixed; r2 CLEAN.
- PR #3 (`b1a/items-4-7` → `rework/bot`), push 1 `8a7a3c8`, CI run 36868901167: all 15 jobs green — normal 14/14;
  every self-test failed every case with exactly its marker. Store leave: exit 0xC00000FD → `crashed`
  (stackOverflow). Unknown: FailFast 0x80131623 after the positive control.
- New facts: legacy-layout BotInfo + trailing bytes is dropped by Core k (D-048); reaction cursor = target id;
  own reaction echo dropped; every bot settings save stamps generatedTime, so an admin change replaces the client's
  botInfo. No bot code changed. D-047, D-048.

## Session 6 · 2026-10-01 · B1b planned and graded, B1a closed

- Source read (three parallel auditors): bot vs Core f6fb55b → v0.9.8k: 24 compile-break groups in 6 `.cs` files +
  csproj, 21 behaviour changes (s2data bypasses NetworkQueue; Core-k byte additions to every bot SpixiMessage and to
  BotInfo; send queue drops when full; TIV header store in RocksDB), Linux start blockers, admin UI broken by Core k
  html.
- Reverse interview (4 rounds + 1 after review): port + cleanup as two PRs, payment stub, serial queue, suite on the
  ported bot (Linux + Windows), wire diff instead of W7, captures dropped, B1a closed, `core.pin`, nightly HEAD in
  PR B, first test on testnet / Linux VPS / two desktop instances after PR B, in-session review only.
- Plan `docs/design/b1b-port.md` rev 4; review: r1 13 MAJOR (three auditors), r2 3 MAJOR, r3 CLEAN (0 MAJOR).
- Corrections found: pin = tag v0.9.8k `1ff5435` (not `097341a`); phones cannot run testnet (`ixian.cfg` relative to
  the working directory); app Preferences shared across data folders; testnet ports 16235/8601.
- D-049–D-052; D-030 amended. Lessons L29–L33. No bot code changed. ⚠ A stray `.git/objects/maintenance.lock` was left
  in `../Ixian-Core` by a `git fetch --dry-run` (L29); Damir deletes it.

## Session 8 · 2026-12-22 · new direction: community room on QuIXI as is; spike 1 built

- Trigger: the lead said the QuIXI way is superior to the old bot. Fresh clones: no upstream commit since October.
  First proposal (hub in the 1:1 chat) rejected by Damir. Research `docs/research/G-quixi-way.md`: the QuIXI way =
  service on REST + MQ, Core privacy group, Mini Apps; nine gaps of a QuIXI-owned group with `file:line`.
- Decisions: D-059 direction (QuIXI as is, build upwards, additions only when absolutely necessary), D-060 model
  (room = Mini App + service), D-061 (old work parked on local `b1b/port`, new repository, spike on Damir's PC),
  D-062 (spike 1 as built), D-063 (cloud compiles dependency-free .NET 10; amends D-019).
- Built in `Spixi-Community` (41 files): engine, host, Mini App, contract test, scripts, walk sheet. Cloud checks:
  37 unit tests, contract 112 checks, page render in both themes. Not yet: real MQTTnet compile, PowerShell
  scripts, CI, the walk. No adversarial review loop.
- Lessons L37–L39. Next: Damir's first build and the walk (`docs/prompts/session-9.md`).
- Walk of spike 1 the same day: **PASS, 15 of 15 rows** (D-064). Round trip 70–71 ms; 500 KB payload in 291 ms; store 1–6 ms.
  Three setup faults found and fixed in the scripts (existing `QuIXI` folder, port 8001 in use, broker in WSL); the
  community now runs on its own ports 8011 / 1884. Lessons L40, L41.
- After the walk: Damir set the product target (D-065): a community is just an address, the member lands in a native
  group chat with channels, no Mini App; way C (a change in the new Spixi app only). Read-only study
  `docs/research/H-community-in-the-app.md`: design C1 (local room + adapter), size, risks, the spike that must come first.
- Same day, after H: Damir decided the first cut (D-066): addresses visible, emoji reactions, kick, ban, channel management
  through an admin panel page; tips next. H is now rev 2.
- Same day, last: batch 2 specified (D-067): community protocol v2 + admin panel page, `Spixi-Community/docs/spec-batch-2.md`;
  admins managed from the panel (owner role). Not built: the build starts in a new chat on Damir's "go". The app part is a
  separate fork after the release freeze. L42.
- Same day, close: plan approved (D-068): batch 2 → batch 3 (C# protocol library, no contact to Spixi) → spike in a second
  clone → wiring in the Spixi project → server, load test, CI. Work goes on before the freeze; a merge into the release
  client is decided after the spike. Estimate 7–9 sessions.

## Session 9 · 2026-12-22 · batch 2 built: protocol v2 and the admin panel

- Specification checked against the code: ten corrections, two answers of Damir (D-069), then "go".
- Built in `Spixi-Community`: channels, roles, kick, ban, reactions, member list, welcome message (engine split into
  three files), room page with members and channels panels, unit tests 37 → 68, contract test 112 → 828 checks, fixture of the
  spike-1 log, walk sheet `docs/batch-2-walk.md`. D-070, lessons L43–L45.
- A fault of spike 1 found and fixed: the answer to a repeated post could hide a lost push.
- Adversarial review (Damir: yes): four rounds, nine fresh readers, 10 / 4 / 1 / 0 MAJOR, **CLEAN** (`docs/reviews/session-9-verdict.md`).
  Protocol changed: a key per member, numbered admin calls, a run id (D-071). Unit tests 68 → 120, contract test 828 → 1,226 checks. L46–L49.
- Not done: CI, the real build, the walk.
- Walk of batch 2 the same day: **PASS, 16 of 16 rows** (D-073). One script fault found and fixed (`start-broker.ps1`). L50, L51.

## Session 10 · 2026-12-22 · the app spike comes before batch 3; spike specified

- First question of the prompt answered: the spike first (D-074, Damir). Batch 3 waits for its result. No code was written.
- Study H checked again at the source (app `bdb7d571`, its Core copy): eleven corrections, in `Spixi-Community/docs/spike-app.md` §2.
- Written: the brief `spike-app.md`, the prompt `spike-app-prompt.md` (both in `Spixi-Community/docs/`), `docs/prompts/session-11.md`.
- Review of the brief (Damir: yes): three fresh read-only readers (Core, app, protocol and procedure), 4 / 6 / 7 findings marked MAJOR, some of them the
  same. Brief corrected. The corrections had no fresh reader. L52, L53.

## Session 11 · 2026-12-23 · C1; batch 3 specified and built

- The spike result read and checked against its raw files: C1 (D-075, Damir left the decision to the thread).
- Specification of batch 3 written; Damir: "Go, with both additions" (D-076).
- Built in `Spixi-Community`: `src/Community.Client`, its tests with a random simulation, `sync since` / `windows: false` / `leave` in the service, protocol text, CI step (D-077).
- The simulation found three faults; one more was found while they were traced. L54–L56.
- First version on the PC: real xUnit 132 and 60 green, the room works on two PCs with the present event log.
- Adversarial review (Damir: yes): three rounds, five fresh readers, 5 / 1 / 0 major, **CLEAN** (`docs/reviews/session-11-verdict.md`). Protocol and library changed (D-078). Service tests 132 → 139, client tests 60 → 90, breaks 33 → 65. L57–L59.
- The corrected code on the PC: tests green, room check done, committed (Damir). Not done: CI.
- Batch 4 (D-079; Damir: "Go: specify and build it"): the admin role stays with the address; list, history, give and take by address; correction of the room page. Service tests 139 → 148, contract checks 1,226 → 1,334, 30 new breaks. On the PC: tests and the four checks passed, committed `755e8cd` (Damir).
- Batch 5 (D-080; Damir: "Go: specify and build it"): superadmin role, invitations by address, "only invited persons can join". Service tests 148 → 168, client tests 90 → 92, contract checks 1,334 → 1,557, 68 new breaks. Review of batches 4 and 5 together: two rounds, three fresh readers, 1 / 0 major, **CLEAN**. L60, L61. On the PC (2026-12-24): tests green, all checks passed, two real invitations accepted, committed `3039d0f` (Damir). Not done: CI.
- 2026-12-24, decisions from other threads recorded: D-081 (a review for each batch), D-082 – D-084 (versions, batch 6, tips), D-085 – D-096 (the wiring of the app). No code.

## Session 12 · 2026-12-24 · batch A, the base for the Spixi app

- First question of the prompt answered: batch A before batch 6 (Damir: "Go: base for the app (batch A)").
- Built in `Spixi-Community` (D-098): protocol answer, control panel calls, a `hello` that does not join, a clear leave, the mark of a tip. Compared with revision 16 of the wiring brief; the rule "only a yes joins" was added for it.
- Review: eight rounds with fresh readers, major findings 0 / 0 / 0 / 1 / 0 / 0 / 0 / 0, **CLEAN** (`docs/reviews/session-12-verdict-batch-a.md`). The major one was in a correction of round 3. L62–L67.
- Service tests 168 → 197, client tests 92 → 141, contract checks 1,557 → 1,585, 154 deliberate breaks (153 red, 1 without effect).
- Recorded for other threads: D-099 – D-101; D-088, D-091, D-092, D-095, D-096 follow revision 16 of the wiring brief.
- On the PC (2026-12-24, Damir): client tests 141 green (the number of the service tests was not reported), a post works, plain address in the start line, `protocol answer sent` with a real Spixi. Committed `265214b`. L68. Not done: CI.

## Session 13 — 2026-12-24 — batch 6a: reports, announcement channel, delete all messages

- Damir: "go" for batch 6a (D-102), tests in the cloud too (D-104). Built in `Spixi-Community`: service, library, room page 0.5.0, protocol text (D-103).
- 236 service tests, 152 client tests, 2,005 contract checks; 70 deliberate breaks; the page looked at in a browser with the real engine; speed measured.
- Review: 3 rounds, CLEAN. Round 1 found a slow start after many reports, and tests that did not see 20 breaks.
- Tested and checked on the PC by Damir, committed (`f9ea1d7`).
- Next: the small change of the two clients (post for about 90 s, first `hello` again after 1 s); batch 6b after the load test and a "go". Lessons L69 – L72. Prompt: `docs/prompts/session-14.md`.

## Session 13, second part — 2026-12-25 (night) — client change, batch 6b

- The pilot of the load test passed.
- Client change (D-105): a post is tried for 90 s, in order; page 0.5.1; review CLEAN after round 4. Committed (`dac4723`).
- Batch 6b (D-106): limits, protected names, closed reports, page 0.6.0. 303 service tests, 174 client tests, about 3,419 contract checks, 201 deliberate breaks. Review: 9 rounds with fresh Opus readers, CLEAN; 5 large findings.
- Recorded: Damir's answers for batches 7 and 8 and for the app wiring (D-107 – D-110). Lessons L73 – L76.
- 6b: tested and walked on the PC by Damir, committed (`728a9ae`). In the walk, QuIXI passed on a changed nickname.
- Next: batches 7 and 8 from their threads. Prompt: `docs/prompts/session-14.md`.

## Session 14 — 2026-12-25 — batch 7: real deletion

- Batch 7 (D-107) built on top of 6b, page 0.7.0: a deleted text leaves the event log, normally in a minute; copies at most 35 days. Reviewed by fresh readers, tested and walked on the PC by Damir, committed (`a438875`).
- Open: the rows of the walk that need the server. No server exists yet.
- Recorded: D-111 (batch B1 of the app may be built on its own branch), D-112, D-113. `Spixi-Community` has a private GitHub remote.
- Next: batch 8, then the small batch of D-110.

## Session 14, second part — 2026-12-25 — batches 8 and 8b

- Batch 8 (D-108), page 0.8.0: settings in the room, edit, one pin for each channel, quotes. 437 service tests, 213 client tests, about 3,728 contract checks. Review: 9 rounds, CLEAN. Tested and walked on the PC by Damir, committed (`61f2d4b`).
- Batch 8b (D-110, D-114), page 0.8.1: the library loads the member list only when it changed; the pinned message has a sign; an "About" text for every member. 442 service tests, 221 client tests, about 3,787 contract checks, 676 page checks, 61 deliberate breaks. Review: specification and 4 rounds on the code, CLEAN; 1 large finding in the code. Tested and walked on the PC by Damir (23 of 23), committed (`0de5822`).
- Not proved: the return of 1,000 real members after a restart; the time of one large member list on the network.
- Next: batch 7b (data of a person) and batch 9 (pictures), each only after its own "go".

## Session 14, third part — 2026-12-26 — batch 7b: the data of a person

- Batch 7b (D-115), page 0.8.2: a member deletes the own address, names and messages; an owner can do it for a person who cannot. 496 service tests, 240 client tests, about 3,962 contract checks, 746 page checks (cloud only), more than 110 deliberate breaks. Review: 4 rounds on the code with fresh readers; 7 large findings in round 1, 1 in round 2, 0 after that.
- Tested on the PC by Damir and walked to step 19 with two real accounts; committed (`2b7ee22`). Steps 20 to 26 are open: the ban stays after a deletion, and an owner deletes a person.
- Found in the walk: a contact request that comes too early can make the cleaning one hour later. The correction has a test and is reviewed (2 files); it goes into the folder after batch P part 1 and the load test tool.
- Recorded: the plan for the move from the old bot is agreed (D-116 to D-118), two more conditions for the release (D-119), D-113 has its final text.
- Next: batch P part 1 (library calls for admins), the load test tool, the correction of 7b.
- 2026-12-27: Damir finished the walk of 7b, 28 of 28 steps are right. Seen with the real Spixi and QuIXI: a banned person whose address is deleted stays out (the contact request gets no answer); "Unban" and an invitation bring the person back; an owner deletes a person and keeps the messages; the contact is removed and the address is cleaned about 10 minutes after a restart of the service. Batch P part 1 (`889156d`), the load test tool (`b15d3e6`) and the correction of 7b are committed. The load test itself has not run with the new tool.
- 2026-12-27: texts for an open contact request (D-120), room page 0.8.3, 13 files, no change of behaviour. 749 page checks (cloud), 48 tests of the server script. Three fresh readers: 2 large findings in round 1, 0 in rounds 2 and 3; all findings corrected. Between rounds 2 and 3 Damir tried "Add again" with the community: it works, and the texts name it now.
