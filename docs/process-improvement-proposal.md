# Process improvement proposal

| | |
|---|---|
| Status | **Proposal only. Nothing here is implemented.** |
| Checked on | 2026-12-10, against `main` at `b5256a2db` |
| Replaces | The first draft of 2026-10-26, which had 21 items |

Each accepted item gets its own PR, reviewed against the "Done when" list next
to it. Delete an item from this file when it ships, and delete the file when the
list is empty. Measurements are kept together in [Evidence](#evidence), so the
rest of the text does not go stale when a version or a count changes.

Item numbers come from the first draft. Gaps in the numbering are items that
were dropped; see [Dropped](#dropped).

## Summary

The pipeline is in good shape: the toolchain is locked, job permissions are
narrow, no secrets reach PR jobs, and the safety logic has tests. Five things are
worth fixing first:

1. **Secret scanning is off (R1).** It is a free setting.
2. **An older commit can replace a newer one in production (R6).** This happened
   on 2026-12-03.
3. **Dependabot npm PRs show a green `Build` when nothing was built (R7).** This
   broke `main` on 2026-12-06.
4. **`AGENTS.md` states wrong versions and counts (R13)**, and every agent
   session reads it.
5. **The staging root still serves the old site (R18)**, with Google Analytics
   and Google Fonts.

### Decide on #155 first

[#155](https://github.com/jpcercal/jpcercal.com/pull/155) is open and already
covers part of this list. Two changes are needed before it merges:

- Its deploy lock does not fix the ordering problem in R6.
- Its 30-minute limit on the `image` job is too short. The toolchain update on
  2026-12-03 took 40 minutes there.

| Item | What #155 covers | What is left |
|---|---|---|
| R2 | Removes `peaceiris/actions-gh-pages` | Pin the `docker/*` actions |
| R3 | HSTS, frame, permissions and opener headers | The Content Security Policy |
| R6 | Job timeouts, a deploy lock | Correct ordering, a longer image timeout |
| R18 | One publisher with push retries | The old root site, stale previews |
| R19 | Commit details on each deployment | Rollback steps, failure alert |

## Overview

Effort: XS is under an hour, S is about half a day, M is two to three days.

| ID | Item | When | Effort |
|---|---|---|---|
| R1 | Turn on secret scanning and push protection | First | XS |
| R6 | Deploy `main` in commit order, with timeouts | First | S |
| R7 | Make `Build` mean something on every PR | First | S–M |
| R13 | Correct the docs and remove volatile numbers | First | S |
| R18 | Clean up the staging branch | First | S–M |
| R2 | Pin third-party actions to commit SHAs | Next | XS |
| R4 | Merge the open dependency fixes | Next | XS |
| R5 | Group Dependabot updates, cache the CI image better | Next | S, then M |
| R8 | Run shellcheck and actionlint in CI | Next | S |
| R14 | Remove leftover branches | Next | XS |
| R15 | One local verification command | Next | S |
| R19 | Rollback steps and a failure alert | Next | S |
| R3 | Content Security Policy | Later | M |
| R11 | Run the visual tests in CI | Later | M |
| R20 | Scheduled check of the live site | Later | S |
| R10, R12, R16, R17, R21 | Small optional items | Optional | XS–S each |

## First

### R1: Turn on secret scanning and push protection

Both are disabled, and both are free on public repositories. People and agents
push to this repo from laptops, and it has a Cloudflare token in its Actions
secrets, so an accidental commit of a credential is a realistic risk.

The Web Analytics token in `config.yaml` is public by design (locked
decision #7). If scanning flags it, dismiss that alert.

Done when:

- [ ] `gh api repos/jpcercal/jpcercal.com --jq .security_and_analysis` shows
      `secret_scanning` and `secret_scanning_push_protection` as `enabled`.
- [ ] A normal commit that touches `config.yaml` can still be pushed.

### R6: Deploy `main` in commit order, with timeouts

`ci.yml` has no `concurrency` and no `timeout-minutes`. When PRs are merged
seconds apart, their pipelines run side by side and the last one to finish wins,
even if its commit is older. The live checks do not notice, because they test
whatever is online.

A lock on the `deploy` job alone does not fix this. It stops deploys from
overlapping, but they still run in the order the builds finish. On 2026-12-03 the
newer commit reached the deploy job first, so the older one would still have gone
last.

Queue the whole workflow instead:

```yaml
concurrency:
  group: ci-${{ github.event_name }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name != 'push' }}
```

A push to `main` then waits for the running pipeline and is never cancelled
halfway through a deploy. The event name keeps manual runs on `main` out of that
queue. GitHub keeps only the newest waiting run, so merges in between are skipped
and the latest commit is deployed last. The cost is waiting: a merge can sit
behind one full pipeline.

Set timeouts well above the slowest real run: `image` 60 minutes, `build` 45,
`preview-staging` 30, `deploy` 15, `cloudflare-pages` 30.

Done when:

- [ ] Every job in `ci.yml` has `timeout-minutes`.
- [ ] After three quick merges, the newest commit is the last one deployed.
- [ ] A new bot run for a branch cancels the older run for that branch.

### R7: Make `Build` mean something on every PR

`Build` is the only required check. There are two separate gaps.

**Dependabot npm PRs.** The preview workflow skips them and reports `Build` as
passed. The real build comes from the lock bot, which updates `npmDepsHash` and
starts `ci.yml`. When the bot cannot update a PR, for example because the branch
is behind `main`, it only fails its own scheduled run. The PR stays green. That is
how #164 and #165 were merged and broke `main`, after the bot had flagged both on
three days in a row.

1. In the `gate` job, fail when the branch starts with
   `dependabot/npm_and_yarn/` and no build ran. Do not skip the job instead:
   GitHub counts a skipped required job as passed.
2. When the lock bot cannot update a PR, have it comment on that PR with the
   reason. It already has `pull-requests: write`.

Dependabot's Docker and Actions PRs have no companion bot, so this rule must not
cover them. Until they get a build, start `ci.yml` by hand before merging one.

**Regular PRs.** Lint, HTML and XML validation, and the tests in `tests/` run
only after merge. Add one separate job that runs them against the preview that
was already built, and have `gate` require it. Do not add them to `build-fast`:
`tests/test_pr_preview.py` forbids checks in that job, to keep previews fast.

> **Owner decision.** Locked decision #8 says staging checks are non-blocking.
> This job would block merges, so #8 needs an explicit exception. Lighthouse,
> link checks and browser tests would stay on `main`.

The Dependabot part does not depend on that decision and should go first.

Done when:

- [ ] A Dependabot npm PR with an outdated `npmDepsHash` cannot be merged, and a
      comment says why.
- [ ] The same PR can be merged once the bot's `ci.yml` run passes, including
      when the hash needed no change.
- [ ] Docker and Actions update PRs can still be merged.
- [ ] If decision #8 is amended: a PR with a lint error fails, and a content-only
      PR still finishes in about four minutes.
- [ ] The "Known gaps" list in `docs/ci-cd.md` is updated.

### R13: Correct the docs and remove volatile numbers

`AGENTS.md` and `README.md` give wrong versions for several tools, and wrong
counts for posts and tests. The list is in [Evidence](#evidence). It has grown
since the first draft, so correcting the numbers once is not enough.

Remove version numbers and counts from prose, and name the file that holds the
real value: `package.json`, `Dockerfile`, or the assertions in
`nix/toolchain.nix`. Keep a number only where it explains a rule, and mark the
post count in `README.md` as a historical milestone.

Done when:

- [ ] No tool version in `AGENTS.md` or `README.md` contradicts the locked one.
- [ ] Post and test counts are gone, or labelled as historical.

### R18: Clean up the staging branch

- The root of `staging.jpcercal.com` is still the old site and loads Google
  Analytics and Google Fonts, which the project has since removed.
- Most `pr-*` directories on `gh-pages` belong to closed PRs. This is not only a
  leftover from before the cleanup job: no cleanup ran when #147 to #150 were
  closed on 2026-12-06. GitHub does not start `pull_request` workflows for a PR
  with merge conflicts, which is the likely reason.

1. Replace the old root with a small `index.html` and `404.html`. Keep `CNAME`
   and `.nojekyll`.
2. Add a scheduled job that removes every `pr-*` directory without an open PR,
   including the stray `pr-/`. Reuse `preview-pages.sh`, which already retries
   rejected pushes; it rejects an empty number, so `pr-/` needs a one-time manual
   removal.

Rewriting the branch history to shrink it is a separate owner decision, because
it cannot be undone.

Done when:

- [ ] `curl -s https://staging.jpcercal.com/` contains no `gtag`,
      `googletagmanager` or `fonts.googleapis`.
- [ ] Every `pr-*` directory belongs to an open PR, and that is still true two
      weeks later.

## Next

### R2: Pin third-party actions to commit SHAs

Tags can be moved to different code. `peaceiris/actions-gh-pages` matters most,
because it runs with `contents: write`; #155 removes it. If #155 is not merged,
pin it.

Then pin the three `docker/*` actions in both `ci.yml` and `pr-preview.yml`. They
run with `packages: write`, and `ci.yml` uses them to publish the image that
builds the site. Put the full version in a comment, such as `# v4.1.0`, so
Dependabot can keep it current.

Done when:

- [ ] Every action outside `actions/*` uses a full commit SHA.
- [ ] One `main` run and one PR that rebuilds the image both pass.

### R4: Merge the open dependency fixes

The remaining high-severity npm advisories come from two packages, and Dependabot
has a PR for each: #166 (`@lhci/cli`) and #169 (`wrangler`). These are development
tools and are not part of the published site.

No extra tooling is needed. Dependabot already proposes fixes for indirect
packages, as in #164 and #166.

Done when:

- [ ] #166 and #169 are merged, each after a passing `ci.yml` run on its latest
      commit.
- [ ] `npm audit --package-lock-only` reports no high-severity advisories, or an
      issue names the package that blocks the fix.

### R5: Group Dependabot updates, cache the CI image better

Every npm bump takes over 20 minutes of CI, and more than half of that is
rebuilding the CI image. Skipping browser tests or Lighthouse would save only
three to four minutes, and would remove the checks that make these PRs safe to
merge.

1. Group minor and patch updates of development dependencies in
   `dependabot.yml`, so one weekly PR replaces several. #167 did this by hand for
   four PRs. Keep the Playwright exclusions.
2. Then look at the `Dockerfile`. It copies `package-lock.json` before the single
   step that builds everything, so any npm change rebuilds the native toolchain
   too. Building the native tools in an earlier layer should avoid that. It needs
   a flake output without the npm packages, because `nix/toolchain.nix` currently
   reads the lockfile.

Done when:

- [ ] The next weekly cycle opens one grouped npm PR, and the lock bot updates it.
- [ ] If step 2 is done: the image job for an npm-only change is measurably
      faster, and `nix flake check` still runs.

### R8: Run shellcheck and actionlint in CI

Both tools are in the development shell but not in the CI image, so nothing
enforces them. The `README.md` checklist also covers only two of the six shell
scripts. Add both tools to `tools` in `nix/toolchain.nix` and run them with the
other checks from R7, or in the `build` job on `main` if R7's second part is
declined.

Done when:

- [ ] CI checks all shell scripts and all workflows.
- [ ] A deliberate mistake in a script makes it fail.

### R14: Remove leftover branches

Deleting branches on merge already works. The leftovers are from PRs that were
closed without merging, and from agent branches that never had a PR.

1. Delete those branches once, after checking that nothing on them is wanted.
2. Add to the agent rules in `AGENTS.md`: close an abandoned PR with
   `gh pr close --delete-branch`, and delete a `wt/*` branch when its task ends.

Done when:

- [ ] Every remote branch is `main`, `gh-pages`, or has an open PR.
- [ ] The rule is in `AGENTS.md`.

### R15: One local verification command

The verification section in `README.md` is a list of 14 commands to run by hand.
Add `npm run check` to run them in the same order and stop at the first failure.
The order matters: browser tests rebuild `public/` with localhost URLs, so they
must not run between the production build and the checks that read it.

Done when:

- [ ] `npm run check` passes on a clean checkout inside the Nix shell.
- [ ] With a deliberate lint error, it fails and names the step.
- [ ] `README.md` points to the command.

### R19: Rollback steps and a failure alert

The live checks run after the deploy (locked decision #8), so a failure means the
problem is already online. Nothing in the docs says what to do then.

1. Add a short rollback section to `docs/ci-cd.md`: when to roll back in the
   Cloudflare dashboard, and when to revert on `main`.
2. When `deploy` or `cloudflare-pages` fails, open a GitHub issue, or comment on
   the one already open. Use a separate job with only `issues: write`; no new
   secret is needed.

Git tags for each deploy are not needed once #155 records the commit on every
Cloudflare deployment. They would also give `contents: write` to the one job that
holds the Cloudflare token.

Done when:

- [ ] The rollback section exists and has been tried once.
- [ ] A forced failure creates one issue, and a second failure does not create
      another.

## Later

### R3: Content Security Policy

#155 adds the simpler security headers. A policy that limits scripts is the
remaining step. The risk today is low, because the site is static and takes almost no
user input, so this is extra protection and not urgent.

- **Scripts:** allow `'self'`, `https://static.cloudflareinsights.com`, and the
  hashes of the two inline scripts (theme setup and the 404 path). Compute the
  hashes from the built `public/` files, because Hugo minifies the output.
- **Search:** Pagefind uses WebAssembly and needs `'wasm-unsafe-eval'` in
  `script-src`.
- **Analytics:** the beacon sends data to `https://cloudflareinsights.com`, which
  must be in `connect-src` next to `'self'`.
- **Styles:** article tables use inline `text-align` styles. Leave `style-src`
  and `default-src` out at first, or replace those styles with classes.

Staging cannot test this: GitHub Pages ignores `static/_headers`. Test the
production build locally with `wrangler pages dev public`, then ship it as
`Content-Security-Policy-Report-Only`, and enforce it after browsing the live
site without violations.

Done when:

- [ ] Search, the theme switch, the 404 page and analytics work in both languages
      with no violations in the browser console.
- [ ] CI fails if an inline script changes and its hash does not.
- [ ] `bin/verify-pages.sh` checks the header.

### R11: Run the visual tests in CI

`e2e/visual.spec.js` is skipped in CI. Linux baselines are already in
`e2e/visual.spec.js-snapshots/`, but they date from October and CI has
never compared against them.

1. Regenerate the `*-linux.png` files inside the CI image, which has fixed fonts
   and a fixed Chromium.
2. Delete the `contact-*` images; that page no longer exists.
3. Remove the CI skip and run the tests on `main` without blocking. Make them
   blocking once they are stable.

New posts change the home page, so use fixed content or mask the post list.
Otherwise every article will need new baselines.

Done when:

- [ ] Two runs of the same commit pass.
- [ ] Publishing an article does not fail the tests, and a deliberate style change
      does.

### R20: Scheduled check of the live site

The live site is checked only after a deploy. Between deploys, a change in
Cloudflare settings or an expired certificate would go unnoticed. Add a light
mode to `bin/verify-pages.sh`, without Lighthouse and link checks, and run it
weekly. Report failures through R19, so do that first.

Cloudflare Health Checks are not an alternative: they are not on the Free plan.

Done when:

- [ ] The scheduled run passes for a month without false alarms.
- [ ] A forced failure raises the R19 alert.

## Optional

Worth doing only alongside related work.

- **R10: Test the escaping in `search.js`.** The search index is built from the
  site's own posts, so an attacker has no obvious way in. A small test would still
  catch a removed `escapeHtml` call.
- **R12: Test `check-bilingual.py`.** Most mistakes in it already fail loudly,
  because it requires matches. The exception is the pattern that finds `ref`
  shortcodes: if it stops matching, those references are silently not checked.
- **R16: Add a short PR template** with the bilingual checklist and the rule about
  never committing `content/design-system/`.
- **R17: Tidy the repo.** Move the two homepage screenshots out of the root, and
  replace the personal paths in `.env.dist` with placeholders.
- **R21: Keep Lighthouse scores for longer than seven days**, for example with a
  longer artifact retention. Do not commit them to `main`.

## Dropped

These were in the first draft and should not be picked up again without new
evidence.

| Item | Why |
|---|---|
| R4: a custom lockfile-refresh bot | Dependabot already fixes indirect packages here |
| R5: a lighter CI path for bot PRs | The image build is the slow part, not the tests |
| R9: guards for fork PRs in `ci.yml` | `ci.yml` has no `pull_request` trigger, and a test enforces that |
| R9: remove `--commit-dirty=true` | The flag only silences a warning and labels the deployment; it never blocks one |
| R9: a test for matching preview paths | #155 removes the duplicated setting. Reconsider if #155 is not merged |
| R14: `--delete-branch` on merges | Branches are already deleted on merge |
| R18: Cloudflare previews for PRs | They would put the Cloudflare token in PR jobs |
| R19: a Git tag for each deploy | See R19 |
| R21: an error-reporting Pages Function | Conflicts with locked decision #6, which keeps the site fully static |
| R21: extra console warnings on staging | Too little benefit for the added code |

## Locked decisions

Only R7 asks for a change: an exception to decision #8 for cheap checks on PRs.
Everything else stays within the locked decisions in `AGENTS.md`.

## Evidence

Collected on 2026-12-09 and 2026-12-10. These values are a snapshot and are not
meant to be updated.

**Deploy order, 2026-12-03 (R6).** Times are UTC.

| Commit | Order on `main` | Deploy finished |
|---|---|---|
| `4dd11d256` (#159) | Older | 08:10:17 |
| `a6501f033` (#157) | Newer | 08:09:57 |

The next deploy finished at about 08:31. Both live checks passed.

**Broken `main`, 2026-12-06 (R7).** The runs for #164 and #165 failed with an
`npmDepsHash` mismatch. They are the only failed `main` runs since PR checks moved
out of `ci.yml` on 2026-10-24. The lock bot's runs on 2026-12-03, 12-04 and 12-05
reported both PRs as `flake.nix differs from trusted main`. #167 fixed `main`.

**CI time for an npm bump (R5).** Three bot runs, October to December:

| Step | Time |
|---|---|
| Build and push the CI image | 12–15 min |
| Browser tests | 1–2 min |
| Lighthouse | under 2 min |
| Whole run | 21–26 min |

**Docs compared with the repo (R13).**

| Claim | Docs | Actual |
|---|---|---|
| Wrangler | 4.147.0 | 4.152.0 |
| Biome | 2.5.13 | `^2.6.2` |
| Playwright | 1.63.0 | 1.64.1 |
| Hugo | 0.166.0 | 0.168.0 |
| Nix builder image | 2.35.2 | 2.36.0 |
| Post bundles | 76 (`AGENTS.md`), 75 (`README.md`) | 78 |
| Smoke tests | 18 | 32 `test()` declarations, some run several times |

**npm advisories (R4).** `main` has 12, of which 9 are high. In the lockfile of
#166 the high ones from `@lhci/cli` are gone; in #169 the ones from `wrangler`
are gone.

**Staging (R18).** 89 `pr-*` directories, 78 of them without an open PR.

**Branches (R14).** All 45 PRs checked that were merged before 2026-10-27 had their
branch deleted within seconds. Of the leftover branches not created by a bot, 9
belong to PRs closed without merging and 2 never had a PR.

**External behavior.** Pagefind's
[hosting docs](https://pagefind.app/docs/hosting/) and Cloudflare's
[Web Analytics FAQ](https://developers.cloudflare.com/web-analytics/faq/) list the
policy sources used in R3. Cloudflare's
[Health Checks page](https://developers.cloudflare.com/health-checks/) lists plan
availability.
