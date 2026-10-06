# Crear y activar el entorno

> **Disponibilidad de la plantilla (2026-10-06)**
> Esta guía corresponde al nuevo entorno `iDempiere14` preparado localmente. La carpeta todavía no está publicada en el repositorio principal; los enlaces a esa carpeta estarán disponibles cuando se publique. Para seguir los pasos necesita una copia del `.envrc` actualizado. No copie el archivo de otra versión sin adaptar sus requisitos.

[English version](05-Create-and-Activate-the-Environment)

```sh
git clone git@github.com:Carl0gonzalez/idempiere-dev-environments.git
cd idempiere-dev-environments/iDempiere14
less .envrc
direnv allow
idempiere-doctor
```

Revise rutas de Java, directorios, rama, repositorio oficial, wrappers y comandos con efectos Git antes de autorizar.

La carga se detiene si Java 17 no existe. Eclipse y fuentes ausentes generan avisos. Antes del clon es normal ver Maven Wrapper pendiente, repositorio pendiente y modo Git `unconfigured`.

Verifique el aislamiento:

```sh
printf '%s\n' "$JAVA_HOME"
printf '%s\n' "$MAVEN_USER_HOME"
printf '%s\n' "$MVN_LOCAL_REPO"
printf '%s\n' "$ECLIPSE_WORKSPACE"
command -v mvn14
```

Salvo el JDK del sistema, las rutas deben estar dentro de `iDempiere14/`.
