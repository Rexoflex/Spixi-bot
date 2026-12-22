# Session 10 prompt (paste as the first message)

Use it after the review and the walk of batch 2.

```
Read CLAUDE.md §6, then docs/handoff-2026-12-22-s9.md, then DECISIONS D-065, D-066, D-068–D-073 and
docs/research/H-community-in-the-app.md (rev 2), then in C:\Users\Damir\Claude\Projects\Spixi-Community:
docs/protocol.md (v2), miniapp/io.ixian.community/app/js/community-client.js, tests/contract/run.mjs.
Precondition: batch 2 is reviewed and walked (its DECISIONS row says PASS); both repositories are clean.
BE asks deferred (D-042). No AI attribution (D-046). Work in the connected folders; git with --no-optional-locks;
I commit and push.

## First question
Batch 3 is step 2 of D-068: the protocol logic of the app adapter as a C# library. Before you specify it, tell me whether it is
still worth doing now, or whether the spike in the second clone of the Spixi app (H §6) must come first. Give one
recommendation with the reason.

## Outcome (O)
For: the later wiring in the new Spixi app.
After this session: `Community.Client`, a C# library with no dependency, does what community-client.js does.
We know it worked when: the scenarios of the contract test pass with the C# client against the real engine, with the same
lost messages; each repair rule has a deliberate break that turns its test red; the library has no reference to Spixi or Core.

## Scope
In: Spixi-Community only — src/Community.Client, its tests, the contract test, README.
Out: the Spixi app; any change of the protocol; tips; push; QuIXI and Ixian-Core.

## Reverse interview (R)
Read the code first. Ask only what the documents do not answer. Do not start building until I say "go".

## Grade (G)
Cloud checks as in session 9 (D-063), then the adversarial review loop (ask me before you start the agents).

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from the next free number), commit messages (no AI attribution), session-11 prompt.
```
