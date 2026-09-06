# Configuración de Eclipse

[English version](08-Eclipse-Setup)

Instale Eclipse como `iDempiere13/eclipse/eclipse` en Linux o `iDempiere13/eclipse/Eclipse.app/Contents/MacOS/eclipse` en macOS. `.envrc` no descarga ni fija una release de Eclipse; compruebe compatibilidad con las fuentes y documentación vigentes.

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

Ambos usan Java 17, `.p2/configuration` y log de consola. En Linux definen `GDK_BACKEND=x11`; en macOS inician el ejecutable nativo de `Eclipse.app` sin esa variable. El primero fija `workspace-13`; el segundo lo propone con `@noDefault`.

Importe los proyectos desde `sources/idempiere`, pero mantenga el workspace separado de las fuentes. Compruebe que Java, workspace y P2 no pertenezcan a otra versión.

Después, indique a m2e el archivo aislado siguiendo [Configurar Maven `settings.xml` en Eclipse](08A-Configurar-Maven-Settings-en-Eclipse-es).
