# Requisitos del sistema

[English version](02-System-Requirements)

## Requisitos obligatorios

| Requisito | Uso |
|---|---|
| Linux o macOS y shell compatible con Bash | Ejecutar `.envrc` y wrappers |
| `direnv` | Activar y descargar el entorno al entrar/salir |
| Git | Clonar y administrar las fuentes |
| JDK 17 | Compilar y ejecutar herramientas de master |
| Red | Clon, fetch, push, Maven Wrapper y dependencias |

En Linux, Java se busca, en orden, en:

```text
/usr/lib/jvm/java-17-openjdk-amd64
/usr/lib/jvm/java-1.17.0-openjdk-amd64
/usr/lib/jvm/openjdk-17
```

La activación exige `bin/java` y `bin/javac` ejecutables y versión mayor 17 de `javac`. Puede configurar `IDEMPIERE_JAVA_HOME_OVERRIDE` (o `IDEMPIERE_JAVA_HOME`) antes de cargar el entorno.

En macOS, el entorno resuelve JDK 17 mediante `/usr/libexec/java_home -v 17`. Use `/usr/libexec/java_home -V` para inspeccionar los JDK registrados.

SSH y credenciales Git son necesarios según la URL y las operaciones de publicación. Eclipse es necesario para trabajo con IDE. El espacio requerido depende de fuentes, dependencias, P2 y workspace; no se fija una cifra.

Una base de datos y la configuración de ejecución son requisitos posteriores, pero no forman parte de `.envrc`. Consulte [Siguientes pasos](16-Siguientes-Pasos-Ejecutar-iDempiere-es).

No se requiere Maven global. Eclipse se espera en `eclipse/eclipse` en Linux o `eclipse/Eclipse.app/Contents/MacOS/eclipse` en macOS. El entorno no fija ni descarga una versión de Eclipse y admite rutas con espacios.
