# Workflow Audit: workflow-charter-drill

**Date:** 2026-08-08
**Branch audited:** `main` (`bca9c81`)

This audit examines the repository's history and structure for workflow problems that put the team's collaboration and release process at risk. Evidence was gathered with `git log --oneline --all --graph`, `git branch -a`, `git log --oneline main`, `git log --first-parent --format="%h %s" main`, `git tag -l`, and inspection of `package.json`, `.github/workflows/ci.yml`, `BRANCHING.md`, and the `src/` tree.

## Finding 1 — Commit messages that carry no information

**Evidence:** Direct commits on `main` with placeholder or status-ratcheting messages: `dc08234 ...`, `afdfeeb final final`, `cb3a80b actually last one`, `40db27d last one`, `2c218f1 done`, `b31d0fd ok now`, `032ca3b try this`, `1203ccd fix again`, `48ca038 final`, `a639516 cleaning`, `8d4ad7d misc`, `271cb60 stuff`, `e6a0ddf changes`.

**What it means for the team:** `git log` cannot tell anyone what a commit actually changed. `git bisect` produces messages like "ok now" with no hint of the broken behavior. Code review is impossible retroactively, and `git blame` on any line leads to a dead end. Release notes would be unreadable.

**Risk:** A production bug cannot be bisected, attributed, or described in a hotfix notice. The repository history is effectively non-auditable, which compounds every later problem in this audit.

## Finding 2 — Working-in-progress committed directly to `main`

**Evidence:** `git log --first-parent main` shows 29 direct non-merge commits and only 3 merge commits. A long unbroken run landed directly on `main` with no PR in between: `8db72f8 payment fix urgent` → `2d09b11 patch` → `fad51c3 update payments` → `7b3d8cc minor fix` → `6e9a3f2 hotfix payments` → `fab241f duplicate check` → `c655d72 re-duplicate check`. `BRANCHING.md` explicitly states "Direct pushes are strictly forbidden," yet the history is majority direct pushes.

**What it means for the team:** The documented governance policy is not enforced. Every one of those 29 commits shipped to the shared branch with zero review, zero CI confidence, and no chance to reject. `fab241f duplicate check` followed by `c655d72 re-duplicate check` shows fixes being re-fixed on the shared branch instead of iterating in a feature branch.

**Risk:** Unreviewed, half-finished work reaches the deployable branch. One of these direct commits is the trigger for every future "it worked on my machine" regression, and there is no PR record to interrogate when it does.

## Finding 3 — No release tags despite claimed versioning

**Evidence:** `git tag -l` returns nothing. The repo is 36 commits deep and `package.json` declares `"version": "1.0.0"` while `src/app.js` serves `version: '1.0.0'` from `/status`. `README.md` claims the repo "follows strict DevOps governance."

**What it means for the team:** The version number is aspirational, not verifiable. There is no known-good release point, no reproducible artifact to roll back to, and no way to prove which version is running in an environment.

**Risk:** Rollback is impossible — there is no tag to redeploy. If the deployment breaks, the team cannot `git checkout v1.0.0` because `v1.0.0` does not exist. Any "release" is an unverifiable claim.

## Finding 4 — Feature branches named after people and status, with zero ticket linkage

**Evidence:** The three merge commits reference `Merge johns-feature: integrate auth updates` (`50606a6`), `Merge wip-payments: resolve conflicts and clean up payment logic` (`8e46283`), and `Merge new-ui: integrate UI updates` (`cf01783`). A scan of all 36 commit subjects for ticket references (`#123`, `JIRA-`, `GH-`) returns nothing.

**What it means for the team:** `johns-feature` names a person, not a change; `wip-payments` names a status ("work in progress"), not the actual payment behavior. Nothing in history links a change to a requirement, bug, or ticket, so no change is traceable to a decision or a customer issue.

**Risk:** Audits, release notes, and stakeholder verification are impossible. When a regression surfaces, the team cannot answer "which ticket introduced this and why."

## Finding 5 — The CI pipeline is not a validation gate

**Evidence:** `.github/workflows/ci.yml` runs `npm install`, then `npm start & sleep 5 && curl http://localhost:3000/status`. `package.json` has no `test` script and no linter is configured. There is no build step, no unit tests, no lint, no dependency audit.

**What it means for the team:** A "green" CI check proves only that the server boots and one endpoint responds. `BRANCHING.md` and `README.md` both say PRs require "successful CI/CD pipeline execution," which means the requirement is satisfied by a smoke test. Regressions in `calculateTotal`, `validateToken`, or `processPayment` pass CI untouched because no test ever runs them.

**Risk:** False confidence. Teams merge behind a check that cannot catch the regressions it is trusted to catch, and the gap grows as the codebase grows.

## Finding 6 — Cross-feature merge conflicts resolved directly in merge commits

**Evidence:** Merge `8e46283` is titled `Merge wip-payments: resolve conflicts and clean up payment logic` — conflicts were resolved inside the merge commit itself, on the shared branch, without a PR or review of the conflict resolution.

**What it means for the team:** Conflict resolution is a subtle, high-risk edit. Resolving it in a merge commit means the resolution was never reviewed and never validated by CI in isolation, and it is nearly impossible to `git revert` later because the merge bundles both branches' work with the conflict resolution.

**Risk:** The resolution itself can silently destroy one side's intent. This is precisely the class of change that should get the most scrutiny, and it got the least.

## Summary

| # | Problem | Primary risk |
|---|---------|--------------|
| 1 | Meaningless commit messages | History is non-auditable; can't bisect or explain fixes |
| 2 | Direct WIP commits to `main` | Unreviewed code ships on the deployable branch |
| 3 | No release tags | No rollback point, version is unverifiable |
| 4 | People/status branch names, no tickets | No traceability from change to requirement |
| 5 | CI is a boot-and-curl smoke test | Regressions pass the "gate" that is supposed to stop them |
| 6 | Conflicts resolved inside merges | High-risk resolutions shipped without review |

The remedies for all six are specified in `BRANCHING.md` and `WORKFLOW-CHARTER.md`.
