# Create and Activate the Environment

> **Template availability (2026-10-06)**
> This guide describes the new locally prepared `iDempiere14` environment. Its directory is not yet published in the main repository; links to that directory become available after publication. These steps require a copy of the updated `.envrc`. Do not substitute another version's file without adapting its requirements.

[Versión en español](05-Crear-y-Activar-el-Entorno-es)

## 1. Clone this repository

```sh
git clone git@github.com:Carl0gonzalez/idempiere-dev-environments.git
cd idempiere-dev-environments/iDempiere14
```

Use the HTTPS repository URL instead if SSH access is not configured.

## 2. Review `.envrc`

`direnv allow` executes the file in your shell. Inspect it before authorizing:

```sh
less .envrc
```

Verify especially:

- Java candidate paths;
- environment directories;
- official repository and branch;
- generated wrapper bodies;
- commands that can fetch or push Git data.

## 3. Authorize the file

```sh
direnv allow
```

The load stops if Java 17 cannot be found. Missing Eclipse or sources produce warnings rather than blocking the initial load.

## 4. Read the status panel

The panel reports Java, Maven Wrapper state, Maven directories, Eclipse, workspace, sources, repository state, Git mode, remotes, and P2. Before cloning, these values are expected:

```text
Maven:          mvnw pending
Eclipse status: missing, unless already installed
Repository:     pending clone
Git mode:       unconfigured
```

## 5. Run the doctor

```sh
idempiere-doctor
```

At this point, warnings for the absent clone and Eclipse are expected. Java, Git, local settings, Maven repository, workspace, P2, and wrappers should already be valid.

## 6. Verify isolation

```sh
printf '%s\n' "$JAVA_HOME"
printf '%s\n' "$MAVEN_USER_HOME"
printf '%s\n' "$MVN_LOCAL_REPO"
printf '%s\n' "$ECLIPSE_WORKSPACE"
command -v mvn14
```

All paths should resolve under the current `iDempiere14/` directory except the selected system JDK.

Continue with [Clone the iDempiere Sources](06-Clone-the-iDempiere-Sources).
