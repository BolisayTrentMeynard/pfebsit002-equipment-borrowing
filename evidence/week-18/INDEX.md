# Week 18 Evidence Index: Final Review, Demonstration and Technical Defense

Project: #5 Equipment Borrowing Reminder System (Laravel API + Flutter Web client). Git tag: `week-18`. Date opened: 2026-11-30.

Status: **Week 18 adds no new build.** It is the final demonstration, the individual viva and the reflection. The evidence being defended is the Week 13 to 17 record below. No code or test result changed in Week 18.

Drive folder link (Week 18): https://drive.google.com/drive/folders/18CV2g8OYUiXCQFvVDEeeq020Af5CKtb1?usp=drive_link

Scope of every result: one Windows PC, local staging, fake data, three UAT testers. Nothing in this repository says "production ready".

## Week 18 items
| Item | Where | Note |
|------|-------|------|
| Final evidence map | This file, plus [`../week-17/evidence-map.md`](../week-17/evidence-map.md) (AC-54 to AC-68) | Week 17's map was written to be reused here |
| Individual reflection | [`reflection.md`](reflection.md) | One page |
| Final demonstration | Delivered live. Date: ____ Panel: ____ | Controlled data; backup evidence is the Week 17 UAT recordings on Drive |
| Individual viva | Delivered live. Date: ____ | Grounded in the evidence below |

## Evidence map: Weeks 13 to 17
| Week | Tag | Topic | What it shows (limits are in each index) | Start here |
|------|-----|-------|------------------------------------------|------------|
| 13 | `week-13` | Advanced automation and scripting | Bounded reminder workflow with retries and a Manual handling path for permanent failure; acceptance criteria AC-01 to AC-14; Flutter screens and states | [`../week-13/INDEX.md`](../week-13/INDEX.md) |
| 14 | `week-14` | Secure data exchange and encryption | Signed notifier message, HTTPS through Caddy, MySQL; all ten criteria Pass; altered, wrong-key, old and replayed messages rejected | [`../week-14/INDEX.md`](../week-14/INDEX.md) |
| 15 | `week-15` | Integration testing and security hardening | Postman baseline 137 of 149 passed, after fixes 149 of 149; nine defects fixed; 13 criteria Pass, 1 Partial (AC-34) | [`../week-15/INDEX.md`](../week-15/INDEX.md) |
| 16 | `week-16` | Performance, reliability and deployment | 5-user load: 0 errors; 25-user peak missed its p95 target by 47.5 ms; MySQL outage detected and survived; rollback rehearsed; 12 Pass, 3 Partial | [`../week-16/INDEX.md`](../week-16/INDEX.md) |
| 17 | `week-17` | Final integration UAT and evaluation | UAT 12 of 12 attempts without help; 6 findings, none Critical or High; regression rerun (backend 120, Flutter 15, Postman 149 of 149); conditional handover | [`../week-17/INDEX.md`](../week-17/INDEX.md); [`handover-statement.md`](../week-17/handover-statement.md); [`test-matrix.md`](../week-17/test-matrix.md) |

## Where the pieces are
| Need | File |
|------|------|
| Setup, run, configuration, API, limits | [`../../README.md`](../../README.md) |
| Example configuration (no secrets) | `backend/.env.example`, `backend/.env.staging.example` |
| Final architecture and why (Option A) | [`../week-17/diagrams/final-architecture.png`](../week-17/diagrams/final-architecture.png), [`../week-17/decision-record-008-architecture-alternatives.md`](../week-17/decision-record-008-architecture-alternatives.md) |
| Decision records | `decision-record-*.md` in each week folder |
| Tests and results | `test-matrix.md` in each week folder; [`../week-17/test-matrix.md`](../week-17/test-matrix.md) for the final regression |
| Failure and recovery evidence | Week 14 tests A to G; Week 16 [`failure-test-results.md`](../week-16/failure-test-results.md) and [`rollback-and-recovery-plan.md`](../week-16/rollback-and-recovery-plan.md); Week 17 UAT-07 to UAT-09 |
| Limitations and risks | [`../week-17/residual-risk-register.md`](../week-17/residual-risk-register.md) (R1 to R42), [`../week-17/handover-statement.md`](../week-17/handover-statement.md) section 3 |
| Who did what, AI assistance | [`../week-17/contribution-record.md`](../week-17/contribution-record.md); README section 14 |
| Screenshots and recordings | Google Drive, one folder per week |

## Known limits carried into the defense
- The 25-user peak missed its p95 target (2,047.5 ms against 2,000 ms); the spike was not repeated after OPcache.
- The reminder worker and scheduler are started by hand; nothing runs them unattended.
- The clean-clone check was not done (AC-65 and R42 stay partly met).
- No sponsor has acknowledged the handover (R37).
- Database account is XAMPP `root` with no password, and the certificate is Caddy's local CA.
