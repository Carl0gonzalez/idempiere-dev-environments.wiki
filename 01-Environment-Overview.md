# Environment Overview

[Versión en español](01-Descripcion-General-del-Entorno-es)

## Purpose

The iDempiere 14 environment makes the development toolchain local to one directory. Entering that directory activates version-specific variables and commands; leaving it removes them through `direnv`.

It is designed to prevent common cross-version problems:

- launching a release with the wrong JDK;
- resolving dependencies into a shared global Maven repository;
- sharing Eclipse P2 state between incompatible installations;
- importing multiple releases into one workspace;
- confusing an official clone with a personal contribution fork;
- accumulating duplicate managed values in `PATH` or `MAVEN_OPTS`.

## Source of truth

Operational behavior is defined by:

1. `iDempiere14/.envrc` and the wrappers it generates;
2. `iDempiere14/.gitignore`;
3. metadata in the cloned `master` source tree;
4. official iDempiere documentation for tasks outside this repository.

When this Wiki and `.envrc` disagree, `.envrc` takes precedence.

## Lifecycle

```mermaid
flowchart LR
    A[Clone this repository] --> B[Enter iDempiere14]
    B --> C[Review and allow .envrc]
    C --> D[Run environment doctor]
    D --> E[Clone official source or fork]
    E --> F[Reload direnv]
    F --> G[Build with mvn14]
    G --> H[Open isolated Eclipse]
    H --> I[Daily work and contribution]
```

## What activation does

`direnv allow` evaluates `.envrc`. A successful load:

- locates Java 17;
- exports environment paths;
- creates the minimum local directory structure;
- creates `.m2/settings.xml` if missing;
- preserves inherited `MAVEN_OPTS` and passes Maven paths as quoted arguments;
- generates ES/EN manual pages in `.local-share/man`;
- regenerates eleven executable helper commands and a shared helper library;
- adds Java, Eclipse, and helper directories to `PATH`;
- prints an environment status panel and non-blocking warnings.

## What activation does not do

Activation does not:

- install Java, Git, `direnv`, SSH, or Eclipse;
- clone iDempiere sources;
- run Maven;
- install or configure PostgreSQL or Oracle;
- import projects into Eclipse;
- create a feature branch or Pull Request.

Continue with [System Requirements](02-System-Requirements).
