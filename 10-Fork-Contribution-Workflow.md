# Fork Contribution Workflow

[Versión en español](10-Flujo-de-Contribucion-con-Fork-es)

Fork mode separates your writable repository from the official iDempiere source.

## Remote model

```mermaid
flowchart LR
    U[Upstream official repository] -->|fetch and fast-forward| L[Local master]
    L -->|manual push of base branch| O[Origin personal fork]
    L --> F[Local feature branch]
    F -->|manual push and Pull Request| O
```

```text
origin   -> your personal fork
upstream -> https://github.com/idempiere/idempiere.git
```

## Initial setup

```sh
idempiere-clone
# select 2 and provide the fork URL
direnv reload
idempiere-remotes
```

## Synchronize the fork base

```sh
idempiere-sync-upstream
```

This command requires `master`, a clean tree, and matching remotes. It fetches upstream, applies `merge --ff-only` from `upstream/master`, and leaves the updated `master` local. Publish separately with `git -C sources/idempiere push origin master` when needed.

> Synchronization uses network access but does not publish to the fork. A push is an explicit separate operation.

## Create a feature branch

```sh
idempiere-new-feature fix-payment-validation
```

The command validates the branch name, updates the base from upstream using fast-forward only, and creates the branch. It does not publish it.

## Work and publish

```sh
git -C sources/idempiere status
git -C sources/idempiere add <files>
git -C sources/idempiere commit -m "Describe the change"
git -C sources/idempiere push -u origin fix-payment-validation
```

Open the Pull Request manually on GitHub and follow the upstream contribution rules. The environment does not create or merge Pull Requests.

## Recovery boundaries

If the base cannot fast-forward, stop and resolve the divergence manually. The helpers intentionally do not choose a rebase, merge commit, reset, or force-push strategy.
