# Directorios y modelo de aislamiento

[English version](03-Directory-and-Isolation-Model)

```text
iDempiere13/
├── .envrc
├── .gitignore
├── .idempiere-git.env
├── .local-bin/
├── .m2/
│   ├── settings.xml
│   ├── repository/
│   └── wrapper/dists/
├── .p2/
├── eclipse/
├── sources/idempiere/
└── workspace-13/
```

`JAVA_HOME` impide usar otro JDK; `.m2` separa wrapper, configuración y dependencias; `.p2` separa aprovisionamiento de Eclipse; `workspace-13` separa metadatos del IDE; `sources/idempiere` separa el clon de la configuración; `.idempiere-git.env` conserva el rol de los remotos.

La activación crea `.local-bin`, `.m2/repository`, `.p2`, `sources` y `workspace-13`. Escribe `.m2/settings.xml` sólo si falta. Eclipse es una ruta esperada; las fuentes sólo se llenan mediante clon.

`.local-bin` es regenerable. Las cachés Maven pueden descargarse de nuevo, pero su eliminación requiere red. Proteja P2 y el workspace antes de limpiar datos locales.
