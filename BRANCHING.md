# Branching Strategy

This document defines the branching model for `workflow-charter-drill`. It is the enforceable contract behind the workflow audit in `AUDIT.md`. Model: GitHub Flow with release tags.

## 1. Branch Naming Convention

Every branch is created from a single prefix plus a short kebab-case description. The description names the *change*, not the person or the status.

| Prefix | Purpose | Example branch name |
|--------|---------|---------------------|
| `feature/` | New user-facing capability or enhancement | `feature/refund-batch-processing` |
| `bugfix/` | Fix for a confirmed, non-critical bug | `bugfix/fix-discount-double-count` |
| `hotfix/` | Critical production incident, branched from the latest release tag | `hotfix/fix-checkout-500` |
| `release/` | Stabilization of an upcoming release (version bump, docs, final smoke) | `release/1.2.0` |
| `chore/` | Maintenance with no user impact (deps, tooling, CI) | `chore/pin-npm-dependencies` |

Rules that apply to every branch:

- kebab-case only, no spaces, no people's names, no "wip"/"final"/"new" status words.
- Append the ticket number when one exists: `feature/PAY-1142-refund-batch`.
- Branches never outlive the change they describe (see lifecycle below).

## 2. Protected Branches

| Branch | Protection setting | Why |
|--------|--------------------|-----|
| `main` | **No direct pushes.** Only merges via PR. Requires pull request review before merging. Requires status checks to pass before merging. Requires branches to be up to date before merging. | `main` is the only deployable branch. Every audit finding in `AUDIT.md` finding 2 traces back to direct pushes being possible. Enforced protection is the mechanism that makes the "no direct pushes" rule real. |
| `release/*` | Requires pull request review. Requires status checks to pass. Only a release manager merges. | Release branches are frozen by definition; a stray commit changes what ships. Review keeps the freeze honest. |

Nothing else is protected. `feature/`, `bugfix/`, `hotfix/`, and `chore/` branches are short-lived work branches owned by the author; protecting them would only add friction.

## 3. Branch Lifecycle

Every branch follows the same pipeline:

1. **Create** from `main` (or from the latest release tag for a `hotfix/`). Sync first (section 4).
2. **Develop** with small, conventional commits (`feat:`, `fix:`, `chore:`, `docs:`). Push frequently so work is backed up and CI runs against it.
3. **Sync** with `main` whenever main has moved (section 4).
4. **Open a PR** using `.github/PULL_REQUEST_TEMPLATE.md`. The PR must pass every validation gate in `WORKFLOW-CHARTER.md` and receive approval from a listed owner in `.github/CODEOWNERS`.
5. **Merge** into `main`. Merge commits only — no squash, no rebase onto main, so each merge is a revertible unit.
6. **Delete** the branch immediately after merge. GitHub's "delete branch on merge" setting does this automatically; locally, `git branch -d <branch>`.

**Maximum branch age:** a feature, bugfix, or chore branch must be merged and deleted within **7 calendar days** of creation. Branches older than 7 days that are still open are flagged in the weekly standup and closed if no longer needed. The 7-day cap exists because the longer a branch lives, the more it diverges from `main`, the larger the merge conflicts get (see `AUDIT.md` finding 6), and the more likely it is to be abandoned — which is exactly how the old `wip-` branches ended up merged with conflicts.

## 4. Sync Policy

- **Frequency:** pull `main` into your working branch at least **daily**, and always immediately before opening a PR or resolving a conflict. On a fast-moving week, sync whenever you see main advance.
- **Command:**
  ```bash
  git fetch origin && git rebase origin/main
  ```
  Rebase is preferred over merge for syncing because it keeps the work branch linear, making the eventual merge clean and the history readable. If you have pushed the branch, force-push with `--force-with-lease`:
  ```bash
  git push --force-with-lease origin <branch>
  ```
- Do not resolve `main`-side conflicts inside a merge commit on the shared branch — that practice is called out in `AUDIT.md` finding 6. Resolve conflicts in your work branch, where the resolution is visible in your PR diff and gets reviewed.
