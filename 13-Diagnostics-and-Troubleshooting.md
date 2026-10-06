# Diagnostics and Troubleshooting

[Versión en español](13-Diagnostico-y-Solucion-de-Problemas-es)

## Primary diagnostic

```sh
idempiere-doctor
```

The doctor checks local directories, Java 17, Git, declarative Git configuration, source clone, branch, remotes, Maven Wrapper, wrapper version, available POM metadata, Eclipse, P2, workspace, and optional SSH connectivity with `--network`.

## Environment does not activate

```sh
direnv status
direnv allow
```

Confirm that the shell hook is loaded. If Java 17 is absent from every recognized path, activation stops.

## Clone is missing or blocked

```sh
idempiere-clone
```

If `sources/idempiere` is non-empty but is not the expected clone, inspect it manually. The helper will not overwrite or delete it.

## Git configuration is invalid

```sh
sed -n '1,80p' .idempiere-git.env
direnv reload
idempiere-remotes
```

Only these keys are accepted: `IDEMPIERE_GIT_MODE`, `IDEMPIERE_ORIGIN_URL`, and `IDEMPIERE_UPSTREAM_URL`. Unknown keys, invalid URLs, or inconsistent remote roles make the mode unconfigured.

## Synchronization refuses to run

```sh
git -C sources/idempiere branch --show-current
git -C sources/idempiere status --short
idempiere-remotes
```

Use `master`, clean or stash local changes, and correct remotes before retrying. A fast-forward failure requires a deliberate manual resolution.

## Maven Wrapper is missing

```sh
test -x sources/idempiere/mvnw
```

Clone first. If the file exists but is not executable, inspect repository state and permissions. Do not substitute a global Maven command as an isolation workaround.

## Dependency or wrapper downloads fail

Verify connectivity, proxy configuration, DNS, certificates, and repository availability. The local `settings.xml` initially contains only the isolated repository path; custom mirrors or proxies must be configured deliberately.

## Eclipse does not start

```sh
test -x eclipse/eclipse # Linux
test -x eclipse/Eclipse.app/Contents/MacOS/eclipse # macOS
idempiere-doctor
```

Confirm the executable, Java 17, display session, and platform compatibility. The wrappers set `GDK_BACKEND=x11` only on Linux and use the native application executable on macOS.

## Values accumulate after reload

```sh
direnv reload
direnv reload
printf '%s\n' "$PATH"
printf '%s\n' "$MAVEN_OPTS"
```

`MAVEN_OPTS` should remain unchanged, and environment paths should not multiply. If they do, inspect local modifications to `.envrc`.
