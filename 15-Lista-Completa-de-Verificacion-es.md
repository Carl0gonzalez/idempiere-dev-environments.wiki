# Lista completa de verificación

[English version](15-Complete-Setup-Checklist)

## Host

- [ ] Linux o macOS y shell compatible con Bash.
- [ ] `direnv` instalado con hook activo.
- [ ] Git y JDK 17 instalados.
- [ ] SSH y credenciales disponibles si corresponde.

## Entorno

- [ ] Repositorio de entornos clonado.
- [ ] `.envrc` revisado y autorizado.
- [ ] `idempiere-doctor` sin fallos base.
- [ ] `idempiere-clone` y `direnv reload` completados.
- [ ] Rama `release-13`, modo Git correcto y remotos verificados.
- [ ] `.idempiere-git.env` sin seguimiento Git.

## Maven y Eclipse

- [ ] `mvnw` existe y es ejecutable.
- [ ] Maven user home y repositorio están en `.m2`.
- [ ] `mvn13 validate` y `mvn13 verify` revisados.
- [ ] Eclipse existe en `eclipse/eclipse` en Linux o `eclipse/Eclipse.app` en macOS.
- [ ] Eclipse abre `workspace-13` con Java 17.
- [ ] **Maven > User Settings** apunta a `iDempiere13/.m2/settings.xml`.
- [ ] Eclipse muestra `iDempiere13/.m2/repository` como repositorio local.
- [ ] Proyectos importados desde `sources/idempiere`.

## Contribución

- [ ] En fork, origin es personal y upstream oficial.
- [ ] Árbol base limpio antes de sincronizar.
- [ ] Rama creada con `idempiere-new-feature <rama>`.
- [ ] Push y Pull Request ejecutados deliberadamente.

Finalice con `idempiere-doctor`.
