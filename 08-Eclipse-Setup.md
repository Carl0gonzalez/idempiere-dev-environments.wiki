# Eclipse Setup

[Versión en español](08-Configuracion-de-Eclipse-es)

## Install Eclipse locally

Extract the selected Eclipse distribution so this file is executable:

```text
iDempiere13/eclipse/eclipse
```

The environment does not download Eclipse and does not guarantee a particular release. Choose a release compatible with the current iDempiere development documentation and cloned source metadata.

## Prepare the source tree

Before importing projects, run an isolated Maven validation:

```sh
mvn13 validate
```

This confirms wrapper access and prepares whatever the current POM associates with that phase.

## Start with the fixed workspace

```sh
eclipse-start
```

The wrapper starts Eclipse with:

- Java from `JAVA_HOME/bin/java`;
- workspace `workspace-13`;
- P2 configuration `.p2/configuration`;
- `GDK_BACKEND=x11`;
- console logging enabled.

## Start with the workspace chooser

```sh
eclipse-choose
```

This uses `-data @noDefault` and proposes `workspace-13` as the default location.

## Import sources

Use Eclipse import facilities appropriate to the cloned iDempiere project and follow current upstream project instructions. Keep the workspace separate from `sources/idempiere`; do not select the source directory itself as the Eclipse workspace.

## Verify isolation

From Eclipse, verify that:

- the running JVM is Java 17;
- imported projects come from `sources/idempiere`;
- workspace metadata is under `workspace-13`;
- P2 state is under `.p2`;
- no workspace from another iDempiere release is open.

If startup fails, run `idempiere-doctor` and see [Diagnostics and Troubleshooting](13-Diagnostics-and-Troubleshooting).
