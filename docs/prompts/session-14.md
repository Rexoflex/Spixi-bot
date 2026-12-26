# Session 14 prompt (paste as the first message)

This replaces the first version of this prompt: batch 6b was built in session 13 already, and batch 7 is done too (`a438875`).
Batch 8 is committed (`61f2d4b`).
**Done on 2026-12-26:** batch 8b (`0de5822`) and batch 7b (`2b7ee22`) are committed. Use `session-15.md`.

```
Read CLAUDE.md §6, then docs/handoff-2026-12-25-s13.md, then DECISIONS D-103 – D-114, then in
C:\Users\Damir\Claude\Projects\Spixi-Community: docs/protocol.md, docs/spec-batch-8b.md, docs/reviews/session-14-review-batch-8b.md.
In the project files: feature-plan/spec-batch-7b.md, and the folders batch-8b and batch-9.
Precondition: both repositories are clean; `dotnet test` was green on the PC after the last commit.
BE asks deferred (D-042). No AI attribution (D-046). Work in the connected folders; git with --no-optional-locks;
I commit and push.

## First question
What is the state of batch 8b: in the folder, tested on the PC, committed? Show me one table, and what I must do next.
Do not build anything new before my "go".

## Outcome (O)
For: the members of the community at the launch.
The description and the sign of the pinned message work in the room (batch 8b). Then the specification of batch 7b (data of a person) is compared with the final code.
We know it worked when: the walk of batch 8b passes on two accounts, and it is committed.
Then ask me for the "go" for batch 7b or batch 9 (pictures). The random wait after a restart is left out (D-114); I can change that.

## Scope
In: Spixi-Community: service, host, Community.Client, room page, server scripts, protocol text, tests.
Out: code in the Spixi app (work of the Spixi project, D-111); push; QuIXI and Ixian-Core.

## Reverse interview (R)
Read the code first. Ask only what the documents do not answer.

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from the next free number, D-115), commit messages (no AI attribution), session-15 prompt.
```
