# Session 9 prompt (paste as the first message)

Model for this chat: **Opus 5.6** (a build from a finished specification). The review readers run on **Fable 5.2**.
Choose the model in the model picker before you paste; the prompt cannot set it.

```
Read CLAUDE.md §6, then docs/handoff-2026-12-22-s8.md, then DECISIONS D-059–D-068 and
docs/research/H-community-in-the-app.md (rev 2), then in C:\Users\Damir\Claude\Projects\Spixi-Community:
docs/spec-batch-2.md (the specification of this session), docs/protocol.md, README.md, and the code it names.
Precondition: Spixi-bot rework/bot is clean and equal to origin; Spixi-Community is clean, HEAD "Batch 2
specification ..." (or the spec file is the only uncommitted file); spike 1 is walked: PASS (D-064).
Already decided: D-059 (QuIXI as is), D-060 / D-062 (room page + service), D-063 (the cloud compiles dependency-free
projects; CI is the gate), D-065 (target: a community is just an address; way C), D-066 (first cut: addresses
visible, emoji reactions, kick, ban, channel management through an admin panel page; tips next), D-067 (batch 2
specified; admins from the panel), D-068 (plan: batch 2 → batch 3 C# protocol library → spike in a second clone
of the Spixi app → wiring in the Spixi project; work goes on before the freeze).
BE asks deferred (D-042). No AI attribution (D-046). Work in the connected folders; git with --no-optional-locks;
I commit and push.

## Outcome (O)
For: the admins of an Ixian community, and the first testers.
After this session: batch 2 is built and ready for my walk.
We know it worked when (spec §0): O1 contract test with lost messages (member list, channel list, reactions) ·
O2 a unit test per rule and a deliberate break per permission rule · O3 the spike-1 event log replays unchanged ·
O4 the walk of spec §8 passes on two Spixi desktop accounts · O5 no address, nickname, text or channel name in a log line.

## Scope
In: Spixi-Community only — Community.Core, Community.Host, the room page, tests, docs/protocol.md (v2), README,
community.example.json, a walk sheet for spec §8.
Out: the Spixi app (its steps are in D-068); the C# protocol library (batch 3); the appProtocols answer;
tips; pin; edit; files; hidden-address mode; push; any change to QuIXI, Ixian-Core or the Spixi wire protocol.

## Reverse interview (R)
The interview for this batch is done (D-066, D-067). Read the code, check the specification against it, and tell me
what is wrong or unclear in it before you build. Ask only what the specification does not answer.
Do not start building until I say "go".

## Grade (G)
Cloud checks as in spike 1 (D-063): Community.Core builds with 0 warnings, unit tests, contract test, the page in
Chrome in both themes, each deliberate break of spec §7 turns its test red. Then the adversarial review loop:
fresh read-only sub-agents on the model Fable 5.2 (ask me before you start them). Their first target is the replay
of the spike-1 event log with the new channel rules (spec §3 rule 6, O3): a fault there can damage the data of a
running community. The real build and the walk are on my PC.

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from D-069), commit messages (no AI attribution), session-10 prompt
(batch 3: Community.Client, D-068 step 2 — ask me first whether it is still worth doing).
Open with me, not blocking: a GitHub repository for Spixi-Community (CI), the load test before more than 30 testers.
```
