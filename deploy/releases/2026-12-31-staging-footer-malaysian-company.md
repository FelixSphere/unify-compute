---
environment: staging
action: release
outcome: success
run: 52978498986
commit: 3ee9e2821d3a4589ddb4bc2be29231089f77d13f
compute_api_image: ghcr.io/felixsphere/unify-compute-api@sha256:577de6b8515cd3ef3778fdb37959df49baf9b4f4ee58ea59bae1a66ce30b0988
site_image: ghcr.io/felixsphere/unify-compute-site@sha256:e4940f48fff9106fd779a464fa33ab00e6d6675c02040c3328e1646a69113370
previous_compute_api_image: ghcr.io/felixsphere/unify-compute-api@sha256:577de6b8515cd3ef3778fdb37959df49baf9b4f4ee58ea59bae1a66ce30b0988
previous_site_image: ghcr.io/felixsphere/unify-compute-site@sha256:b0347e7d086c4d736463919a630f54a72d5f5c8416df1bae4756f7e286b164c1
hotfix: false
---

# 2026-12-31: the Malaysian company in every public footer (#174), on staging

## What shipped

Site only. `b0347e7d…` (8061013) → `e4940f48…` (3ee9e28), published by
publish-image run 52977976221 (tag `footer-malaysian-company-2026-12-31`).
compute-api `577de6b8…` (72a4d30) unchanged. The operator confirmed the
company name, number and address on 2026-12-31 and asked for the release.

- 046ad8d feat(site): name the Malaysian company in every public footer. Also
  one sentence on the privacy page, whose date is now December 31, 2026.
- 115bedf test(site): check the block in the smoke and browser checks.
- f7dd41a test(api): take last month from the first of the month. A test
  only: `TestDashboardEndToEnd` failed on the 31st of any month.

The rest of 8061013..3ee9e28 is the 2026-11-23 release records. #174 also
added provider hashes to eight `.terraform.lock.hcl` files (no version
change); Terraform was not applied. No migration (schema 0016), no change to
prices, env vars, compose or SSM.

## Before / after

- Before (status run 52977527303): `577de6b8…` / `b0347e7d…`, matching
  `2026-11-23-staging-cross-product-links.md`. IMDS lockdown present. An
  earlier status run, 52977381033, failed in `plan` because the production
  status run was queued at the same time; it did not reach the host.
- Backup `/data/backups/20261231T140653Z-52978498986` (compute 32 tables,
  console 59), copied to
  `s3://unify-compute-staging-backups-871376691052/staging/releases/20261231T140653Z-52978498986/`.
- Only the site container was recreated. All containers showed 0 restarts
  after `up -d` and after 30 s. Smoke passed in full.
- PREVIOUS_RELEASE is `577de6b8…` / `b0347e7d…`, so `mode=rollback` is a
  site-only step with no dump restore.

## What was exercised

From outside, against `site.staging`, `app.staging` and
`staging.compute.unifyai.us`:

1. Headless Chrome at 1440×900 and 375×812 on `/`, `/zh`, `/ar`, `/privacy`,
   `/zh/privacy`, `/ar/privacy`, `/start`, `/marketplace` and the 404, and on
   the app host's `/login`, `/signup` and 404 in English, Chinese and Arabic.
   Each page has exactly one block, with the exact company line and address,
   inside the viewport, no sideways scroll, no page errors. The country is
   马来西亚 / ماليزيا on the Chinese and Arabic pages, except on the app host's
   404 (below). The same check failed on every page of production beforehand.
2. `/privacy` has the sentence "UNIFY AI SDN. BHD. is a company registered in
   Malaysia. Contracts and payments may be handled by FelixSphere LLC, a US
   company.", and its footer still names FelixSphere LLC.
3. The visible text of seven site pages and five app pages differs from the
   previous build only by the block, the privacy sentence and its date.
4. Log-in form with a made-up account: 401, "Incorrect email or password."
   shown. `/billing` signed out goes to `/login`. The sign-up link works.
5. Status codes of ten site paths, eight app paths and the API's `/healthz`,
   `/compute/v1/skus`, `/compute/v1/templates` and `/compute/v1/jobs` (401
   without a key) are the same as before.

## What this does not prove

- No real account was logged in or created. compute-api did not change.
- The app host's 404 page is English in every language: it loads no script,
  so nothing on it is translated, "Malaysia" included. That predates this
  release (#174's description says otherwise).
- The translations have had no native review.
