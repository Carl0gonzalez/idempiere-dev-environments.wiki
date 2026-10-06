# Command Reference

[Versión en español](12-Referencia-de-Comandos-es)

`.envrc` regenerates all eleven commands in `.local-bin` during activation.

| Command | Purpose | Preconditions and side effects |
|---|---|---|
| `mvn14 [arguments]` | Runs `./mvnw` in the clone | Requires executable `mvnw`; may download and write into `.m2` |
| `eclipse-start` | Starts Eclipse with `workspace-14` | Requires the platform-specific Eclipse executable; starts a GUI process |
| `eclipse-choose` | Starts Eclipse with workspace chooser | Requires the platform-specific Eclipse executable; proposes the isolated workspace |
| `idempiere-root` | Opens a shell in the source clone | Requires `sources/idempiere` |
| `idempiere-clone` | Selects Git mode and clones `master` | Interactive; uses network; writes sources and `.idempiere-git.env` |
| `idempiere-remotes` | Displays actual remote URLs | Requires a clone |
| `idempiere-sync-upstream` | Fast-forwards the base branch | Requires clean `master`; local update only, no push |
| `idempiere-new-feature <branch>` | Updates base and creates a branch | Requires a valid name, clean tree, valid mode and remotes |
| `idempiere-doctor [--network]` | Audits environment consistency | Reads local metadata; tests GitHub SSH only with `--network` |
| `idempiere-help [command]` | Lists commands or displays help | Does not run the requested command |
| `idempiere-git-check` | Validates saved mode and actual remotes | Fails for missing checkout or inconsistent remotes |

## Exit behavior

Wrappers use non-zero exit statuses for missing prerequisites, invalid state, or failed operations. `idempiere-doctor` returns non-zero when it records failures; warnings alone do not necessarily cause failure.

## Generated-command rule

Do not edit `.local-bin/*` directly. Changes disappear on the next activation. Edit the corresponding heredoc in `.envrc`, validate Bash syntax, authorize it again, and rerun the doctor.

## Help and local manuals

```sh
idempiere-help
idempiere-help mvn14
mvn14 help
idempiere-clone --help
man idempiere-sync-upstream
```

Every executable helper accepts `help`, `--help`, `-h` and `--man` as its first argument. Help and most messages use `LC_ALL`, then `LC_MESSAGES`, then `LANG`: Spanish for `es`, English otherwise. JDK selection and some configuration errors retain Spanish messages. Manual pages are generated in `.local-share/man/es/man1` and `en/man1`; `MANPATH` selects the locale at load time. Install `man` and reload direnv after changing locale.
