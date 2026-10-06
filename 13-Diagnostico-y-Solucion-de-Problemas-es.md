# Diagnóstico y solución de problemas

[English version](13-Diagnostics-and-Troubleshooting)

Empiece con `idempiere-doctor`. Revisa directorios, Java 17, Git, configuración declarativa, clon, rama, remotos, Maven Wrapper, POM, Eclipse, P2, workspace y SSH sólo con `--network`.

## El entorno no activa

```sh
direnv status
direnv allow
```

Confirme el hook. Sin Java 17 en una ruta reconocida, la carga falla.

## El clon falta o está bloqueado

Ejecute `idempiere-clone`. Si `sources/idempiere` está ocupado por otro contenido, revíselo manualmente: el helper no sobrescribe ni elimina.

## Configuración Git inválida

```sh
sed -n '1,80p' .idempiere-git.env
direnv reload
idempiere-remotes
```

Sólo se aceptan `IDEMPIERE_GIT_MODE`, `IDEMPIERE_ORIGIN_URL` e `IDEMPIERE_UPSTREAM_URL`. Claves, URLs o roles incorrectos dejan el modo sin configurar.

## La sincronización se niega

```sh
git -C sources/idempiere branch --show-current
git -C sources/idempiere status --short
idempiere-remotes
```

Use `master`, guarde o descarte deliberadamente cambios y corrija remotos. Una divergencia requiere resolución manual.

## Maven o Eclipse

Compruebe `test -x sources/idempiere/mvnw` y el ejecutable de Eclipse: `eclipse/eclipse` en Linux o `eclipse/Eclipse.app/Contents/MacOS/eclipse` en macOS. No sustituya `mvn14` por Maven global. Para descargas revise red, proxy y certificados. Eclipse define `GDK_BACKEND=x11` sólo en Linux.

Tras dos `direnv reload`, `PATH` y `MAVEN_OPTS` no deben acumular valores administrados.
