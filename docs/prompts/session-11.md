# Session 11 prompt (paste as the first message)

Use it after the spike in the Spixi app: `Spixi-Community/docs/spike-app-result.md` exists.

```
Read CLAUDE.md §6, then docs/handoff-2026-12-22-s10.md, then DECISIONS D-065, D-066, D-068, D-074, then in
C:\Users\Damir\Claude\Projects\Spixi-Community: docs/spike-app-result.md, docs/spike-app.md (§§ 2, 3, 7), docs/protocol.md (v2),
miniapp/io.ixian.community/app/js/community-client.js, tests/contract/run.mjs.
Precondition: the result file has P or F for each row; both repositories are clean.
BE asks deferred (D-042). No AI attribution (D-046). Work in the connected folders; git with --no-optional-locks;
I commit and push.

## First question
C1 (local room + adapter) or C2 (the room page in the app)? Use the table in spike-app.md §7 and the real numbers of the result. Give one
recommendation with the reason, then wait for my choice.

## Outcome (O)
For: the later wiring in the new Spixi app.
With C1: a specification of batch 3, `Community.Client`, a C# library with no dependency, in the shape that the spike showed. It has rules for what the page
never needed: a long absence, deletes below the window, what lives across a restart. After my "go": the library.
We know it worked when: the scenarios of the contract test pass with the C# client against the real engine, with the same lost messages; each repair rule has a
deliberate break that turns its test red; the library has no reference to Spixi or Core; a random simulation (L48) compares it with a fresh client.
With C2: a short specification of the built-in room page instead. No library.

## Scope
In: Spixi-Community only.
Out: the Spixi app; a change of the protocol without my "yes"; tips; push; QuIXI and Ixian-Core.

## Reverse interview (R)
Read the code first. Ask only what the documents do not answer. Do not start building until I say "go".

## Grade (G)
Cloud checks as in session 9 (D-063), then the adversarial review loop (ask me before you start the agents).

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from the next free number), commit messages (no AI attribution), session-12 prompt.
```
