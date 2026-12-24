# Session 12 prompt (paste as the first message)

Use it after batch 5 is committed and its check on the PC passed.

```
Read CLAUDE.md §6, then docs/handoff-2026-12-23-s11.md, then DECISIONS D-065, D-066, D-068, D-075 – D-096, then in
C:\Users\Damir\Claude\Projects\Spixi-Community: docs/protocol.md, docs/spec-batch-5.md, src/Community.Client/Interfaces.cs.
In the project files: app-wiring/wiring-brief.md (§§ 6, 8.3, 9, 9.1), feature-plan/spec-batch-6.md, feature-plan/version-1.1.md.
Precondition: both repositories are clean; `dotnet test` was green on the PC (168 and 92).
BE asks deferred (D-042). No AI attribution (D-046). Work in the connected folders; git with --no-optional-locks;
I commit and push.

## First question
Which service batch comes first: batch A (the base that the Spixi app needs: the answer `spixi.community.1`, the panel calls and the leave in
Community.Client, the `tip` message) or batch 6 (safety, D-083)? Give one recommendation with the reason, then wait for my choice.

## Outcome (O)
For: the Spixi app (batch A) or the admins of an open community (batch 6).
The chosen batch is specified, built, tested and reviewed in Spixi-Community. We know it worked when: each outcome of its specification has a test that
can fail (L53), the review by fresh readers is CLEAN (D-081), and the check on the PC passes.

## Scope
In: Spixi-Community: service, Community.Client, room page if the batch needs it, protocol text, tests.
Out: code in the Spixi app (it waits for the lead, D-068); push; QuIXI and Ixian-Core.

## Reverse interview (R)
Read the code first. Ask only what the documents do not answer. Do not start building until I say "go".

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from the next free number), commit messages (no AI attribution), session-13 prompt.
```
