# Session 12 prompt (paste as the first message)

Use it after batch 3 is committed, the real xUnit is green on the PC with the corrected code.

```
Read CLAUDE.md §6, then docs/handoff-2026-12-23-s11.md, then DECISIONS D-065, D-066, D-068, D-075 – D-078, then in
C:\Users\Damir\Claude\Projects\Spixi-Community: docs/spec-batch-3.md (§§ 4, 10, 11, 12), src/Community.Client/Interfaces.cs,
docs/spike-app-result.md, docs/spike-app.md (§§ 3, 7).
Precondition: both repositories are clean; `dotnet test` was green on the PC (139 and 90).
BE asks deferred (D-042). No AI attribution (D-046). Work in the connected folders; git with --no-optional-locks;
I commit and push.

## First question
Is it worth doing now: the brief for the wiring in the Spixi app, or first the server and the load test? Give one recommendation with the
reason, then wait for my choice. The wiring needs the lead's approval (D-068).

## Outcome (O)
For: the Spixi project and its lead.
A brief of the wiring: which places of the app change (the spike touched 37 in 8 files), what each event of ICommunityEvents does in Core, and one test for each place.
We know it worked when: each event has a proved way in Core, also for messages that Core has not in memory; each place has a test that can fail (L53); the brief
keeps the refusals of the tip and of ixian:signSend: for a Group (ruling 2700).

## Scope
In: the brief, in Spixi-Community/docs. Reading the Spixi app and its Core copy.
Out: code in the Spixi app; tips; push; QuIXI and Ixian-Core.

## Reverse interview (R)
Read the code first. Ask only what the documents do not answer. Do not start building until I say "go".

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from the next free number), commit messages (no AI attribution), session-13 prompt.
```
