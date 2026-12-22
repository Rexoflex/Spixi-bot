# Session 9 prompt (paste as the first message)

```
Read CLAUDE.md §6, then docs/handoff-2026-12-22-s8.md, then DECISIONS D-059–D-066 and docs/research/H-community-in-the-app.md, then in
C:\Users\Damir\Claude\Projects\Spixi-Community: README.md, docs/protocol.md, docs/spike-1-walk.md.
Precondition: Spixi-bot rework/bot is clean (session-8 documents committed); Spixi-Community has its first commit;
spike 1 is walked: PASS, 15 of 15 rows (D-064; Spixi-Community docs/spike-1-walk.md §E).
Already decided: D-059 (community bot on QuIXI as is; additions only when absolutely necessary), D-060 (room =
Mini App + service), D-061 (new repository; spike on my Windows PC), D-062 (spike 1 as built), D-063 (the cloud
can compile dependency-free projects; CI is the gate), D-064 (spike 1 passed; own ports 8011 / 1884), D-065 (target:
a community is just an address, native room with channels, no Mini App for members; way C = a change in the new
Spixi app only), D-066 (first cut: addresses visible, emoji reactions, kick, ban, channel management through an
admin panel page; tips next). BE asks deferred (D-042). No AI attribution (D-046).
Work in the connected folders; git with --no-optional-locks; I commit and push.

## Outcome (O)
For: me, then the first testers of the new Spixi app.
After this session: the next batch is decided, specified and (after my "go") built.
We know it worked when:
  - CI is green on the first push of Spixi-Community (build, unit tests, contract test; Linux + Windows)
  - the batch has an outcome with testable criteria and a DECISIONS row before any build

## Scope
In: the interview for the next batch; then that batch.
Candidates for the next batch (ask me "is this worth doing?" for each):
  - FIRST (D-066, H rev 2 §3): community protocol v2 in the service (member address in the member record, emoji
    reactions, kick, ban, channel create / rename / delete, the appProtocols answer) + the admin panel page.
    It needs no change in the Spixi app. The app adapter (H §3, spike H §6) belongs to the Spixi project.
  - access: the Community Mini App bundled in the new Spixi app + a "Join community" entry (Spixi project)
  - notices: a normal chat message from the community contact when a member is mentioned or after N posts
  - load: N simulated members against one QuIXI (contacts, sends per second) before more than 30 testers
  - review: the adversarial review loop on the engine, the host and the Mini App before testers
  - documents: new threat model, CLAUDE.md and roadmap for the new line; move the process to Spixi-Community
  - room features after the first cut: tips (own review), pin, edit, mentions, roles beyond admin, hidden mode
Out: any change to QuIXI, Ixian-Core or the wire protocol of Spixi; the old bot; PR A.

## Reverse interview (R)
Before any build: read the code the scope touches, then ask me the questions you need, as clickable options,
one round at a time. Do not start building until I say "go".

## Grade (G)
Design choices with real alternatives: three options, graded with docs/process.md. Code: CI gates, then the
adversarial review loop until CLEAN before testers use it.

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from D-067), commit messages (no AI attribution), session-10 prompt.
```
