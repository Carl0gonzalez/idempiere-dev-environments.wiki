# Security and Maintenance

[Versión en español](14-Seguridad-y-Mantenimiento-es)

## Trust boundary

`.envrc` executes in the developer's shell. Review every change before running `direnv allow`.

## Local-only data

The environment `.gitignore` excludes:

```text
.direnv/
.idempiere-git.env
.local-bin/
.local-share/
.m2/
.p2/
eclipse/
workspace-14/
sources/
```

Do not commit credentials, private repository tokens, Maven secrets, SSH private keys, IDE caches, dependency caches, or generated wrappers.

## Git configuration safety

`.idempiere-git.env` is parsed as declarative data, not sourced as shell code. Its writer uses an atomic move and `600` permissions. Keep credentials out of repository URLs even though the file is ignored.

## Safe updates

When `.envrc` changes:

1. inspect the diff;
2. run `bash -n .envrc`;
3. authorize with `direnv allow`;
4. reload twice to test idempotence;
5. run `idempiere-doctor`;
6. verify wrapper names and behavior;
7. update this Wiki and the version README in the same change.

## Cache maintenance

`.m2/repository` and `.m2/wrapper/dists` can grow. Removing cached data is recoverable but forces downloads and should be done only after resolving the exact target. Eclipse P2 and workspace data may contain valuable local configuration; back them up before any cleanup.

## Contribution protections

The Git wrappers require clean state and use fast-forward-only operations. They do not automatically reset, force-push, resolve conflicts, or open Pull Requests.
