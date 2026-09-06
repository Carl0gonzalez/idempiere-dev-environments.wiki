# Complete Setup Checklist

[Versión en español](15-Lista-Completa-de-Verificacion-es)

## Host

- [ ] Linux or macOS host with a Bash-compatible shell.
- [ ] `direnv` installed and shell hook active.
- [ ] Git installed.
- [ ] JDK 17 installed in a recognized path.
- [ ] SSH client and GitHub credentials available if using SSH or a fork.

## Repository and activation

- [ ] `idempiere-dev-environments` cloned.
- [ ] Working directory is `iDempiere13/`.
- [ ] `.envrc` reviewed.
- [ ] `direnv allow` succeeds.
- [ ] `idempiere-doctor` reports no blocking Java or base-environment failure.

## Sources and Git

- [ ] `idempiere-clone` completed.
- [ ] `direnv reload` completed.
- [ ] Current branch is `release-13`.
- [ ] Git mode is `official` or `fork` as intended.
- [ ] `idempiere-remotes` labels remote roles correctly.
- [ ] `.idempiere-git.env` is not tracked.

## Maven

- [ ] `sources/idempiere/mvnw` exists and is executable.
- [ ] Maven user home is under `iDempiere13/.m2`.
- [ ] Local repository is under `iDempiere13/.m2/repository`.
- [ ] `mvn13 validate` completes as expected for the current source tree.
- [ ] `mvn13 verify` completes, or build failures have been diagnosed separately.

## Eclipse

- [ ] Eclipse is installed at `iDempiere13/eclipse/eclipse` on Linux or `iDempiere13/eclipse/Eclipse.app` on macOS.
- [ ] `eclipse-start` opens `workspace-13` with Java 17.
- [ ] Eclipse **Maven > User Settings** points to `iDempiere13/.m2/settings.xml`.
- [ ] Eclipse reports `iDempiere13/.m2/repository` as the local repository.
- [ ] Imported projects come from `sources/idempiere`.
- [ ] Workspace and P2 paths are not shared with another release.

## Contribution readiness

- [ ] Fork mode uses personal fork as `origin`.
- [ ] Official repository is `upstream`.
- [ ] Base branch is clean before synchronization.
- [ ] Feature branch was created with `idempiere-new-feature <branch>`.
- [ ] Push and Pull Request steps are performed deliberately.

Run one final check:

```sh
idempiere-doctor
```
