# Command Reference

[Versión en español](12-Referencia-de-Comandos-es)

`.envrc` regenerates all nine commands in `.local-bin` during activation.

| Command | Purpose | Preconditions and side effects |
|---|---|---|
| `mvn13 [arguments]` | Runs `./mvnw` in the clone | Requires executable `mvnw`; may download and write into `.m2` |
| `eclipse-start` | Starts Eclipse with `workspace-13` | Requires the platform-specific Eclipse executable; starts a GUI process |
| `eclipse-choose` | Starts Eclipse with workspace chooser | Requires the platform-specific Eclipse executable; proposes the isolated workspace |
| `idempiere-root` | Opens a shell in the source clone | Requires `sources/idempiere` |
| `idempiere-clone` | Selects Git mode and clones `release-13` | Interactive; uses network; writes sources and `.idempiere-git.env` |
| `idempiere-remotes` | Displays mode and remote roles | Requires a clone and valid persisted mode |
| `idempiere-sync-upstream` | Fast-forwards the base branch | Requires clean `release-13`; fork mode pushes to `origin` |
| `idempiere-new-feature <branch>` | Updates base and creates a branch | Requires a valid name, clean tree, valid mode and remotes |
| `idempiere-doctor` | Audits environment consistency | Reads local metadata; may test GitHub SSH when origin uses SSH |

## Exit behavior

Wrappers use non-zero exit statuses for missing prerequisites, invalid state, or failed operations. `idempiere-doctor` returns non-zero when it records failures; warnings alone do not necessarily cause failure.

## Generated-command rule

Do not edit `.local-bin/*` directly. Changes disappear on the next activation. Edit the corresponding heredoc in `.envrc`, validate Bash syntax, authorize it again, and rerun the doctor.
