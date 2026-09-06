# Descripción general del entorno

[English version](01-Environment-Overview)

## Propósito

El entorno hace que la cadena de desarrollo de iDempiere 13 sea local a un directorio. Al entrar, `direnv` activa variables y comandos; al salir, los retira.

Evita usar el JDK equivocado, compartir dependencias Maven o P2, mezclar releases en un workspace, confundir un clon oficial con un fork y acumular valores administrados en `PATH` o `MAVEN_OPTS`.

## Fuente de verdad

El orden de evidencia es `.envrc` y sus wrappers, `.gitignore`, metadatos del clon y documentación oficial para tareas externas. Si existe una discrepancia, prevalece `.envrc`.

## Ciclo

```mermaid
flowchart LR
    A[Clonar este repositorio] --> B[Entrar en iDempiere13]
    B --> C[Revisar y autorizar .envrc]
    C --> D[Ejecutar el doctor]
    D --> E[Clonar oficial o fork]
    E --> F[Recargar direnv]
    F --> G[Compilar con mvn13]
    G --> H[Abrir Eclipse aislado]
```

La activación localiza Java 17, exporta rutas, crea la estructura mínima, genera `settings.xml` si falta, normaliza Maven, regenera nueve comandos, ajusta `PATH` y presenta el estado.

No instala herramientas, no clona las fuentes, no ejecuta Maven, no configura una base de datos, no importa proyectos y no crea Pull Requests.
