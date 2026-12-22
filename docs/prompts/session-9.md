# Session 9 prompt (paste as the first message)

```
Read CLAUDE.md §6, then docs/handoff-2026-12-22-s8.md, then DECISIONS D-059–D-063, then in
C:\Users\Damir\Claude\Projects\Spixi-Community: README.md, docs/protocol.md, docs/spike-1-walk.md.
Precondition: Spixi-bot rework/bot is clean (session-8 documents committed); Spixi-Community has its first commit;
my walk results of spike 1 are in this message or in docs/spike-1-walk.md.
Already decided: D-059 (community bot on QuIXI as is; additions only when absolutely necessary), D-060 (room =
Mini App + service), D-061 (new repository; spike on my Windows PC), D-062 (spike 1 as built), D-063 (the cloud
can compile dependency-free projects; CI is the gate). BE asks deferred (D-042). No AI attribution (D-046).
Work in the connected folders; git with --no-optional-locks; I commit and push.

## Outcome (O)
For: me, then the first testers of the new Spixi app.
After this session: spike 1 has a recorded verdict, its failures are fixed, and the next batch is decided.
We know it worked when:
  - every row of docs/spike-1-walk.md §B is P, or has a fix and a new walk
  - the numbers are in a DECISIONS row: round trip (A and B), the probe line, store_ms / send_ms
  - CI is green on the first push (build, unit tests, contract test; Linux + Windows)

## Scope
In: fixes from the first real build and the walk; the walk record; the interview for the next batch.
Candidates for the next batch (ask me "is this worth doing?" for each):
  - access: the Community Mini App bundled in the new Spixi app + a "Join community" entry (Spixi project)
  - notices: a normal chat message from the community contact when a member is mentioned or after N posts
  - load: N simulated members against one QuIXI (contacts, sends per second) before more than 30 testers
  - review: the adversarial review loop on the engine, the host and the Mini App before testers
  - documents: new threat model, CLAUDE.md and roadmap for the new line; move the process to Spixi-Community
  - room features: member list (ids and names only), reactions, edit, mentions, roles beyond admin, bans from the room
Out: any change to QuIXI, Ixian-Core or the wire protocol of Spixi; the old bot; PR A.

## Reverse interview (R)
Before any build: read the code the scope touches, then ask me the questions you need, as clickable options,
one round at a time. Do not start building until I say "go".

## Grade (G)
Design choices with real alternatives: three options, graded with docs/process.md. Code: CI gates, then the
adversarial review loop until CLEAN before testers use it.

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from D-064), commit messages (no AI attribution), session-10 prompt.
```
