# Configurar Maven `settings.xml` en Eclipse

[English version](08A-Configure-Maven-Settings-in-Eclipse)

## Por qué se requiere esta configuración

El entorno aislado crea y conserva este archivo de configuración de usuario:

```text
iDempiere13/.m2/settings.xml
```

El comando `mvn13` ya pasa explícitamente ese archivo y `.m2/repository` al Maven Wrapper del proyecto. Eclipse m2e mantiene preferencias propias en el workspace, por lo que debe apuntar al mismo archivo. Así, la resolución de dependencias, mirrors, proxies, perfiles e identificadores de servidores coincide entre las construcciones en terminal y operaciones de Eclipse como la importación o **Maven > Update Project**.

Esta preferencia no hace que m2e ejecute `sources/idempiere/mvnw`. Use `mvn13` para las construcciones de referencia desde la terminal.

## 1. Confirmar las rutas aisladas

Entre al entorno y muestre las rutas absolutas resueltas:

```sh
cd idempiere-dev-environments/iDempiere13
direnv allow
printf 'User settings: %s\nRepositorio local: %s\n' \
  "$MAVEN_USER_SETTINGS" "$MVN_LOCAL_REPO"
```

Los sufijos esperados son:

```text
iDempiere13/.m2/settings.xml
iDempiere13/.m2/repository
```

Use en Eclipse el valor absoluto de `MAVEN_USER_SETTINGS`. No seleccione el `settings.xml` de otra versión de iDempiere ni el archivo global `~/.m2/settings.xml`.

## 2. Abrir las preferencias de Maven

Inicie Eclipse mediante el wrapper del entorno:

```sh
eclipse-start
```

Abra:

- Linux: **Window > Preferences**;
- macOS: **Eclipse > Settings** o **Eclipse > Preferences** en releases anteriores;
- en el diálogo de preferencias: **Maven > User Settings**.

Estas preferencias quedan dentro de `workspace-13`, de modo que el workspace de cada versión puede seleccionar su propio archivo.

## 3. Seleccionar el archivo de usuario

En **User Settings**:

1. Busque la ruta absoluta mostrada en el paso 1.
2. Deje **Global Settings** sin cambios, salvo que su organización proporcione uno explícitamente.
3. Pulse **Update Settings** cuando ese botón esté disponible.
4. Confirme que **Local Repository** resuelva a `iDempiere13/.m2/repository`.
5. Pulse **Apply and Close**.

El archivo inicial generado por `.envrc` contiene la ruta absoluta del repositorio aislado:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
  <localRepository>/ruta/absoluta/a/iDempiere13/.m2/repository</localRepository>
</settings>
```

No copie literalmente la ruta del ejemplo; utilice el archivo generado en la ubicación actual del clon.

## 4. Aplicar el cambio a proyectos importados

Para proyectos que ya estén importados:

1. Seleccione los proyectos afectados.
2. Abra **Maven > Update Project** desde el menú contextual.
3. Confirme los proyectos y complete la actualización.

Esto actualiza la configuración de m2e con el archivo seleccionado. La resolución de dependencias puede usar la red y llenar el repositorio aislado.

## Mirrors, proxies, perfiles y credenciales

Agregue la configuración Maven propia de su organización en `iDempiere13/.m2/settings.xml`, no en `.envrc`. El entorno conserva el archivo existente al recargar. Está excluido del repositorio principal y no debe confirmarse en Git.

Antes de editarlo, mantenga un respaldo privado. Si se elimina, la siguiente carga crea únicamente la configuración mínima; no recupera mirrors, proxies, perfiles o servidores personalizados.

Evite secretos en texto plano. Use el mecanismo de credenciales de su organización o el cifrado admitido por Maven, restrinja los permisos del archivo si contiene datos sensibles y nunca copie credenciales reales en documentación o commits.

## Verificación y solución de problemas

- Ejecute `idempiere-doctor` y confirme que existen el `settings.xml` y el repositorio locales.
- Vuelva a **Maven > User Settings** y compruebe las rutas absolutas del archivo y del repositorio.
- Si Eclipse continúa usando `~/.m2/repository`, pulse **Update Settings**, aplique la preferencia y actualice nuevamente los proyectos Maven.
- Si falta el archivo aislado, cierre Eclipse, ejecute `direnv reload` e inspeccione `.m2/settings.xml` antes de reiniciar el IDE.
- Si falla el acceso a dependencias, revise mirrors, proxy, certificados e identificadores de servidores. Compare con `mvn13 validate` para separar un problema de preferencias de m2e de un problema general de conectividad Maven.

La [FAQ oficial de m2e](https://eclipse.dev/m2e/documentation/m2e-faq.html) confirma que m2e usa Maven `settings.xml` para el repositorio local y la configuración específica del entorno. Consulte la [referencia oficial de Maven Settings](https://maven.apache.org/settings.html) para conocer los elementos admitidos.

Continúe con el [flujo del repositorio oficial](09-Flujo-del-Repositorio-Oficial-es) o el [flujo de contribución con fork](10-Flujo-de-Contribucion-con-Fork-es).
