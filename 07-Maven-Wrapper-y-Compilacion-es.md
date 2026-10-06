# Maven Wrapper y compilación

[English version](07-Maven-Wrapper-and-Build)

iDempiere 14 usa `sources/idempiere/mvnw`. `mvn14` nunca utiliza un Maven global. El entorno fija `.m2` como `MAVEN_USER_HOME`, `.m2/repository` como repositorio y `.m2/settings.xml` como configuración; `MAVEN_HOME` y `M2_HOME` quedan sin definir.

```sh
mvn14 validate
mvn14 verify
mvn14 clean verify
```

La primera ejecución puede descargar Maven y dependencias. El doctor espera Maven 3.9.10 en el wrapper revisado, pero avisa si upstream cambia la versión.

`mvn14` pasa Java, user home, settings y repositorio explícitamente y activa headless para Maven. `.envrc` conserva `MAVEN_OPTS` sin añadir opciones; `mvn14` pasa settings y repositorio como argumentos citados, incluso en rutas con espacios.

```sh
direnv reload
direnv reload
printf '%s\n' "$MAVEN_OPTS"
```

Si falta `mvnw`, clone primero. Si fallan descargas, revise red, proxy y certificados. Use `mvn14`, no `mvn`, para conservar el aislamiento.
