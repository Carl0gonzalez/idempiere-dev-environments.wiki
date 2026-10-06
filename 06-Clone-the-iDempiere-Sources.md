# Clone the iDempiere Sources

[Versión en español](06-Clonar-las-Fuentes-de-iDempiere-es)

## Choose the repository model

Run:

```sh
idempiere-clone
```

The interactive helper offers:

1. **Official repository** — `origin` is the official iDempiere repository and `upstream` is absent.
2. **Personal fork** — `origin` is your fork and `upstream` is the official repository.

Use official mode for read-only study and local builds. Use fork mode when preparing contributions.

## Official mode

Select `1`, `official`, or `oficial`. The helper runs the equivalent of a branch-specific clone from:

```text
https://github.com/idempiere/idempiere.git
```

## Fork mode

Select `2` or `fork`, then provide an SSH or HTTP(S) Git URL. Accepted forms include:

```text
git@github.com:user/idempiere.git
https://github.com/user/idempiere.git
ssh://git@github.com/user/idempiere.git
```

URLs containing spaces or control characters are rejected.

## Files and remotes created

Sources are cloned into:

```text
sources/idempiere/
```

The selected mode is written to `.idempiere-git.env` with `600` permissions and an atomic replacement. The file is declarative and is parsed without shell evaluation.

## Reload and verify

```sh
direnv reload
idempiere-remotes
git -C sources/idempiere branch --show-current
```

The branch must be `master`. In fork mode, verify `origin` points to your fork and `upstream` to the official repository. Run `idempiere-git-check` to validate them.

## Safety behavior

- An existing configured clone is validated instead of overwritten.
- A non-empty non-repository destination causes an error.
- Invalid or inconsistent persisted Git configuration causes an error.
- No existing directory is deleted automatically.

Continue with [Maven Wrapper and Build](07-Maven-Wrapper-and-Build).
