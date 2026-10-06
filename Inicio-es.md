# Entorno aislado de desarrollo para iDempiere 14

> **Disponibilidad de la plantilla (2026-10-06)**
> Esta guía corresponde al nuevo entorno `iDempiere14` preparado localmente. La carpeta todavía no está publicada en el repositorio principal; los enlaces a esa carpeta estarán disponibles cuando se publique. Para seguir los pasos necesita una copia del `.envrc` actualizado. No copie el archivo de otra versión sin adaptar sus requisitos.

[English version](Home)

Esta Wiki explica cómo crear, configurar, validar y usar el entorno aislado de iDempiere 14 definido por [`iDempiere14/.envrc`](https://github.com/Carl0gonzalez/idempiere-dev-environments/blob/main/iDempiere14/.envrc).

Está dirigida a desarrolladores que necesitan compilar, examinar o contribuir a iDempiere sin mezclar Java, Maven, Eclipse, P2, workspaces ni configuración Git con otras versiones.

> **Estado**
> La documentación describe el `.envrc` actual. El entorno prepara herramientas y rutas locales; no instala Eclipse, no clona automáticamente, no configura una base de datos y no garantiza el resultado del build upstream.

## Comience aquí

1. [Descripción general](01-Descripcion-General-del-Entorno-es)
2. [Requisitos del sistema](02-Requisitos-del-Sistema-es)
3. [Directorios y aislamiento](03-Directorios-y-Modelo-de-Aislamiento-es)
4. [Instalar requisitos previos](04-Instalar-Requisitos-Previos-es)
5. [Crear y activar el entorno](05-Crear-y-Activar-el-Entorno-es)
6. [Clonar las fuentes](06-Clonar-las-Fuentes-de-iDempiere-es)
7. [Maven Wrapper y compilación](07-Maven-Wrapper-y-Compilacion-es)
8. [Configuración de Eclipse](08-Configuracion-de-Eclipse-es)
9. [Configurar Maven settings en Eclipse](08A-Configurar-Maven-Settings-en-Eclipse-es)
10. Elija un flujo Git: [oficial](09-Flujo-del-Repositorio-Oficial-es) o [fork](10-Flujo-de-Contribucion-con-Fork-es)
11. [Flujo diario](11-Flujo-Diario-de-Desarrollo-es)
12. [Diagnóstico](13-Diagnostico-y-Solucion-de-Problemas-es)
13. [Lista completa de verificación](15-Lista-Completa-de-Verificacion-es)

## Inicio rápido

```sh
git clone git@github.com:Carl0gonzalez/idempiere-dev-environments.git
cd idempiere-dev-environments/iDempiere14
direnv allow
idempiere-doctor
idempiere-clone
direnv reload
mvn14 verify
```

Instale Eclipse por separado en `iDempiere14/eclipse/` antes de ejecutar `eclipse-start`.

## Resumen

| Elemento | Valor |
|---|---|
| Rama | `master` |
| Java | JDK 17 |
| Maven | Maven Wrapper del clon |
| Maven esperado | 3.9.10, verificable después del clon |
| Fuentes | `sources/idempiere/` |
| Workspace | `workspace-14/` |
| Maven user home | `.m2/` |
| P2 | `.p2/` |
| Git | repositorio oficial o fork personal |

Consulte también la [configuración Maven de Eclipse](08A-Configurar-Maven-Settings-en-Eclipse-es), [referencia de comandos](12-Referencia-de-Comandos-es), [seguridad y mantenimiento](14-Seguridad-y-Mantenimiento-es), [siguientes pasos](16-Siguientes-Pasos-Ejecutar-iDempiere-es) y [referencias](Referencias-es).

## Rama de desarrollo

El entorno sigue `master`, no `release-14`. Es una rama móvil: el POM consultado declara `14.0.0-SNAPSHOT`, JDK 17 y Tycho 4.0.8. Revise el POM y las propiedades del Wrapper cuando actualice el clon.
