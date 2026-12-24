# Lessons — rules that saved (or would have saved) time

Carried from the Spixi frontend rework, plus lessons from this repo. One line each, newest last.
Source numbers are Spixi DECISIONS rows unless marked `D-`.

| # | Lesson | Origin |
|---|---|---|
| L1 | Verify a premise in the code before building on it; handoff and audit claims are hypotheses. | Spixi #215, #297, #660 |
| L2 | Measure before fixing a performance or delivery problem. | Spixi #294 |
| L3 | A test that reads source text proves nothing; comments and spellings defeat it. Test behaviour. | Spixi #771, #798 |
| L4 | A test written from the author's own list of cases is not yet a test. Derive cases, or generate them (property tests). | Spixi #798 |
| L5 | Mutate before believing a test: change the code and confirm the test fails. | Spixi #802 and many |
| L6 | When a reviewer finds the same class of defect twice, question the design, not the patch. | Spixi #658 |
| L7 | A verdict not written back into the brief that ordered it cannot be found later. | Spixi #660 |
| L8 | A status row records what a session found, not what the tree is. | Spixi #906 |
| L9 | A comment that states an invariant the code does not enforce is a defect. | Spixi #772 |
| L10 | Keep CLAUDE.md short; history belongs in a log file. | Spixi, 2026-10 |
| L11 | `grep -c $'\0'` matches every line; check NUL bytes with `tr -dc '\000' \| wc -c`. | Spixi Session S; re-hit 2026-10-01 |
| L12 | Research agents with disjoint scopes + a verification step found problems a quick scan missed (unauthenticated client transport, sender spoofing, a likely crash). | D-session-1 |
| L13 | Classify per message type, with `file:line`, before writing a security rule; "all X are signed" was false and a whole rule rested on it. | session-1 review R1-M1/M2 |
| L14 | A control for a live critical exposure needs its own adversarial pass: the first two B0 versions still left impersonation open. | session-1 review R2/R3 |
| L15 | Ask "is this worth doing at all?" before specifying a fix for a system that is being retired; it cut B0 from ~3–4 days to a 10-minute check. | session 2, D-041 |
| L16 | An operator procedure is inside the threat model: the first "safe" check sent the operator into the stored-XSS admin page. | session 2 review R1-M1 |
| L17 | From the session VM run git with `--no-optional-locks`; an index.lock the VM cannot delete blocks GitHub Desktop. | session 2 |
| L18 | A failure marker must prove its cause: attach it only after the steps before it are proven (here: the bot acked this post, the receiver stayed healthy), and require it per case. Otherwise a self-test passes for the wrong reason. | session 3 review R1 M1/M2 |
| L19 | "Measure first" paid off: two cheap smoke runs turned two hypotheses (registry, Console.Clear) into facts and ruled Linux out for the legacy bot before any harness code depended on it. | session 3, D-043 |
| L20 | Copy the app's retry behaviour into a simulator before reading a timeout as a protocol fact: one early "not ready" looked like F4 refuted; the real evidence came after retrying like the app. | session 3, D-044 |
| L21 | When logs need a login, publish failure details as CI annotations (public API) and redact secrets first; it removed the paste-the-log loop. | session 3 |
| L22 | Run an adversarial review against the real Core source BEFORE the first push: it found a wait that could never match (a MAJOR) and saved a CI round trip. | session 4 r1 |
| L23 | A failure marker needs proof that the link is up, not only that the process is healthy: an acked probe or the member's own echo is cheap proof (and an infra label needs proof that the API itself works). | session 4 r2 |
| L24 | Trace the client's real message cascade before asserting order: the app talks to the bot (getInfo) before the bot knows it, so facts come from an earlier cascade than expected. | session 4 r1 |
| L25 | Parallel build agents work when a written interface contract (commands, events, field names) comes first and each agent owns disjoint files; three focused reviewers (scenarios, compile-read, CI/breaks) then found 0 MAJOR and the push went green first time. | session 5 |
| L26 | When the legacy server cannot send a message, inject it at the client's protocol entry (same parse path as the wire) and prove the inject path is live with a positive control first. | session 5, D-047 |
| L27 | A "no crash" test can only fail if something can crash: Core catches exceptions, so the deliberate break must be a FailFast in the client, and the marker must require the break's own signature (message or exit code), not any death. | session 5 r1 |
| L28 | A source-read fact can still be wrong at runtime (a settings save stamps a new generatedTime, so the client did replace botInfo): assert the rule (`stored == replaced`), log the values, and let CI show which branch ran. | session 5 build |
| L29 | Never run `git fetch` (even `--dry-run`) from the session VM: it starts auto-maintenance and leaves `.git/objects/maintenance.lock`, which the VM cannot delete. Read-only git with `--no-optional-locks -c maintenance.auto=false`. | session 6 (L17 again) |
| L30 | A "copy the legacy behaviour" claim must be re-checked against the new Core's threading: twice in one plan the copied mechanism (queue bound, then socket backpressure) did not exist at Core k. Same class twice → the design changed (non-blocking queue), not the patch. | session 6 r1 B1, r2 M1, D-049 |
| L31 | A version string is not a tag: the "k" commit (`xcore-0.9.8k`) was untagged; tag v0.9.8k is the next commit. Check `git show-ref --tags` before pinning. | session 6 r1 C1, D-051 |
| L32 | Before a hands-on test on a real app, list every store the app keeps (data folder, platform preferences, device id): a separate `dataFolderPath` still shared the wallet password through MAUI Preferences. | session 6 r1 C3, r2 M3, D-052 |
| L33 | An adversarial review of a plan pays like one of code: three disjoint auditors found 13 MAJOR in a source-cited plan (a crash on a fresh data dir, wrong ports, a pin that was not a tag) before any build. | session 6 |
| L34 | A behaviour the harness never exercises can hide a crash in legacy code: the bot crashed on every clean stop (thread interrupt with no handler) because every test killed it. Add a smoke for each lifecycle edge (start, stop) before trusting "legacy works". | session 7 r1 A-1, D-054 |
| L35 | One writer per file in a parallel build: a plan that gives one line of a file to a second owner invites a lost update. Reassign the line before spawning (session 7 moved `NetworkProtocol.cs:323` to owner 2). | session 7 contract |
| L36 | Name the layer of a "cannot" claim (transport, protocol, app rule). Research C said apps cannot reach QuIXI (true only for bot hosting) and blurred relay transport with the bot message format; the lead caught it. Re-read capability claims at source before they steer a base decision (ERRATA rule). | session 7, F-quixi-recheck |
| L37 | Grade the question that was asked. We graded "QuIXI hosts the old bot protocol" (base option B, last place) and filed Core groups as "closed groups only"; nobody had proposed either. Before a base is graded, read the maintainer's own architecture pages and examples (`ixi-docs`, `QuIXI/Examples`, the Mini Apps repository) and write down what he would build. | session 8, D-059, `docs/research/G-quixi-way.md` §2 |
| L38 | When one session writes both ends of a protocol, add a contract test that runs the real client code against the real server code, with a transport that loses messages on purpose, before the first manual walk. The engine behind standard input/output + the Mini App client in Node took an hour and runs in CI. | session 8, D-062 |
| L39 | A library the cloud cannot fetch (NuGet is blocked): copy the calls of a known-good file that already uses it (QuIXI `MqttQueue.cs`), keep them in one small file, and compile everything else against a stub of those few types. Say in the handoff which file was never compiled against the real library. | session 8, D-063 |
| L40 | The owner's PC is not empty: a default folder name (`..\QuIXI`), a default port (8001, 1883) and a default install place (Mosquitto on Windows) were all taken or absent, and each cost one round trip. A setup script gets its own folder and its own ports, checks a port before it starts a program, keeps a window open when the program stops, and reads the program's log before anyone guesses. | session 8, D-064 |
| L41 | A file delivered to the PC right after an edit can be the copy from before the edit (the file store lags by seconds). After every delivery, compare a checksum of the file on the PC with the source, and say "delivered" only then. | session 8 (stale `start-broker.ps1`) |
| L42 | "On par with the current solution" is a claim to check at the source before the scope is agreed: reactions were par (the old bot forwards them), channel management was par only as a server API, and a note "reactions are refused for bots" came from a line number of a grep, not from reading the line (it was another guard). A grep hit is a place to read, not a fact. | D-066; session 8 (study H, first cut) |
| L43 | In a protocol with revisions, an answer to a repeated request must not carry the current revision: it belongs to another change, and a receiver that lost that change counts it as received and never asks again. Only a real change carries a number. The fault was in spike 1 and passed its contract test, because no scenario lost two different messages at once; a scenario that loses a random third of everything belongs in every such test. | session 9, D-070 |
| L44 | Check "an old version skips the new lines" by running the old version on the new log. The sentence was in the specification and was wrong for one line type (a second `member` line stops the old engine). | session 9, D-069 |
| L45 | A deliberate break that stays green shows a hole in the test, not a harmless break: "seed at every start" passed because the test also renamed a channel, which hid the missing check. | session 9 |
| L46 | Ask of every field that decides about access: who proves it? The build took one such field as a fact, and the review had to change the protocol. Put this question in the reverse interview, before the design. | session 9 review, D-071 |
| L47 | Every fix round brought new faults (10, 4, 1, 0 MAJOR), and two of them came from the fixes themselves. The fresh reader of the fixes is not a formality. | session 9 review |
| L48 | A random simulation (loss, doubles, delay, restart; compare each page with a fresh page) found faults that no written scenario had, and it showed that a "harmless" cleanup was not harmless. Keep one for each protocol; put it in the repository when batch 3 has a second client. | session 9 review |
| L49 | Before a security detail goes into a document, check if the repository is public. This one is; the detail stays in the repository that is not on GitHub. | session 9 |
| L50 | A script that finds a program must start exactly what it found: the check ran in a shell with one search path, the start without it, and the new window closed before anyone could read the reason. Start with the full path, and keep a window open when its program fails. | walk of batch 2, D-073 (L40 again) |
| L51 | A walk sheet as a clickable page (steps with commands to copy, pass / fail, notes, one report to paste) took the owner through 16 rows in about ten minutes, with the results and the log in one message. Use it for the next walks. | walk of batch 2 |
| L52 | "The screens exist" is not enough: check the condition that shows them. Study H read the C# side, and the web shell shows the channel selector only for one chat type. Read both sides of a bridge before a design counts on a screen. | session 10, D-074 |
| L53 | A walk row must be able to fail. Three rows of the first spike brief passed with a broken build: too few messages to reach a limit, two outcomes that both count as a pass, and a destructive step in the middle. Ask of each row: what fault does it catch? | session 10, review of the spike brief |
| L54 | "An old state is always safe" was written in the specification and was false in two places. The simulation found both, because its model app can have a disk that is ahead of its state. Give the model every kind of damage that the text calls harmless. | session 11, D-077 |
| L55 | First ask if the model is wrong: the first red runs of the simulation came from a store paired with a newer state, which the contract forbids. Correct the model by the contract, never by the result. | session 11 |
| L56 | A simulation must say which difficult places it came to, and fail when one is missing. Else a change of its numbers makes it an easy walk, and it stays green. | session 11 |
| L57 | An answer must name its question, not only its content. Two starts of a client ask the same thing, and the slow answer to the first one fits the second. A random mark per series costs nothing. | session 11, review round 1 |
| L58 | A contract sentence is code: the model app of a test must do what the text says, word for word, also where the text is wrong. Three major findings were in sentences, and the friendly model app hid them. | session 11, review rounds 1 and 2 |
| L59 | A message that takes something away (`leave`, `bye`) needs a number, because its late copy arrives after the return. | session 11, review round 1 |
| L60 | A limit must hang on what we did (the time of the last request), not on what the other side seems to say. The answer of an app can come by itself, and it opened the limit again. | session 11, review of batch 5 |
| L61 | A button with two clicks must keep what the first click said. Put the target in its key; else a new list between the clicks turns the action around. A held Enter key is also two clicks. | session 11, review of batch 5 |
| L62 | The same point was corrected in four review rounds, and the third correction had a real fault. When a point comes back twice, change the design, not the line. | session 12, review of batch A |
| L63 | A state machine (join, leave, kick) needs its own random test in the first round. It found an order of messages that eight readers did not name. | session 12 |
| L64 | A random check with wide exceptions proves nothing. Write each exception as narrow as the reason for it, and trace each red run to its cause. | session 12 |
| L65 | Run deliberate breaks only on a green base. A red base makes each break look found. | session 12 |
| L66 | A default must be the safe side: no state is not a "yes" of the user. | session 12, D-098 |
| L67 | Compare the work with the newest version of the brief before the review starts, not after it. | session 12 |
