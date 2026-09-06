# Flujo del repositorio oficial

[English version](09-Official-Repository-Workflow)

El modo oficial sirve para estudiar y compilar `release-13` directamente desde upstream:

```text
origin   -> https://github.com/idempiere/idempiere.git
upstream -> n/a
```

Seleccione la opción `1` en `idempiere-clone`, ejecute `direnv reload` y confirme con `idempiere-remotes`.

`idempiere-sync-upstream` exige clon, rama `release-13`, árbol limpio, origin oficial y ausencia de upstream. Ejecuta un pull sólo fast-forward; no usa reset ni force push.

```sh
idempiere-new-feature experiment-local-change
```

Este comando actualiza la base oficial mediante fast-forward y crea una rama local; no la publica. Para contribuir prefiera el [flujo con fork](10-Flujo-de-Contribucion-con-Fork-es).
