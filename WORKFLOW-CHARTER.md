# Workflow Charter

This is the governing contract for how code gets written, reviewed, merged, released, and rolled back in `workflow-charter-drill`. It implements the fixes called out in `AUDIT.md` and pairs with `BRANCHING.md`, `.github/PULL_REQUEST_TEMPLATE.md`, and `.github/CODEOWNERS`. Where this charter and another document disagree, this charter wins.

## Validation Gates

No pull request may merge into `main` unless **every** gate below is green. A gate is "green" when its check reports success against the exact commit proposed for merge.

| Gate | What it checks | Where it is configured | What a failure means |
|------|----------------|------------------------|----------------------|
| CI Build & Smoke | `npm install` succeeds, the server starts, and `GET /status` returns healthy | `.github/workflows/ci.yml` | The PR cannot merge. A branch that does not boot cannot be trusted on `main`. |
| Unit Tests | All unit tests pass (`npm test`) | `.github/workflows/ci.yml` (a `test` job — not yet present; adding it is the first implementation task) | The PR cannot merge. `package.json` currently has no `test` script, which is why `AUDIT.md` finding 5 exists. |
| Lint | `npm run lint` passes with zero errors | `.github/workflows/ci.yml` (an `lint` job — not yet present) | The PR cannot merge. Style and correctness-cheap bugs are cheaper to catch in CI than in review. |
| Codeowner Review | At least one approval from a listed owner for every touched path | `.github/CODEOWNERS` + GitHub branch protection on `main` | The PR stays blocked until an owner approves. No unowned review, no self-merge on owned paths. |
| Up to Date | The branch has no merge conflicts and includes the latest `main` | GitHub branch protection ("require branches to be up to date") on `main` | The author must run `git fetch origin && git rebase origin/main` (see `BRANCHING.md` section 4) and re-push. |

**Non-negotiable rule:** validation gates are never bypassed to hit a deadline. A merge under a failing gate — even with an admin override, even "just this once," even with the CEO watching — is a violation of this charter and is reverted on discovery. If a gate is wrong (a flaky test, a bogus check), fix the gate through a normal reviewed PR; do not merge around it. The only sanctioned speed-up is the hotfix path in Release Practices, which shortens the *review ceremony* but keeps every gate enforced.

## Release Practices

- **Versioning format:** Semantic Versioning — `MAJOR.MINOR.PATCH` (for example `1.2.0`). MAJOR for breaking changes, MINOR for new features, PATCH for fixes. The repo's existing `1.0.0` in `package.json` and `/status` is the starting point.
- **Tagging command** (run from `main`, after all gates are green and the checklist below passes):
  ```bash
  git tag -a v1.2.0 -m "Release v1.2.0: batch refund support"
  git push origin v1.2.0
  ```
- **Release checklist — all true before tagging:**
  - [ ] `main` is at a commit where every Validation Gate is green.
  - [ ] `package.json` version matches the tag being created.
  - [ ] A `CHANGELOG.md` entry summarizes what shipped in this version.
  - [ ] The release candidate passed a smoke test in a staging environment (`/status` healthy, core endpoints respond).
  - [ ] The tag is created from `main` only — never from a feature branch.
- **Hotfix releases** are a separate, parallel path for production incidents:
  1. Branch `hotfix/<description>` from the **latest release tag**, not from `main`, so the fix is based on exactly what is deployed.
  2. Apply the minimal fix, push, and open a PR into `main` with the standard template.
  3. The same Validation Gates run; codeowner approval is required but limited to the touched paths (one owner, not the full slate).
  4. On merge, immediately tag a PATCH bump: `git tag -a v1.2.1 -m "Release v1.2.1: hotfix checkout 500"` and push it.
  5. Delete the hotfix branch.
- Hotfixes never skip a gate; they only narrow who must approve. The 3am exception is narrower review, never broken gates.

## Rollback Readiness

Two rollback methods, chosen by failure shape.

**Method 1 — `git revert` for shared branch problems.** Applies when a bad commit or merge has landed on `main` but `main` is still the source of truth for forward work and the revert will not lose intended changes. First command the engineer runs:
```bash
git revert -m 1 <bad-merge-sha>   # for a merge commit; use git revert <sha> for a plain commit
```
Then push and open a quick PR so the revert itself is reviewed and the history records why. This is the first-choice method because it preserves history and is safe while other developers are working on top of `main`.

**Method 2 — redeploy from a previous tag for widespread failures.** Applies when a revert cannot help: the failure is a runtime/deploy problem (site down, environment broken), affects data such that reverting code would compound the damage, or the intended change must survive while the broken change is excised. First command the engineer runs:
```bash
git fetch origin --tags && git checkout v1.0.0   # previous known-good tag
```
Then redeploy that exact commit. This is why the tag discipline in Release Practices exists — `AUDIT.md` finding 3 is that the repo has no tags today, which means this method currently has nothing to fall back to.
