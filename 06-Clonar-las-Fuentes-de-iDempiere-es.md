# Clonar las fuentes de iDempiere

[English version](06-Clone-the-iDempiere-Sources)

Ejecute `idempiere-clone` y elija:

1. **Oficial:** `origin` es `https://github.com/idempiere/idempiere.git` y no existe `upstream`.
2. **Fork:** `origin` es su fork y `upstream` es el repositorio oficial.

El modo oficial sirve para estudio y builds locales; el fork es el flujo de contribución.

El fork acepta URLs HTTP(S), `ssh://` o `git@host:ruta`, sin espacios ni controles. Las fuentes quedan en `sources/idempiere`, rama `release-13`.

La selección se guarda en `.idempiere-git.env` con permisos `600`, escritura atómica y formato declarativo que no se evalúa como shell.

```sh
direnv reload
idempiere-remotes
git -C sources/idempiere branch --show-current
```

Un clon existente se valida; un destino no vacío que no sea el clon esperado produce error. El asistente no elimina archivos.
