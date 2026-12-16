---
name: git-worker
description: Branch naming, commit message, pull request and hotfix rules for Mintra repos (OCS/IGP Jira tickets). Use before creating a branch, making a commit, pushing, or opening a pull/merge request, and when deciding the base or target branch for a bug fix or hotfix.
---

# Git Workflow

Rules for branches, commits and pull requests in Mintra repositories. If a repository's own `CLAUDE.md` gives different instructions for that repository, follow those.

## Branching, commits and pull requests

All work is tied to a Jira ticket from the **OCS** or **IGP** project. The ticket key (e.g. `OCS-123` or `IGP-123`) must appear in the branch name, every commit message and the PR title.

### Ticket key

- The key must belong to the **OCS** or **IGP** project. If you are given a key from any other project, ask for an OCS or IGP ticket instead.
- In **commit messages and PR titles**, use the key exactly as Jira shows it: uppercase project prefix, hyphen, number — `OCS-123` or `IGP-123`. Never `ocs-123`, `Ocs-123`, `OCS123` or `OCS_123`.
- In **branch names**, the key is lowercase — `ocs-123` or `igp-123` (see below).
- If you have not been given a ticket key, **ask for one** before creating a branch, commit or PR. Do not invent one or proceed without it.

### Branch type

Look up the ticket's issue type in Jira (via the Atlassian tools) before creating the branch:

| Work                                                        | Branch prefix |
| ----------------------------------------------------------- | ------------- |
| A hotfix the user has confirmed (see [Hotfixes](#hotfixes-and-version-branches)) | `hotfix/`     |
| Jira issue type Bug                                         | `bug/`        |
| Anything else                                               | `feature/`    |

If you cannot read the ticket, ask whether it is a bug rather than guessing.

### Branch name

```
<type>/<ticket-key>-<short-kebab-description>
```

- The **entire branch name is lowercase**, including the ticket key.
- `<type>` is `hotfix`, `bug` or `feature`.
- `<ticket-key>` is the Jira key in lowercase, e.g. `ocs-123` or `igp-123`.
- The description is short and hyphen-separated.

Examples:

- `bug/ocs-123-fix-logout-redirect`
- `feature/ocs-456-inactivity-timeout-warning`
- `hotfix/igp-789-fix-payslip-totals`

### Commit messages

```
<TICKET-KEY>: <Summary in imperative mood>
```

- Every commit starts with the ticket key in its exact Jira casing, followed by a colon and a space.
- Examples:
  - `OCS-123: Fix redirect after logout`
  - `OCS-456: Add inactivity timeout warning`

### Pull request titles

```
<TICKET-KEY>: <Summary>
```

- Same format and casing as commits.
- Example: `OCS-456: Add inactivity timeout warning`

### Base branch

`hotfix/`, `bug/` and `feature/` branches named with a ticket key are working branches. `bug/` and `feature/` branches by default:

- Create them from `develop`.
- Open their pull requests against `develop`.

#### Hotfixes and version branches

A fix for code that is already released may need to go somewhere other than `develop`: into `main`, into one or more version branches (for example `hotfix/SS2.26.8` or `release/v30.02.2.x`), or into several of these. Jira does not reliably record this, so do not guess.

Before creating the branch, check for signs that the work is a hotfix:

- The ticket, its summary or description, or the user calls it a hotfix or a patch.
- The ticket is a Bug (not a Development bug) reported from production, for example with an `SD-` support reference.
- The ticket's Fix Version is a release that is already out, or a patch release, rather than the next planned release.
- The repository has `hotfix/` or `release/` branches that match the ticket's version.

If any of these apply, or you are unsure in any way, **stop and ask** which branch to create from and which branches the fix must reach. List the repository's candidate branches (`git branch -r`), the ticket's Fix Version, and these common options:

1. **Normal:** from `develop`, into `develop`.
2. **Hotfix to production:** from `main`, into `main`, and also into `develop` so the fix is not lost at the next release.
3. **Version branch only:** from a version branch, into that branch only, when the fix must not reach `main` or `develop`.
4. **Version branch and onward:** from a version branch, into that branch, and also into `main` and/or `develop`.

Once the user confirms options 2, 3 or 4, the working branch uses the `hotfix/` prefix whatever the issue type, for example `hotfix/ocs-123-fix-logout-redirect`. Option 1 is not a hotfix and keeps `bug/` or `feature/`.

Some repositories also have version branches that start with `hotfix/`, such as `hotfix/SS2.26.8`. Those are target branches, not working branches. A working branch always contains the lowercase ticket key, so you can tell them apart. Never create a version branch yourself.

When a fix must reach more than one branch, open one pull request per target. Create the first branch from the oldest target. For each further target, create a new branch from that target, cherry-pick the fix onto it, and name it after the first branch with the target added, for example `hotfix/ocs-123-fix-logout-redirect-develop`. Every pull request title still starts with the ticket key.

#### Pull requests into `main`

Only open a pull request into `main` for a release from `develop`, or for a hotfix the user has confirmed should go to `main`. Never open one on your own judgment.

### Checklist before pushing

- [ ] README checked and updated if the change affects anything it describes
- [ ] Branch is `hotfix/` for a confirmed hotfix, otherwise `bug/` for Jira Bugs and `feature/` for everything else
- [ ] Branch was created from `develop` and the PR targets `develop`, or the user confirmed a different base and targets for a hotfix
- [ ] For a fix that must reach several branches, there is one PR per target branch
- [ ] Branch name is all lowercase and contains an OCS or IGP ticket key (`ocs-123`, `igp-123`)
- [ ] Every commit message starts with `<TICKET-KEY>: `
- [ ] PR title starts with `<TICKET-KEY>: `

## Keeping the README accurate

The README at the root of the repository describes what the repository contains and how to work with it. Whenever a change affects anything the README describes, check the README against the change and update it in the same PR.

Changes that need a README check include:

- Adding, removing or renaming a project, library, app or top-level folder
- Changing framework, language or toolchain versions
- Changing setup, build, run or test commands
- Adding, removing or changing a CI/CD workflow
- Changing contribution rules the README describes

Verify claims against the source (project files, package manifests, workflow definitions), not memory. If nothing in the README is affected, say so in the PR description. If the repository has no README, skip this section.
