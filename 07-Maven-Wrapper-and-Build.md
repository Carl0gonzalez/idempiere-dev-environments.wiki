# Maven Wrapper and Build

[Versión en español](07-Maven-Wrapper-y-Compilacion-es)

## Maven strategy

iDempiere 13 uses `sources/idempiere/mvnw`. `mvn13` never delegates to a global Maven installation.

The environment sets:

```text
MAVEN_USER_HOME=.m2
MVN_LOCAL_REPO=.m2/repository
MAVEN_USER_SETTINGS=.m2/settings.xml
```

`MAVEN_HOME` and `M2_HOME` are intentionally unset.

## First validation

```sh
mvn13 validate
```

This is a useful early check before IDE import. The exact artifacts produced by `validate` depend on the cloned POM and are not guaranteed by `.envrc`.

## Full verification build

```sh
mvn13 verify
```

For a clean build:

```sh
mvn13 clean verify
```

The first execution may download the Maven distribution selected by `maven-wrapper.properties` and project dependencies. The doctor expects Maven 3.9.10 for the reviewed `release-13`, but reports a warning rather than silently assuming the version if the upstream file changes.

## Isolation details

`mvn13` passes Java, Maven user home, settings, and repository paths explicitly. It enables Java headless mode for the Maven process.

`.envrc` normalizes `MAVEN_OPTS` on every load: it removes all existing copies of its managed `-Dmaven.repo.local=...` value, preserves unrelated options, and adds one managed copy.

Verify after two reloads:

```sh
direnv reload
direnv reload
printf '%s\n' "$MAVEN_OPTS"
```

## Common failures

- **`mvnw` missing:** run `idempiere-clone`.
- **`mvnw` not executable:** inspect the clone and permissions.
- **Dependency download failure:** verify network, proxy, and repository access.
- **Unexpected Maven version:** inspect `.mvn/wrapper/maven-wrapper.properties` in the clone.
- **Global settings leaking:** use `mvn13`, not `mvn`.

Continue with [Eclipse Setup](08-Eclipse-Setup).
