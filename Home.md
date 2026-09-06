# iDempiere 13 Isolated Development Environment

[Versión en español](Inicio-es)

This Wiki explains how to create, configure, validate, and use the isolated iDempiere 13 development environment provided by the [`iDempiere13/.envrc`](https://github.com/Carl0gonzalez/idempiere-dev-environments/blob/main/iDempiere13/.envrc) file.

The environment is intended for developers who need a repeatable Linux or macOS workspace for building iDempiere, inspecting the source code, or contributing through a personal fork without mixing Java, Maven, Eclipse, P2, workspaces, or Git configuration with other iDempiere releases.

> **Status**
> This documentation describes the behavior implemented by the current `.envrc`. The environment prepares local development tools and paths; it does not install Eclipse, clone sources automatically, provision a database, or guarantee that the upstream build succeeds.

## Start here

New users should follow these pages in order:

1. [Environment Overview](01-Environment-Overview)
2. [System Requirements](02-System-Requirements)
3. [Directory and Isolation Model](03-Directory-and-Isolation-Model)
4. [Install Prerequisites](04-Install-Prerequisites)
5. [Create and Activate the Environment](05-Create-and-Activate-the-Environment)
6. [Clone the iDempiere Sources](06-Clone-the-iDempiere-Sources)
7. [Maven Wrapper and Build](07-Maven-Wrapper-and-Build)
8. [Eclipse Setup](08-Eclipse-Setup)
9. [Configure Maven settings in Eclipse](08A-Configure-Maven-Settings-in-Eclipse)
10. Choose a Git workflow:
   - [Official Repository Workflow](09-Official-Repository-Workflow)
   - [Fork Contribution Workflow](10-Fork-Contribution-Workflow)
11. [Daily Development Workflow](11-Daily-Development-Workflow)
12. [Diagnostics and Troubleshooting](13-Diagnostics-and-Troubleshooting)
13. [Complete Setup Checklist](15-Complete-Setup-Checklist)

## Quick start

```sh
git clone git@github.com:Carl0gonzalez/idempiere-dev-environments.git
cd idempiere-dev-environments/iDempiere13
direnv allow
idempiere-doctor
idempiere-clone
direnv reload
mvn13 verify
```

Install Eclipse separately in `iDempiere13/eclipse/` before running:

```sh
eclipse-start
```

## Environment at a glance

| Item | Value |
|---|---|
| iDempiere branch | `release-13` |
| Required Java | JDK 17 |
| Maven | Maven Wrapper from the iDempiere clone |
| Expected wrapper version | Maven 3.9.10, verified after cloning |
| Sources | `sources/idempiere/` |
| Eclipse workspace | `workspace-13/` |
| Maven user home | `.m2/` |
| P2 state | `.p2/` |
| Git models | official repository or personal fork |

## Documentation map

- [Command Reference](12-Command-Reference) describes every generated wrapper.
- [Maven settings in Eclipse](08A-Configure-Maven-Settings-in-Eclipse) keeps m2e on the isolated settings and repository.
- [Security and Maintenance](14-Security-and-Maintenance) identifies local-only data and safe update practices.
- [Next Steps: Running iDempiere](16-Next-Steps-Running-iDempiere) separates environment setup from database and runtime setup.
- [References](References) records the project and official iDempiere documentation used as context.

The shorter [English README](https://github.com/Carl0gonzalez/idempiere-dev-environments/blob/main/iDempiere13/README.md) and [Spanish README](https://github.com/Carl0gonzalez/idempiere-dev-environments/blob/main/iDempiere13/README.es.md) remain available in the main repository.
