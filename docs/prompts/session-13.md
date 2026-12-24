# Session 13 prompt (paste as the first message)

Use it after batch A is committed and its check on the PC passed.

```
Read CLAUDE.md §6, then docs/handoff-2026-12-24-s12.md, then DECISIONS D-065, D-066, D-080 – D-084, D-095 – D-101, then in
C:\Users\Damir\Claude\Projects\Spixi-Community: docs/protocol.md, docs/spec-batch-a.md, docs/spec-batch-5.md, src/Community.Client/Interfaces.cs.
In the project files: feature-plan/spec-batch-6.md, feature-plan/version-1.1.md, and the newest app-wiring/wiring-brief.md.
Precondition: both repositories are clean; `dotnet test` was green on the PC (197 and 141).
BE asks deferred (D-042). No AI attribution (D-046). Work in the connected folders; git with --no-optional-locks;
I commit and push.

## First question
Is batch 6 (safety, D-083) the right next batch, and does its specification still fit the code after batch A? It was written before batch A.
Give one recommendation with the reason, then wait for my choice.

## Outcome (O)
For: the admins and members of an open community.
Batch 6 is specified, built, tested and reviewed in Spixi-Community. We know it worked when: each outcome of its specification has a test that
can fail (L53), the review by fresh readers is CLEAN (D-081), and the check on the PC passes.

## Scope
In: Spixi-Community: service, Community.Client, room page if the batch needs it, protocol text, tests.
Out: code in the Spixi app (it waits for the lead, D-068); push; QuIXI and Ixian-Core.

## Reverse interview (R)
Read the code first. Ask only what the documents do not answer. Do not start building until I say "go".

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from the next free number), commit messages (no AI attribution), session-14 prompt.
```
