# Requisitos del sistema

[English version](02-System-Requirements)

## Requisitos obligatorios

| Requisito | Uso |
|---|---|
| Linux y shell compatible con Bash | Ejecutar `.envrc` y wrappers |
| `direnv` | Activar y descargar el entorno al entrar/salir |
| Git | Clonar y administrar las fuentes |
| JDK 17 | Compilar y ejecutar herramientas de release 13 |
| Red | Clon, fetch, push, Maven Wrapper y dependencias |

Java se busca, en orden, en:

```text
/usr/lib/jvm/java-17-openjdk-amd64
/usr/lib/jvm/java-1.17.0-openjdk-amd64
/usr/lib/jvm/openjdk-17
```

La activación falla si ninguna contiene `bin/java` ejecutable.

SSH y credenciales Git son necesarios según la URL y las operaciones de publicación. Eclipse es necesario para trabajo con IDE. El espacio requerido depende de fuentes, dependencias, P2 y workspace; no se fija una cifra.

Una base de datos y la configuración de ejecución son requisitos posteriores, pero no forman parte de `.envrc`. Consulte [Siguientes pasos](16-Siguientes-Pasos-Ejecutar-iDempiere-es).

No se requiere Maven global. El entorno no fija ni descarga una versión de Eclipse y admite rutas con espacios.
