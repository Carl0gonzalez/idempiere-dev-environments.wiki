# Flujo de contribución con fork

[English version](10-Fork-Contribution-Workflow)

```text
origin   -> fork personal
upstream -> https://github.com/idempiere/idempiere.git
```

```sh
idempiere-clone
# seleccione 2 e indique la URL del fork
direnv reload
idempiere-remotes
```

Para sincronizar la base:

```sh
idempiere-sync-upstream
```

Exige `release-13`, árbol limpio y remotos coincidentes. Hace fetch, `merge --ff-only` desde `upstream/release-13` y push de la base a `origin`.

> **Advertencia**
> Esta sincronización realiza un push real al fork; requiere red y credenciales.

Para una rama nueva:

```sh
idempiere-new-feature fix-payment-validation
```

Valida el nombre, actualiza la base y crea la rama, pero no la publica ni abre el Pull Request. Confirme y publique manualmente:

```sh
git -C sources/idempiere add <archivos>
git -C sources/idempiere commit -m "Describa el cambio"
git -C sources/idempiere push -u origin fix-payment-validation
```

Si no es posible fast-forward, resuelva la divergencia de forma deliberada. Los helpers no eligen rebase, merge, reset ni force push.
