# Crear y activar el entorno

[English version](05-Create-and-Activate-the-Environment)

```sh
git clone git@github.com:Carl0gonzalez/idempiere-dev-environments.git
cd idempiere-dev-environments/iDempiere13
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
command -v mvn13
```

Salvo el JDK del sistema, las rutas deben estar dentro de `iDempiere13/`.
