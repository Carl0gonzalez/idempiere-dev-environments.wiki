# Referencia de comandos

[English version](12-Command-Reference)

| Comando | Función | Condiciones y efectos |
|---|---|---|
| `mvn14 [argumentos]` | Ejecuta `./mvnw` | Requiere `mvnw`; puede descargar y escribir en `.m2` |
| `eclipse-start` | Abre Eclipse con `workspace-14` | Requiere el ejecutable de Eclipse correspondiente a la plataforma |
| `eclipse-choose` | Abre el selector de workspace | Propone el workspace aislado |
| `idempiere-root` | Abre una shell en las fuentes | Requiere el clon |
| `idempiere-clone` | Elige modo Git y clona `master` | Interactivo; red; escribe fuentes y configuración |
| `idempiere-remotes` | Muestra modo y roles remotos | Requiere clon y modo válido |
| `idempiere-sync-upstream` | Actualiza la rama base por fast-forward | Exige `master` y árbol limpio; actualización local, sin push |
| `idempiere-new-feature <rama>` | Actualiza base y crea rama | Exige nombre, árbol y remotos válidos |
| `idempiere-doctor [--network]` | Audita el entorno | Lee metadatos; SSH sólo con `--network` |
| `idempiere-help [comando]` | Lista comandos o muestra ayuda | No ejecuta el comando solicitado |
| `idempiere-git-check` | Valida modo guardado y remotos reales | Falla si el clon falta o los remotos no coinciden |

Los comandos devuelven estado no cero ante requisitos ausentes o estado inválido. El doctor falla si registra errores; los avisos por sí solos no necesariamente bloquean.

Todos se regeneran desde `.envrc`. Corrija el heredoc de origen, valide Bash, autorice y ejecute nuevamente el doctor.

## Ayuda y manuales locales

```sh
idempiere-help
idempiere-help mvn14
mvn14 help
idempiere-clone --help
man idempiere-sync-upstream
```

Todos los helpers ejecutables aceptan `help`, `--help`, `-h` y `--man` como primer argumento. Ayuda y la mayoría de mensajes usan `LC_ALL`, luego `LC_MESSAGES` y `LANG`: español para `es`, inglés para los demás idiomas. La selección de JDK y algunos errores de configuración conservan mensajes en español. Los manuales se generan en `.local-share/man/es/man1` y `en/man1`; `MANPATH` selecciona el idioma durante la carga. Instale `man` y recargue direnv después de cambiar el locale.
