# Official Repository Workflow

[Versión en español](09-Flujo-del-Repositorio-Oficial-es)

Official mode is intended for studying and building `release-13` directly from the upstream project.

## Remote model

```text
origin   -> https://github.com/idempiere/idempiere.git
upstream -> n/a
```

Configure it by selecting option `1` in:

```sh
idempiere-clone
direnv reload
idempiere-remotes
```

## Update the base branch

```sh
idempiere-sync-upstream
```

In official mode, this command requires:

- an existing Git clone;
- current branch `release-13`;
- a clean working tree;
- `origin` equal to the official URL;
- no `upstream` remote.

It runs a fast-forward-only pull from `origin/release-13`. It never resets or force-pushes.

## Create a local feature branch

```sh
idempiere-new-feature experiment-local-change
```

The helper fetches the official base, fast-forwards it, and creates the new branch. It does not publish the branch.

For contribution work, prefer [Fork Contribution Workflow](10-Fork-Contribution-Workflow).
