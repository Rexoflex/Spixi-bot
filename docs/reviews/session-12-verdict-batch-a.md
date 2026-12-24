# Session 12 · review verdict — batch A of Spixi-Community

**CLEAN after round 8** (2026-12-24). Fresh read-only readers (Fable 5.2) in each round. MAJOR per round: 0, 0, 0, **1**, 0, 0, 0, 0. The MAJOR was in a correction
of round 3: a leave could be undone. The design changed, and a permanent random test of join, leave and kick guards it. Each MINOR is fixed or recorded
with a reason. After round 8 only sentences changed.

The full report is in `Spixi-Community/docs/reviews/session-12-review-batch-a.md` (that repository is not on GitHub). **Do not copy it into this repository**, which is public.

Final numbers (cloud, D-063): 197 service tests and 141 client tests through a stand-in runner · 1,585 contract checks · about 17,000 random runs · 154 deliberate
breaks, 153 red, 1 without effect. One reader of round 1 ran the real xUnit in its copy, against the rule of D-063 / D-072; it was green on the code of that time.
Not proved: the real xUnit on the final code, the real QuIXI and app with the new messages, a real payment.
