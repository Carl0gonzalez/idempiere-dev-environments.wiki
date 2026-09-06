# Daily Development Workflow

[Versión en español](11-Flujo-Diario-de-Desarrollo-es)

## Start a session

```sh
cd idempiere-dev-environments/iDempiere13
direnv allow
idempiere-doctor
idempiere-remotes
```

`direnv allow` is only required the first time or after `.envrc` changes. Normal directory entry loads an already authorized file automatically.

## Enter the sources

```sh
idempiere-root
```

This opens a new shell in `sources/idempiere`. Exit that shell normally when finished.

## Update before new work

On the base branch with a clean tree:

```sh
idempiere-sync-upstream
```

Remember that fork mode also pushes the updated base to `origin`.

## Create isolated work

```sh
idempiere-new-feature my-feature-name
```

Build from anywhere within the active environment:

```sh
mvn13 verify
```

Open the fixed IDE workspace:

```sh
eclipse-start
```

## End or switch sessions

Leaving `iDempiere13/` causes `direnv` to remove its exported values. Enter another version directory to activate that version's Java, Maven, P2, and workspace paths.

## After environment changes

```sh
direnv allow
direnv reload
idempiere-doctor
```

Never patch generated files in `.local-bin`; modify `.envrc`, review it, and authorize the new version.
