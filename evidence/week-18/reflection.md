# Final Reflection (Week 18)

Trent Meynard C. Bolisay, BSIT 3A. Project #5: Equipment Borrowing Reminder System.

## The decision that mattered most
For security it was signing the reminder message (DR-003). In the Week 14 tests a correctly signed message was accepted (202), while an altered body, a message signed with another key and a message signed 10 minutes earlier got 401, a replayed message got 409, and a message with no signature headers got 400. Every result matched the prediction I committed before the run. I chose it because the receiver had to know who sent a message, that it was unchanged, that it was fresh and that it had not been used before. HTTPS alone gives none of that inside the application, and the message carries only ids, so I did not need encryption of the body.

For reliability it was turning on OPcache after the Week 16 load tests. Without it, 25 users had a p95 of 20.8 s. With it, p95 was 2,047.5 ms, still 47.5 ms over the 2,000 ms target, and 5 users for 10 minutes gave 0 errors. The evidence changed my view: I had expected the code to be the bottleneck, but the single-threaded server was.

## The failure that was hardest to reproduce
The MySQL outage test in Week 16. The first attempt did not count because k6 started without its password. The second did not count because MySQL was never stopped. In the counted run my Start click was about 1 min 46 s late, so the outage lasted 3 min 48 s instead of 2 min. Detection took 99 s, not the 10 to 25 s I predicted. I would improve the test with a scripted stop and start instead of clicking in the XAMPP panel. In Week 17, the "loan length too long" case of UAT-06 was never observed, so AC-57 is only partly met.

## What I can explain and change myself
The part I can explain best is the part I ran myself: the Week 17 UAT session and its findings. The exact artifacts are `evidence/week-17/findings-register.md`, where I decided the disposition of all six findings, and `evidence/week-17/uat-session-record.md`, which I filled from the session and my reading of the recording. I can also explain, and rerun, the staging scripts I operated (`deploy\staging-release.ps1` and `deploy\backup-restore.ps1`), and I can describe how a request moves from PENDING to CLOSED and how the signed message, retries and Manual handling work. I did not write most of the code from scratch. Claude wrote the code and tests from my requests, as the contribution record says, and I ran, tested and kept or rejected each piece.

I ran, tested, committed and pushed every chunk. I set up and operated the environment (XAMPP MySQL, Caddy, the worker and the scripts), ran the UAT session, decided every finding disposition, and kept the evidence honest by writing "not measured" or "partly met" where that was the truth.

## What I found hardest
Running the UAT session alone as facilitator, operator and note-taker. I did not write per-card notes or time the cards, and the first session had to be thrown away and restarted. A second person should keep the observation sheet.

## What a maintainer should check next
The system is a local prototype, not production ready. Before any wider use, a maintainer should verify: several workers with the peak and spike runs repeated (B1); the scheduler and queue worker running unattended (B2); a limited database account with the secret held outside the code (B3); scheduled backups with a restore tested on realistic data (B7); and a named owner with a sponsor's acknowledgement (B14, R37). I did not test these, so the current evidence says nothing about them.

## Acknowledgement
Claude (Anthropic) assisted with planning, code, tests and documents, as recorded in `evidence/week-17/contribution-record.md` and README section 14. The test runs and decisions are mine.
