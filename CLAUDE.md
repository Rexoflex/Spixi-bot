# CLAUDE.md — Spixi Bot rework

Orientation for any AI or human working on this repo. **Keep this file to one screen of rules plus
"where we are now". History goes to `docs/status-log.md`, never here.** (Lesson from Spixi: a
300 KB CLAUDE.md is slow, expensive and goes stale.)

## 1 · Who, for whom, what

| | |
|---|---|
| **Owner** | Damir (Ixian). Reviews every batch, owns product decisions, commits and pushes. |
| **Protocol / Core reviewer** | The Ixian BE engineer. Any change to the wire protocol, Ixian-Core or the Spixi client needs his approval. |
| **Users** | The Ixian community (the official channel) · people who download Spixi and try it · later: self-hosters running open communities, closed groups and AI-agent channels. |
| **Goal** | Rework Spixi-Bot into Ixian's primary social channel: messages arrive, joining is fast, moderation works, admins are managed by IXI address, self-hosting is safe by default. |
| **Standard** | A senior engineering team's work. Research before design, designs graded before build, tests before change, CI blocks merges. Not vibe-coded. |

## 2 · Non-negotiable rules

1. **Verify at the source before building.** A claim in a doc, a handoff or an audit is a hypothesis
   until the code or a measurement confirms it. Cite `file:line` or a test name.
2. **Measure before fixing performance or delivery problems.** No blind fixes.
3. **Every significant decision gets a row in `DECISIONS.md` when it is made** (architecture,
   protocol, naming, scope). Provisional rows are 🟡; superseded rows are marked, never deleted.
4. **Tests are behavioural.** A test runs code and asserts a result. No test may pass by reading
   source text (Spixi lesson: grep-based pins were defeated by comments and spelling).
5. **CI is the gate.** A red build blocks the merge. Gates: see `docs/process.md` §G.
6. **Compatibility:** the current store Spixi app and the redesign must keep working. Contract tests
   pin both (`docs/research/D-client-contract.md`). A protocol change needs BE approval first.
7. **Security:** follow `docs/threat-model.md`. The bot never holds member funds. No member
   address, IP, message content, public key or secret reaches logs or metrics. Safe defaults for self-hosters.
8. **One logical unit per PR**, into `rework/bot` on the fork. Upstream PR to `ixian-platform` per
   milestone.
9. **Language rule (Damir):** chat replies to Damir are written in ASD-STE100 Simplified Technical
   English (short sentences, active voice, one instruction per sentence). Docs, code comments and
   commit messages are exempt.
10. **No AI attribution in commits or PRs (D-046):** no `Claude-Session:` link, no `Co-Authored-By: Claude`
    line, no "Generated with" footer.

## 3 · How we work — FORGE for engineering

Every session follows `docs/process.md`: **F**eed context → **O**utcome, not task → **R**everse
interview → **G**enerate designs, then grade (rubric + tests + adversarial review) → **E**xport the
win (skills, templates, lessons). Session prompts use `docs/templates/session-prompt.md`.

## 4 · Repo layout

| Path | What |
|---|---|
| `../Spixi-Community/` | **The new line (D-059–D-062):** community service + Mini App on an unmodified QuIXI. Own repository. |
| `SpixiBot/` | The old bot (legacy .NET 8 code, `a5a3442`), deprecated, untouched until cutover. Its .NET 10 port (PR A) is parked on the local branch `b1b/port`. |
| `../Ixian-Core/` | Shared Core, compiled in (`SpixiBot.sln`). Bot was built against Core `f6fb55b`; it does **not** compile against Core v0.9.8k/HEAD until B1b (port delta: `docs/design/b1b-port.md` §3). B1b pins Core in `core.pin` (D-051). |
| `DECISIONS.md` | Decision log — read before changing anything |
| `docs/process.md` | The workflow, gates and rubric |
| `docs/templates/` | Session prompt, batch rubric, handoff, review brief, review verdict |
| `docs/examples/` | Reference-quality docs from the Spixi project (examples beat adjectives) |
| `docs/research/` | Session-1 audits A–E (source-verified, `file:line`) |
| `docs/design/` | Base designs and their grading |
| `docs/roadmap.md` | v1 batches, design items, BE critical path |
| `docs/reviews/` | Adversarial review rounds and verdicts |
| `docs/threat-model.md` | Threats, controls, security rules |
| `docs/test-strategy.md` | Test pyramid, harness, CI gates |
| `docs/status-log.md` | Session-by-session history |
| `docs/handoff-*.md` | The latest handoff = where the next session starts |
| `docs/prompts/session-N.md` | Session prompts, numbered; the highest number is the next one to paste |

## 5 · Environment notes

- The cloud workspace cannot reach nuget.org or dot.net (organization egress policy). **Compile and
  tests run in CI (GitHub Actions) or on Damir's machine.** Research and docs work in the cloud.
- Since 2026-12-22 (D-063): the cloud has the .NET 10 SDK from the Ubuntu archive and can compile code with no
  package reference; NuGet is still blocked. CI stays the gate.
- Windows clone: `C:\Users\Damir\Claude\Projects\Spixi-bot`, Core beside it at `..\Ixian-Core`.
- Git: `origin` = `Rexoflex/Spixi-Bot` (fork), `upstream` = `ixian-platform/Spixi-bot`. Work on
  `rework/bot`.

## 6 · Where we are now

Session 8 (2026-12-22): **new direction** (D-059): a community room on an **unmodified QuIXI**, built upwards; the
old bot is deprecated and untouched until cutover; sections 1–5 above still describe the old-bot rework and are
rewritten after the spike. Model (D-060): room = **Spixi Mini App + a service behind QuIXI** (REST + MQ). Research:
`docs/research/G-quixi-way.md`. Old work is parked: PR A on the local branch `b1b/port`, never pushed (D-061).
**Spike 1 is built** in the new repository `C:\Users\Damir\Claude\Projects\Spixi-Community` (D-062): engine,
host, Mini App, contract test, scripts. **Spike 1 is walked: PASS, 15 of 15 rows** (D-064; round trip ≈ 70 ms; the
community runs on its own ports 8011 / 1884). Not yet: CI (the repository is not on GitHub), a review loop, load,
phones, notices. **Product target (D-065):** a community is just an address; the member lands in a native group chat
with channels, no Mini App → **way C**, a change in the new Spixi app only (study `docs/research/H-community-in-the-app.md`).
**First cut (D-066):** addresses visible, emoji reactions, kick, ban, channel management by an admin panel page; tips next.
**Batch 2 is built, reviewed (CLEAN after round 4) and walked (PASS, 16 of 16; D-069 – D-073):** protocol v2 + members and channels panels in the room page;
walk sheet `Spixi-Community/docs/batch-2-walk.md`.
**Plan (D-068, order changed by D-074):** batch 2 ✅ → **spike in a second clone of the Spixi app** (brief
`Spixi-Community/docs/spike-app.md`, prompt `spike-app-prompt.md` beside it; it runs in the Spixi project, throw-away code) → batch 3 (C# protocol
library, in the shape that the spike shows; not needed with C2) → wiring as a Spixi-project item (lead approves) → server, load test, CI. Work goes on
before the freeze; a merge into the release client is decided after the spike.
**The spike is walked: rows 1–10 pass → C1 (D-075).** **Batch 3 is built and reviewed (CLEAN after round 3; D-076 – D-078)**: `Community.Client`,
specification and as-built list `Spixi-Community/docs/spec-batch-3.md`. Tested on the PC and committed (`30271c6`). **Batch 4 is built** (D-079: the admin role belongs to the address, admin list for the owner, room page 0.3.0; `Spixi-Community/docs/spec-batch-4.md`): tested and checked on the PC, committed (`755e8cd`). **Batch 5 is built** (D-080: superadmin role, invitations by address, "only invited persons can join", room page 0.4.0; `Spixi-Community/docs/spec-batch-5.md`). Batches 4 and 5 are reviewed together (CLEAN after round 2). Batch 5 is tested and checked on the PC, committed (`3039d0f`). **The wiring brief for the Spixi app is written** (D-085 – D-096; the lead must approve its §10). **Batch A is built and reviewed** (CLEAN after round 8; D-098: the base for the room in the app; `Spixi-Community/docs/spec-batch-a.md`), checked on the PC, committed (`265214b`). The server scripts are built, no server exists yet (D-099, D-100). **Batch 6a is built and reviewed** (D-103: reports, announcement channel, delete all messages of a banned person, room page 0.5.0; `Spixi-Community/docs/spec-batch-6a.md`), checked on the PC, committed (`f9ea1d7`). **The client change** (a post is tried for 90 s, page 0.5.1; D-105) is committed (`dac4723`). **Batch 6b** (D-106: limits against floods, protected names of admins, closed reports, page 0.6.0; `Spixi-Community/docs/spec-batch-6b.md`) is built, reviewed, checked on the PC and committed (`728a9ae`). **Batch 7** (real deletion, page 0.7.0; D-107, `Spixi-Community/docs/spec-batch-7.md`) is built, reviewed, checked on the PC and committed (`a438875`). **Batch 8** (settings in the room, edit, pin, page 0.8.0; D-108, `Spixi-Community/docs/spec-batch-8.md`) is built, reviewed, checked on the PC and committed (`61f2d4b`). **Batch 8b** (the member list only when it changed, sign on the pinned message, "About" text, page 0.8.1; D-110, D-114, `Spixi-Community/docs/spec-batch-8b.md`) is built, reviewed, checked on the PC and committed (`0de5822`). **Batch 7b** (deletion of the data of a person, page 0.8.2; D-115, `Spixi-Community/docs/spec-batch-7b.md`) is built, reviewed, tested on the PC and committed (`2b7ee22`); its walk passed to the end on 2026-12-27 (28 of 28; D-119); a small correction of the cleaning (2 files) has its own commit after it. The texts for an open contact request (page 0.8.3, D-120) are committed too. The plan for the move from the old bot is agreed (D-116 to D-118). Batch B1 of the app may be built on its own branch, with no merge before the lead has read it (D-111). Next: `docs/prompts/session-15.md`.
Each batch gets a review by fresh readers, without a question (D-081); quality rule: D-097. Version 1.0 = only for testing, 1.1 = the launch: D-082, D-084. Next free DECISIONS number: **D-121**.
**NEXT SESSION: read `docs/handoff-2026-12-26-s14.md` FIRST.**
