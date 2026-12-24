# Session 14 prompt (paste as the first message)

Before: batch 6a is committed, its walk passed, and the full load test has a result.

```
Read CLAUDE.md §6, then docs/handoff-2026-12-24-s13.md, then DECISIONS D-082 – D-084, D-097 – D-104, then in
C:\Users\Damir\Claude\Projects\Spixi-Community: docs/protocol.md, docs/spec-batch-6a.md, docs/reviews/session-13-review-batch-6a.md, docs/spec-load-test.md.
In the project files: feature-plan/spec-batch-6.md (sections 5 and 6 = batch 6b), and the report of the load test.
Precondition: both repositories are clean; `dotnet test` was green on the PC (236 and 152).
BE asks deferred (D-042). No AI attribution (D-046). Work in the connected folders; git with --no-optional-locks;
I commit and push.

## First question
Is batch 6b (limits against a flood, protected names of admins) the next work, or something else? Show me what the load test says for its numbers.
Do not build before my "go".

## Outcome (O)
For: the members of a community that is open to people they do not know.
A specification of batch 6b that fits the code after 6a, with numbers from the load test. After my "go": built, tested, reviewed.
We know it worked when: a flood of new addresses or requests does not stop the posts of the older members, and invited people can still join.

## Scope
In: Spixi-Community: service, host, Community.Client, room page 0.6.0, protocol text, tests.
Out: code in the Spixi app (it waits for the lead, D-068); push; QuIXI and Ixian-Core.

## Reverse interview (R)
Read the code first. Ask only what the documents do not answer.

## Export (E)
Handoff, status log, lessons, DECISIONS rows (from the next free number), commit messages (no AI attribution), session-15 prompt.
```
