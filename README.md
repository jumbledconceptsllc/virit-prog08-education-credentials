# ViRit Program 8 — Education Cohort, Assessment & Credentials

Live demo frontend for a ViRit backend stack (`prog-08-education-credentials`,
`stk_2s3wqhkgjxb5`). Fake data only.

Journey: cohort setup → enrollment (capacity/waitlist) → tuition payment →
late submission → grading (self-grade refused) → appeal → regrade → QR
credential issue (registrar only) → public verify → revoke → verify fails
and the credential leaves search/cache.

Backend: 22 components, 9 tables, 11 guarded flows, search index
`ed-credentials`. The page calls ViRit with a scoped client key limited to
the `ed*` flows. Findings: [findings.md](findings.md).
