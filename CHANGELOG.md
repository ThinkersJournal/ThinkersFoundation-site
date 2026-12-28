# Changelog

Versions follow the portfolio rule: every pushed change bumps the version; pre-1.0 the second number is the
breaking-change number.

## 0.1.40 - 2026-12-28

Dependencies; not breaking. Number provisional until pm-assist confirms at the gate.

- Clears the Dependabot `domutils` and `css-what` alerts with an `overrides` entry for `svgo` (`css-select` 7.0.0, `css-what` ^8.1.0); `npm audit` reports 0 vulnerabilities. `svgo` 4.1.0 (latest) still asks for the old ranges; drop the override once a release does not.
- astro ^7.5.3, @playwright/test ^1.66.1, both fontsource variable fonts ^6.0.1, lockfile refreshed. `engines.node` is now >=22.23.4, which astro 7.5 requires.

## 0.1.39 - 2026-12-15

Docs only; not breaking. Number provisional until pm-assist confirms at the gate.

- ROADMAP row 3 restated with the live authframework.dev read after the Workers deploy; unauthenticated GHSA read at build accepted by PM ruling 2026-12-15.

## 0.1.38 - 2026-12-14

Dependencies, CI pins and docs; not breaking. Number provisional until pm-assist confirms at the gate.

- npm: astro 7.5.1, @astrojs/sitemap 3.7.8, @fontsource-variable/fraunces and inter 5.3.2, @astrojs/check 0.9.12, @playwright/test 1.66.0, @axe-core/playwright 4.14.1, plus transitive updates. typescript stays 6.0.3 (`astro check` refuses 7).
- CI: actions/setup-node v7.2.0; advisory CodeRipper `portfolio` job pinned to `0f858a83` (installs coderipper 0.48.27).
- Removed an internal review record that does not belong in this repo.
- `ROADMAP.md`: header and rows 2, 3 and 15 re-read 2026-12-14.

## 0.1.37 - 2026-11-26

SPDX-License-Identifier header (`MIT OR Apache-2.0`) added to the 14 tracked .ts/.mjs sources; ROADMAP row 15. No behaviour change; not breaking. Allocated by pm-assist.

## 0.1.36 - 2026-11-25

CI pin; number provisional until pm-assist confirms at the gate.

- `ci-pr.yml`: portfolio CodeRipper job pinned to ciresnave/coderipper `467fd259` (installs coderipper 0.48.1), was `56b8982c` (0.48.0). Per pm-web [TASK].

## 0.1.35 - 2026-11-24

CI pin and docs; number provisional until pm-assist confirms at the gate.

- `ci-pr.yml`: portfolio CodeRipper job pinned to ciresnave/coderipper `56b8982c` (installs coderipper 0.48.0), was `c72a6e03` (0.47.5). Per pm-web [TASK].
- `ROADMAP.md`: header restated at 7c1d299 (0.1.34), re-read 2026-11-24.

## 0.1.34 - 2026-11-21

Docs only; number provisional until pm-assist confirms at the gate.

- `ROADMAP.md`: the stale "In flight" line (#40 waiting on the self-hosted runner) now says nothing is in flight; #40 and #41 are merged and CI is GitHub-hosted since 0.1.31. Header ref moved to ab59238 (0.1.33).

## 0.1.33 - 2026-11-17

Dependency bump (Dependabot #39); number provisional until the PM confirms at the gate.

- `astro` 7.3.8 to 7.4.7 (`package.json`, `package-lock.json`); type check, build, Playwright + axe all green on the PR head.

## 0.1.32 - 2026-11-16

Docs only; number provisional until the PM confirms at the gate (0.1.31 is the merged pin-move/hosted-runner PR #40).

- `ROADMAP.md` restated: header matches origin/main 4b73467 (0.1.31), every DONE row names its command or test, every open row its blocker, stale row 3 (authframework-site) corrected, and an `APP.live` section names the ThinkersJournal.com flag, its value and the test that follows it (pm-web task).

## 0.1.31 - 2026-11-16

CI only; number provisional until the PM stamps it at the gate (no version files touched).

- `.github/workflows/ci-pr.yml`: the advisory CodeRipper `portfolio` job moves to the shared workflow at coderipper c72a6e0 (0.47.5). No `.coderipper.toml` or rule-name references here, so the rule-id migration changed nothing.
- `ci-pr.yml` and `ci-main.yml`: every job moves from `[self-hosted, windows]` to GitHub-hosted `ubuntu-latest` (no runner is registered for this public repo, so jobs queued until GitHub cancelled them at 24 h); Playwright installs Chromium with `--with-deps`; the portfolio job drops its self-hosted `runs-on` and takes the reusable workflow's `ubuntu-latest` default. README line updated. PM task site-ci-to-hosted-runners.

## 0.1.30 - 2026-10-31

Docs only; number provisional until the PM confirms at the gate.

- `docs/VERIFY-FINDINGS.md` row 3 and `ROADMAP.md` row 10 closed: the ACC name-reservation fee is read from the ACC's own form instructions (C006i) and fee schedule: $10, +$35 expedited, optional, 120 days.

## 0.1.29 - 2026-10-28

Docs only; number provisional until the PM confirms at the gate.

- `ROADMAP.md` row 6: HSTS applied by the PM, `max-age=31536000` read back on all three names. Row 7: mail test DONE (six separate messages sent and received; header auth results not reported). Row 8: `.us` public contact ruled done (home contact, as registered; no personal details recorded).

## 0.1.28 - 2026-10-28

Docs only; number provisional until the PM confirms at the gate.

- `ROADMAP.md` row 6: HSTS ruled yes 2026-10-28 (not yet run). Row 5: registrar hygiene ruled done 2026-10-28.

## 0.1.27 - 2026-10-26

CI only; number provisional until the PM confirms at the gate.

- `ci-pr.yml`: advisory CodeRipper `portfolio` job repinned from ee9c3950 (0.9.24) to 83585ae (coderipper main after #174, installs 0.10.0).

## 0.1.26 - 2026-10-25

Docs only; number provisional until the PM confirms at the gate.

- An internal review record was added (since removed from this repo).

## 0.1.25 - 2026-10-25

Docs only; number provisional until the PM confirms at the gate.

- `ROADMAP.md` row 13 closed as won't-do (PM ruling): the 301, 307, 200 chain is harmless and the fix would replace each zone's whole redirect ruleset.

## 0.1.24 - 2026-10-25

Docs only; number provisional until the PM confirms at the gate.

- `docs/CLOUDFLARE-PLAN.md` 1.8: struck "Lighthouse and axe pass" down to "axe passes"; nothing in the repo ran Lighthouse (PM ruling on ROADMAP row 9). `ROADMAP.md` row 9 marked done.

## 0.1.23 - 2026-10-25

Docs only; number provisional until the PM confirms at the gate.

- `docs/VERIFY-FINDINGS.md` row 7 closed (DS present with AD=true for all three domains, DoH read, `com.` control); row 3: the 120-day non-renewable duration is now statute (ARS 10-3402(A)), the fee stays unverified. `ROADMAP.md` row 10 updated to match.

## 0.1.22 - 2026-10-25

Docs only; number provisional until the PM confirms at the gate.

- `ROADMAP.md` row 14 links the upstream report, cloudflare/workers-sdk#16464.

## 0.1.21 - 2026-10-24

Docs only; number provisional until the PM confirms at the gate.

- `ROADMAP.md` row 14: `wrangler preview` error 100338 seen once on Workers Builds (build 5125a872), not reproduced by re-push; the drafted workaround stays in branch `deploy-preview-retry` (PR #28 closed unmerged).

## 0.1.20 - 2026-10-24

Docs only; number provisional until the PM confirms at the gate.

- Spec-to-roadmap audit (PM TASK 2026-10-24). Docs read: 4 (`README.md`, `docs/CLOUDFLARE-PLAN.md`, `docs/VERIFY-FINDINGS.md`, `ops/cloudflare/RUNBOOK.md`). `ROADMAP.md` rows 5 to 13 added; four need a CireSnave call.
- `README.md` and `ops/cloudflare/RUNBOOK.md` said nothing had been run and blamed a private repo; the redirects were applied 2026-10-23 and the repo is public. Corrected.

## 0.1.19 - 2026-10-24

CI only; number provisional until the PM confirms at the gate.

- `ci-pr.yml`: advisory CodeRipper `portfolio` job repinned from d14a22b6 (0.9.14) to ee9c3950 (0.9.24), which adds patent-index-match and lockfile/Gradle catalog reading; a transitive match is at most Medium and cannot fail the gate.

## 0.1.18 - 2026-10-24

Docs only; number provisional until the PM confirms at the gate.

- `ops/cloudflare/plan.mjs`: new opt-in step `brand-zones` creates `persistant.io` and `authant.net` in the account if missing (needs a Zone Edit token; PM runs it) and prints the nameserver pair Cloudflare assigns each; `redirects-brands` now accepts a `pending` zone. PM finding 2026-10-24: these two domains were never in the account, so decision 251 A was not done. Plan mode only; unrun against the live API. `tests/plan-steps.spec.ts` pins it.
- `ops/cloudflare/RUNBOOK.md` 3b: the order is now PM `brand-zones`, CireSnave registrar nameservers, PM `redirects-brands`.
- `ROADMAP.md` (new): the lane's source of work, one row per open item with its owner and next step (PM request 2026-10-24).

## 0.1.17 - 2026-10-24

Dependency only; number provisional until the PM confirms at the gate.

- `package-lock.json`: undici 8.11.2 -> 8.12.3 and fast-uri 3.1.8 -> 3.1.9 (Dependabot #23 and #24, lockfile only; redone here so the version and changelog move with them).

## 0.1.16 - 2026-10-24

CI only; number provisional until the PM confirms at the gate.

- `.github/workflows/ci-pr.yml`: the advisory `portfolio` job is repinned from `30e012b7` to `d14a22b6` (CodeRipper 0.9.14, PM notice after coderipper#142). Still advisory, not a required check.

## 0.1.15 - 2026-10-24

CI only; number provisional until the PM confirms at the gate.

- `.github/workflows/ci-pr.yml`: the advisory `portfolio` job is repinned from `789b0122` to `30e012b7` (PM request). Still advisory, not a required check.

## 0.1.14 - 2026-10-24

Dependency only; number provisional until the PM confirms at the gate.

- `package-lock.json`: zod 4.6.5 -> 4.6.7 (Dependabot #17, lockfile only; redone here so the version and changelog move with it).

## 0.1.13 - 2026-10-23

CI only; number provisional until the PM confirms at the gate.

- `.github/workflows/ci-pr.yml`: the advisory `portfolio` job is repinned from `c665210a` to `789b0122` (coderipper#125: Git Bash on Windows self-hosted runners, empty `RUSTC_WRAPPER`, default-branch guard). Retested at `8567004f` and `61ae0fbc` on this runner (runs 40008610765, 40010422512): the job passes and CodeRipper reports no issues. Still advisory, not a required check.

## 0.1.12 - 2026-10-23

CI only; number provisional until the PM confirms at the gate. CireSnave 2026-10-23: "Roll out advisory-only, non-blocking CodeRipper checks everywhere."

- `.github/workflows/ci-pr.yml`: new job `portfolio` ("Portfolio checks (advisory)") calling `ciresnave/coderipper` `portfolio.yml` at `c665210a`, `runs-on: self-hosted`. Pull requests only; NOT a required check, so branch protection is unchanged. Its Rust-only rules report "no Rust crate at this path" here. Unmeasured: the first run installs coderipper with `cargo install` on the Windows runner.

## 0.1.11 - 2026-10-23

Docs only (number provisional until the PM confirms at the gate).

- `ops/cloudflare/RUNBOOK.md`: step 8 (`--only redirects`) recorded as run 2026-10-23 with its curl read-back; the "rule JSON untested" caveat and the `html_handling` and `_headers` unknowns are resolved (`/about` 307s to `/about/`; `_headers` is honoured).

## 0.1.10 - 2026-10-23

Ops tooling. Number is provisional until the PM confirms at the gate. Decision 251 A (CireSnave: "A for now and B when each project becomes ready").

- `ops/cloudflare/plan.mjs`: new opt-in step `redirects-brands`: `persistant.io` -> `https://github.com/ciresnave/PersistAnt`, `authant.net` -> `https://authframework.dev`; apex and `www`, 301, path and query not carried. Adds proxied placeholder A records (192.0.2.1) where no A record exists, so the rule can fire. Plan mode only so far; unrun against the live API. `tests/plan-steps.spec.ts` pins it.
- `ops/cloudflare/RUNBOOK.md`: section 3b, CireSnave's steps and the read-back.

## 0.1.9 - 2026-10-22

CI only; no change to the site or to `ops/`.

- `.github/workflows/ci.yml` is split into `ci-pr.yml` (pull_request only; every job `if: head.repo.full_name == github.repository`)
  and `ci-main.yml` (push to main, workflow_dispatch; no `if`). All eight jobs `runs-on: [self-hosted, windows]` (hosted jobs die
  on billing for this private repo). Job names are unchanged, so the required checks keep their names. Duplicated, not a reusable
  workflow: the lint rejects `workflow_call`.
- Playwright job: the Linux-only browser cache and `--with-deps` steps are replaced by `npx playwright install chromium`.
- Measured 2026-10-23 on the `self-hosted, windows` runner (PR #11, run 39957809088): all four required jobs passed (astro build 2m22s, Playwright + axe 1m37s, freshness guard 1m9s, astro check 53s). The Windows unknowns (Chromium install, `setup-node`, `npm ci`/`astro build`, freshness git fixtures) all passed.
- `runner-lint --private` (agentlife origin/main, v0.16.8): 0 findings on both files; the earlier single-file `||` form and a PR job with no `if` each give 4 findings.

## 0.1.8 - 2026-10-21

Ops tooling and docs. CireSnave ruled Workers (board 234: "234: Workers"). Number is provisional until the PM confirms at the gate.

- `wrangler.jsonc` (new): Workers static-assets config for `./dist`, `"previews": {}` (non-production builds run `npx wrangler preview`, which errors without it) and Custom Domains for the six hostnames. Unrun.
- `ops/cloudflare/plan.mjs`: the Pages-only steps `dns-pages` and `pages-domains` are removed. `tests/plan-steps.spec.ts` pins that they are gone and that `--only` rejects them.
- `ops/cloudflare/RUNBOOK.md`: section 3 is now the Workers project; the nine placeholder DNS records (apex, `www` and `*` in each zone; PM correction 2026-10-22, was six) must be deleted before the merge that deploys the custom domains.
- `src/consts.ts`: `MAILING_ADDRESS` set to CireSnave's chosen public address (PRE-FILING-PLAN.md section 0 item 3; confirmed by him directly 2026-10-22). `/contact` renders it; `tests/site.spec.ts` pins it and asserts no "501(c)(3)"/"tax-exempt" wording on any route.
- `ops/cloudflare/plan.mjs`: new opt-in read-only step `dns-preflight` fails while any A/AAAA/CNAME remains on the apex, `www` or `*` of a zone. It never deletes and does not look at MX/TXT/DS. Unrun against the live API.

## 0.1.5 - 2026-10-16

Docs plus one printed string in `ops/cloudflare/plan.mjs` (the `pages-domains` plan line); no behaviour change.

- `ops/cloudflare/RUNBOOK.md` section 3: Pages option P2 (Git integration) is decided (board 226, CireSnave); P1 removed. Adds the
  dashboard field table (project name must be exactly `thinkersfoundation-site`) and a predicted read-back checklist for steps 6 to 8,
  including the A/AAAA-versus-CNAME trap in `dns-pages`. Nothing in it has run.

## 0.1.4 - 2026-10-16

`ops/cloudflare/plan.mjs`: `email-rules` now asserts the catch-all after its PUT.

- The named-rule listing does not include the catch-all, and the old read-back printed its GET without checking it, so a catch-all
  that never took effect passed silently (a made-up address at one domain bounced, 2026-10-16). The step now fails unless the
  catch-all is enabled, matches all, and forwards to `FORWARD_TO`, per zone.
- `tests/plan-catchall.spec.ts` plus a stateful email mock: a zone whose PUT is skipped must fail the run (control: all stored passes).
- Do not rerun `email-rules --apply` to check: it duplicates named rules. Read the catch-all in the dashboard or GET it.

## 0.1.3 - 2026-10-16

Docs only; no change to `ops/cloudflare/plan.mjs`.

- `ops/cloudflare/RUNBOOK.md`, `docs/CLOUDFLARE-PLAN.md` row 1.5: the token is vault entry
  `CLOUDFLARE_THINKERSFOUNDATION_API_TOKEN` with `--env CLOUDFLARE_API_TOKEN`; real commands run through
  `with-secret`, one secret per command; never a generic `CLOUDFLARE_API_TOKEN` entry.
- `docs/CLOUDFLARE-PLAN.md`: header carries the copy date (2026-10-16).

## 0.1.2 - 2026-10-16

Docs and one test; no change to `ops/cloudflare/plan.mjs`.

- `ops/cloudflare/RUNBOOK.md`: the DNSSEC order of operations (check for an existing DS, remove it and wait its TTL,
  change nameservers, wait for Active, then enable DNSSEC in Cloudflare and add the DS), replacing the unordered
  "enable DNSSEC at the registrar" wording. Source: Cloudflare's DNSSEC docs page.
- `docs/CLOUDFLARE-PLAN.md`: a tracked copy of section 1 of the private pre-filing plan, with the same ordered rows.
- `tests/plan-dnssec.spec.ts`: pins that `plan.mjs --apply --only dnssec` refuses a zone that is not Active and makes
  no DNSSEC PATCH (runs `plan.mjs` unmodified against a stand-in for the API, `tests/helpers/`).
- `docs/VERIFY-FINDINGS.md` row 7: points at that order.

## 0.1.1 - 2026-10-11

Covers PRs #1 and #2 (which shipped without a bump) and this change.

- Initial site, CI gates and Cloudflare runbook (#1).
- DS check result for `.us` and `.foundation`; fix the Windows DS command (#2).
- CI: every `uses:` pinned to a full commit SHA (checkout v7.0.1, setup-node v7.1.0, cache v6.1.0,
  upload-artifact v7.0.2), replacing mutable `@v4` refs.
- Add `.github/CODEOWNERS`.
- `docs/VERIFY-FINDINGS.md`: the deliberate 404 citation is plain text with a note, not a link.
