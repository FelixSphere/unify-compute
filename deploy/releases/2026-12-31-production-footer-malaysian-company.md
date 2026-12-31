---
environment: production
action: release
outcome: success
run: 52979149671
commit: 3ee9e2821d3a4589ddb4bc2be29231089f77d13f
compute_api_image: ghcr.io/felixsphere/unify-compute-api@sha256:577de6b8515cd3ef3778fdb37959df49baf9b4f4ee58ea59bae1a66ce30b0988
site_image: ghcr.io/felixsphere/unify-compute-site@sha256:e4940f48fff9106fd779a464fa33ab00e6d6675c02040c3328e1646a69113370
previous_compute_api_image: ghcr.io/felixsphere/unify-compute-api@sha256:577de6b8515cd3ef3778fdb37959df49baf9b4f4ee58ea59bae1a66ce30b0988
previous_site_image: ghcr.io/felixsphere/unify-compute-site@sha256:b0347e7d086c4d736463919a630f54a72d5f5c8416df1bae4756f7e286b164c1
hotfix: false
---

# 2026-12-31: the Malaysian company in every public footer (#174), on production

Same digests as staging (`2026-12-31-staging-footer-malaysian-company.md`,
run 52978498986). The staging-first gate passed. The workflow ran from
`3ee9e28`, the same commit as staging.

## What shipped

See the staging record. Site `b0347e7d…` → `e4940f48…` (3ee9e28, #174).
compute-api `577de6b8…` unchanged. No migration (schema 0016), no change
to prices, env vars or compose; Terraform was not applied.

## Before / after

- Before (status run 52977392960): `577de6b8…` / `b0347e7d…`, matching
  `2026-11-23-production-cross-product-links.md`. IMDS lockdown present.
- Backup `/data/backups/20261231T141119Z-52979149671` (compute 32 tables),
  copied to
  `s3://unify-compute-production-backups-871376691052/production/releases/20261231T141119Z-52979149671/`.
- Only the site container was recreated. compute-api, postgres and site had
  0 restarts after `up -d` and after 30 s. Smoke passed in full.
- PREVIOUS_RELEASE is `577de6b8…` / `b0347e7d…`, so `mode=rollback` is a
  site-only step with no dump restore.

## What was exercised

Checks 1, 2, 4 and 5 of the staging record, against `compute.unifyai.us`,
`app.compute.unifyai.us` and `api.compute.unifyai.us`: same results. The HTML
of `/`, `/zh`, `/ar`, `/privacy`, `/start`, `/marketplace` and `/ja` is
byte-identical to staging's.

The limits in the staging record's "What this does not prove" apply here too.
