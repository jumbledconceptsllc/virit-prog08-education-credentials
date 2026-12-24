# Program 8 — Education Cohort, Assessment & Credentials — findings

Dec 21, 2026. Fake data only. Education-buyer end of the spectrum.
Tony send HELD until all 12 programs exist — nothing sent.

## Status: BUILT and journey-tested Dec 21, 2026

Stack prog-08-education-credentials (stk_2s3wqhkgjxb5): 22 components,
9 tables, search index ed-credentials, 11 flows. Journey tag edvpypux.
Frontend site files ready with `__CLIENT_KEY__` placeholder; publish awaits
client key + repo + Pages, same as programs 1–7.

Components (catalog-verified, no substitutions): access-control,
auth-tokens, password-hasher, one-time-codes, calendar-files, dates, money,
pdf-builder, templates, qr-generator, code-scanner, file-storage,
search-engine, cache, flagsmith-flags, input-validation, geo, cron-schedule,
ids, python-slugify, humanize, push-notifications. Bundles touched: auth-kit,
document-kit, notifications-kit, validation-kit, scanning-suite territory.

Design: 9 tables (ed_students, ed_cohorts, ed_enrollments, ed_assignments,
ed_submissions, ed_appeals, ed_credentials, ed_audit, ed_notifications),
11 flows (edSetupCohort demo setup, edEnroll, edPayTuition, edSubmit, edGrade, edAppeal,
edDecideAppeal, edIssueCredential, edVerifyCredential, edRevokeCredential,
edSearch). State machines: enrollment enrolled/waitlisted (capacity 2,
enforced in-flow with $lt), submission submitted→graded→appeal→regraded,
credential issued→revoked. Casbin: INS-1 instructor (grade, decide appeal),
REG-1 registrar (issue, revoke); students and public verifier hold no
privileged rights. Seed: COH-1 capacity 2, tuition 150000¢, STU-1..3,
ASN-1 due 2027-02-01 max 100.

What works: enroll 466ms; duplicate enroll 409 unique; second enroll fills
capacity 466ms; third waitlisted 393ms; unknown student 404; waitlisted
pay 409; pay $1,500.00 320ms; double-pay 409; waitlisted submit 409; late
submit 499ms indexed; self-grade 403; over-max grade 400; grade 82 506ms;
re-grade 409; appeal by non-owner 403; appeal 633ms; student decides own
appeal 403; regrade to 91 681ms; re-decide 409; instructor issues
credential 403; registrar issues QR+PDF+cache+search 911ms; public verify
valid 275ms; search found submission+credential 455ms; instructor revokes
403; registrar revokes 486ms (cache deleted, search doc removed); verify
revoked 409 "credential revoked" 355ms; re-revoke 409; search after revoke
returns only the submission doc — credential gone; cache get after revoke
returns {}. Consistency: regraded 91 = transcript text = credential
gradePoints = verify output; tuition fee 150000¢ = paid = $1,500.00
formatted. Warm steps 261–911ms.

## Defects

### VIR-ED-001 S1 — Flagsmith cold start 503 after 75.5s (known recheck)
flagsmith-flags.getFlag {name:"ed-auto-credential"} first call → 503
component_unavailable after 75,478ms, retryable, "still starting… up to
4 minutes". Same class as prog02/04/06/07.

### VIR-ED-002 S2 — dates.isValidDate still accepts Feb 30 (known recheck)
{"date":"2027-02-30"} → valid:true, 612ms. A due-date or issued-on of
Feb 30 would pass the submit guard.

### VIR-ED-003 S2 — search auto-index absent (known recheck)
Direct data.insert credential "directonlyedvpypux" → edSearch found 0.
Only flow-indexed documents are discoverable.

### VIR-ED-004 S2 — no date comparison/arithmetic; counters caller-maintained
Late vs on-time cannot be derived in-flow (submittedOn vs dueOn has no
compare operation), so `late` is a caller-supplied flag a student could
lie about. Capacity decision itself works in-flow ($lt enrolled_count <
capacity), but enrolled_count maintenance is caller-computed
(newEnrolledCount input) — a caller bug silently over/under-fills the cohort.

### VIR-ED-005 S3 — first-call latency spread
First cache set 10,957ms; first credential-issue attempt (QR/PDF/file
cold) 10,529ms even though it was refused by role; createIndex 4,205ms.
Warm journey steps 261–911ms.

### VIR-ED-006 S3 — schema/capability discovery by trial and error
data.list and data.query are unknown capabilities (row reads outside flows
have no obvious name); stack.saveFlow requires {name, definition} wrapper,
learned from schema errors. Errors are clear, shapes unguessable.

### VIR-ED-007 S3 — no partial-unique constraint: duplicate credential issue
Issuing a second credential (CRED2) for the same student+submission
succeeded; uniqueness exists only per-column, so "one active credential
per student per cohort" cannot be enforced by the schema — the flow would
need a select-then-check with a race window.

ntfy publish = server storage only, no device proof (known unproven).
