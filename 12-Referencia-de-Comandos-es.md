# Referencia de comandos

[English version](12-Command-Reference)

| Comando | Función | Condiciones y efectos |
|---|---|---|
| `mvn13 [argumentos]` | Ejecuta `./mvnw` | Requiere `mvnw`; puede descargar y escribir en `.m2` |
| `eclipse-start` | Abre Eclipse con `workspace-13` | Requiere el ejecutable de Eclipse correspondiente a la plataforma |
| `eclipse-choose` | Abre el selector de workspace | Propone el workspace aislado |
| `idempiere-root` | Abre una shell en las fuentes | Requiere el clon |
| `idempiere-clone` | Elige modo Git y clona `release-13` | Interactivo; red; escribe fuentes y configuración |
| `idempiere-remotes` | Muestra modo y roles remotos | Requiere clon y modo válido |
| `idempiere-sync-upstream` | Actualiza la rama base por fast-forward | Exige rama y árbol limpio; en fork hace push |
| `idempiere-new-feature <rama>` | Actualiza base y crea rama | Exige nombre, árbol y remotos válidos |
| `idempiere-doctor` | Audita el entorno | Lee metadatos; prueba SSH sólo si corresponde |

Los comandos devuelven estado no cero ante requisitos ausentes o estado inválido. El doctor falla si registra errores; los avisos por sí solos no necesariamente bloquean.

Todos se regeneran desde `.envrc`. Corrija el heredoc de origen, valide Bash, autorice y ejecute nuevamente el doctor.
