# Testing history: proof-forge

Last updated 17 Dec 2026.

Repository: FChecklist/proof-forge (default branch `master`, not archived). Repo HEAD when this file was written: `a9fbe7a9c2f2af2ba4880f5f1364f797597e5681`.

## 1. Scope and sources

- **Window:** 18 Oct 2026 to 17 Dec 2026. GitHub run times are UTC and were filtered by their UTC date.
- **Master note:** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md (this repo is in section 14, "Other repositories").
- **Registry:** `C:/ct/ops-reg-testing/tests.csv`, line 139 (the only registry row for this repo, for the latest `verify-live` run).
- **CI source:** GitHub Actions run list collected 17 Dec 2026 (221 runs fetched, 205 in window).
- **Repo test commands:** listed in `README.md` and `.github/workflows/ci.yml`. Section 7 lists them. The suites were not run for this file.

## 2. Dated test and check runs

Counts are workflow runs, not test cases. Test case counts are `unverified`.

| Date (UTC) | Layer | What | Count or result | Commit | Source |
|---|---|---|---|---|---|
| 2026-12-17 15:10 | live smoke check | `verify-live` (`verify-live.yml`), latest run, branch `master`. Checks the live site against the signed release from outside | success. In window: 198 of 198 passed | a9fbe7a9c2f2af2ba4880f5f1364f797597e5681 | https://github.com/FChecklist/proof-forge/actions/runs/50084771517 ; `tests.csv` line 139 |
| 2026-11-25 12:16 | integration (server tests) and syntax check | `ci` (`ci.yml`), latest run, branch `p1/mark-139-2026-11-25`. Runs `node test/server.test.mjs` and `node --check` on every script | success. In window: 7 of 7 passed | a7181067b0de7f97b7a7ec70c26842b9069977f4 | https://github.com/FChecklist/proof-forge/actions/runs/45612182872 |

Layers not recorded for this repo in the window (unit, e2e, browser/UI, API, security, performance, independent audit): none in the sources. The 12-step end-to-end journey (`test/journey.cjs`) and the other test files listed in the README do not appear in any run record in the window: `unverified` (see section 6).

## 3. CI run counts per workflow (in window)

| Workflow (file) | Runs in window | success | failure | cancelled or skipped | Oldest to newest (UTC) |
|---|---|---|---|---|---|
| verify-live (`verify-live.yml`) | 198 | 198 | 0 | 0 | 2026-10-18 to 2026-12-17 |
| ci (`ci.yml`) | 7 | 7 | 0 | 0 | 2026-11-07 to 2026-11-25 |
| **Total** | **205** | **205** | **0** | **0** | |

## 4. Latest run per workflow

| Workflow | Date and time (UTC) | Branch | Commit | Result | Run URL |
|---|---|---|---|---|---|
| verify-live | 2026-12-17 15:10 | master | a9fbe7a9c2f2af2ba4880f5f1364f797597e5681 | success | https://github.com/FChecklist/proof-forge/actions/runs/50084771517 |
| ci | 2026-11-25 12:16 | p1/mark-139-2026-11-25 | a7181067b0de7f97b7a7ec70c26842b9069977f4 | success | https://github.com/FChecklist/proof-forge/actions/runs/45612182872 |

## 5. Known failures and flaky results

- **Known failures in window:** none. 205 of 205 runs passed.
- **Flaky results:** none recorded in the sources. GitHub re-run history is not exposed by the run list, so reruns are not counted.
- **Owner-named failures (master note section 15):** none for this repo.

## 6. Gaps and open owner steps

- **CI runs a small part of the suite.** The `ci.yml` run steps are `node test/server.test.mjs` and a syntax check. The README also lists `test/claims.test.cjs`, `test/journey.cjs` (the full 12-step end-to-end) and `test/versions.cjs`. No run record for them exists in the window.
- **No independent audit run is recorded.** `AUDIT.md` is in the repo, but the master note (sections 16 and 21) lists no dated audit run for this repo.
- **Security.** No SAST, DAST or pen-test record exists for this repo in the window.
- **Performance.** No performance or load record exists for this repo in the window.
- **Live check set-up.** The README says the hourly live check starts only once the repository variable `SITE_URL` is set. The 198 `verify-live` runs in window show the workflow ran; the sources do not show when `SITE_URL` was set, so that step is `unverified`.
- **Owner steps (master note section 19):** none of T1 to T5, M1 to M7, A1, A2 or A6 names this repo.

## 7. How to run each suite

From the repo root (per `README.md`):

- `node test/server.test.mjs` (also run by `ci.yml`).
- `node test/claims.test.cjs`
- `PF_DEMO=1 node tools/build-dist.cjs audit-public-key.json && node test/journey.cjs` (full 12-step end-to-end).
- `node tools/build-dist.cjs audit-public-key.json && node test/versions.cjs`
- **Syntax check (also in `ci.yml`):** `for f in js/*.js tools/*.cjs functions/api/*.js; do node --check "$f"; done`
- **Live check (not run locally):** `tools/verify-live.cjs`, started by `verify-live.yml` every hour at minute 17 (cron `17 * * * *`) and by a manual trigger. The exact command is in the workflow file.
- **Deploy (not a test):** `powershell -File tools/deploy.ps1`. Needs a Cloudflare token with D1 edit rights. Do not run as part of testing.

## 8. Links

- Master note: https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md
- Registry row: `C:/ct/ops-reg-testing/tests.csv`, line 139.
