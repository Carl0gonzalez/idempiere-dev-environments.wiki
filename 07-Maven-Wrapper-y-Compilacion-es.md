# Maven Wrapper y compilación

[English version](07-Maven-Wrapper-and-Build)

iDempiere 13 usa `sources/idempiere/mvnw`. `mvn13` nunca utiliza un Maven global. El entorno fija `.m2` como `MAVEN_USER_HOME`, `.m2/repository` como repositorio y `.m2/settings.xml` como configuración; `MAVEN_HOME` y `M2_HOME` quedan sin definir.

```sh
mvn13 validate
mvn13 verify
mvn13 clean verify
```

La primera ejecución puede descargar Maven y dependencias. El doctor espera Maven 3.9.10 en el wrapper revisado, pero avisa si upstream cambia la versión.

`mvn13` pasa Java, user home, settings y repositorio explícitamente y activa headless para Maven. `.envrc` elimina copias previas de `-Dmaven.repo.local=...`, conserva otras opciones y añade una sola copia administrada.

```sh
direnv reload
direnv reload
printf '%s\n' "$MAVEN_OPTS"
```

Si falta `mvnw`, clone primero. Si fallan descargas, revise red, proxy y certificados. Use `mvn13`, no `mvn`, para conservar el aislamiento.
