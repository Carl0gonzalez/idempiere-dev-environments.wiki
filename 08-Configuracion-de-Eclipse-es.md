# Configuración de Eclipse

[English version](08-Eclipse-Setup)

Instale Eclipse de forma que exista `iDempiere13/eclipse/eclipse`. `.envrc` no descarga ni fija una release de Eclipse; compruebe compatibilidad con las fuentes y documentación vigentes.

Antes de importar:

```sh
mvn13 validate
```

Para el workspace fijo:

```sh
eclipse-start
```

Para mostrar el selector:

```sh
eclipse-choose
```

Ambos usan Java 17, `.p2/configuration`, `GDK_BACKEND=x11` y log de consola. El primero fija `workspace-13`; el segundo lo propone con `@noDefault`.

Importe los proyectos desde `sources/idempiere`, pero mantenga el workspace separado de las fuentes. Compruebe que Java, workspace y P2 no pertenezcan a otra versión.
