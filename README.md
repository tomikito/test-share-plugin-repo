# Mintra Claude Code plugins

Internal Claude Code plugins for Mintra OCSA. This repository is a plugin marketplace named `mintra-ocsa`.

## Plugins

| Plugin | What it does |
| --- | --- |
| [`git-plugin`](plugins/git-plugin) | Git workflow rules: OCS/IGP Jira keys in branch names, commit messages and pull request titles, base-branch and hotfix handling, README upkeep. |

## Install

In Claude Code 2.1.275 or later, install in one step:

```
/plugin install git-plugin --marketplace tomikito/test-claude-plugin
```

In older versions, add the marketplace first, then install the plugin:

```
/plugin marketplace add tomikito/test-claude-plugin
/plugin install git-plugin@mintra-ocsa
```

## Update

Claude Code keeps a copy of each installed plugin. A new version reaches you only when you update, and takes effect after you restart Claude Code.

To see which version you have, run `claude plugin list`.

### Automatically

Turn on auto-update once: run `/plugin`, open **Marketplaces**, select `mintra-ocsa` and enable auto-update. Claude Code then checks for new versions when it starts.

### Manually

From a terminal:

```
claude plugin marketplace update mintra-ocsa
claude plugin update git-plugin@mintra-ocsa
```

The first command fetches the latest marketplace from GitHub. The second installs the newer plugin version. Restart Claude Code to load it.

You can also do this inside Claude Code: run `/plugin marketplace update mintra-ocsa`, then open `/plugin` and update `git-plugin` from the installed plugins list.

If the plugin still shows the old version, uninstall and reinstall it:

```
claude plugin uninstall git-plugin@mintra-ocsa
claude plugin install git-plugin@mintra-ocsa
```

## git-plugin

Provides the `git-worker` skill. Claude loads it when it is about to create a branch, commit, push or open a pull request, and follows these rules:

- Every branch, commit and pull request is tied to an **OCS** or **IGP** Jira ticket. Claude asks for a ticket key if it has none.
- Branch names are lowercase: `feature/ocs-123-short-description`, `bug/ocs-123-...` or `hotfix/ocs-123-...`.
- Commit messages and pull request titles start with the key in Jira casing: `OCS-123: Fix redirect after logout`.
- `bug/` and `feature/` branches are created from `develop` and their pull requests target `develop`.
- For anything that may be a hotfix, Claude asks which branch to start from and which branches the fix must reach before it creates a branch.

The full rules are in [`SKILL.md`](plugins/git-plugin/skills/git-worker/SKILL.md).

### Requirements

- **Jira access (recommended):** an Atlassian connector in Claude, so Claude can read the ticket's issue type and Fix Version. Without it, Claude asks you whether the ticket is a bug.

## Repository layout

```
.claude-plugin/marketplace.json     marketplace manifest
plugins/
  git-plugin/
    .claude-plugin/plugin.json      plugin manifest
    skills/git-worker/SKILL.md      the git-worker skill
```

## Making changes

1. Edit the plugin under `plugins/<plugin>/`.
2. Test it locally (see below).
3. Bump `version` in that plugin's `.claude-plugin/plugin.json`, for example `0.1.0` → `0.2.0`. It is the only place the version is set. **Without a version bump, users who update may be told they already have the latest version and not get your change.**
4. Check the manifests: `claude plugin validate .`
5. Commit and push to `main`.
6. Optionally tag the release: `claude plugin tag plugins/<plugin>` creates a `<plugin>--v<version>` tag and checks that `plugin.json` and the marketplace entry agree. Push the tag with `git push --tags`.

Users then get the new version through auto-update or a manual update (see [Update](#update)).

### Testing locally

Add this repository as a marketplace from its folder, then install the plugin from it:

```
/plugin marketplace add <path-to-this-repo>
/plugin install git-plugin@mintra-ocsa
```

A plugin installed from a local folder is read straight from that folder, so your edits load at the next Claude Code session start. No update or version bump is needed while testing. A running session keeps what it loaded when it started.
