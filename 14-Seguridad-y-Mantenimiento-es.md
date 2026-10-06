# Seguridad y mantenimiento

[English version](14-Security-and-Maintenance)

`.envrc` se ejecuta en la shell del desarrollador. Revise cada cambio antes de `direnv allow`.

`.gitignore` excluye `.direnv`, `.idempiere-git.env`, `.local-bin`, `.local-share`, `.m2`, `.p2`, Eclipse, `workspace-14` y `sources`. No confirme credenciales, tokens, claves SSH privadas, secretos Maven, cachés ni wrappers generados.

`.idempiere-git.env` se analiza como datos declarativos, se escribe de forma atómica y recibe permisos `600`. No coloque credenciales en sus URL.

Ante cambios de `.envrc`:

1. revise el diff;
2. ejecute `bash -n .envrc`;
3. autorice con `direnv allow`;
4. recargue dos veces;
5. ejecute `idempiere-doctor`;
6. compruebe wrappers;
7. actualice README y Wiki.

Las cachés Maven pueden descargarse de nuevo. P2 y workspace pueden contener configuración valiosa: respáldelos antes de limpiar. Los wrappers Git usan fast-forward y no hacen reset, force push, resolución automática ni Pull Requests.
