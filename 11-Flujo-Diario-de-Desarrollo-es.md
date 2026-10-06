# Flujo diario de desarrollo

[English version](11-Daily-Development-Workflow)

```sh
cd idempiere-dev-environments/iDempiere14
direnv allow
idempiere-doctor
idempiere-remotes
```

`direnv allow` sólo hace falta la primera vez o tras cambiar `.envrc`. Para abrir una shell en las fuentes use `idempiere-root`.

Con `master` limpio, actualice con `idempiere-sync-upstream`; actualiza sólo la base local. Para publicarla use explícitamente `git -C sources/idempiere push origin master`. Cree trabajo aislado con:

```sh
idempiere-new-feature mi-rama
mvn14 verify
eclipse-start
```

Al salir del directorio, `direnv` retira variables y PATH. Para cambiar de release entre en el otro entorno.

Después de modificar `.envrc`, ejecute `direnv allow`, `direnv reload` e `idempiere-doctor`. No edite `.local-bin`; sus archivos se regeneran.
