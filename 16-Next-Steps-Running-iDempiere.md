# Next Steps: Running iDempiere

[Versión en español](16-Siguientes-Pasos-Ejecutar-iDempiere-es)

Completing this environment prepares sources, build tooling, Git, and Eclipse isolation. Running a complete iDempiere application requires additional upstream procedures.

## Outside `.envrc` scope

- installing and securing PostgreSQL or Oracle;
- obtaining and importing the appropriate seed database;
- running the iDempiere setup process;
- configuring application and database connection properties;
- selecting and launching Eclipse run configurations;
- starting, stopping, and upgrading an application server.

These tasks are intentionally not automated by this repository. Database versions, seed packages, setup properties, and runtime commands must match the actual iDempiere 13 source and official installation documentation.

## Recommended handoff

1. Complete the [setup checklist](15-Complete-Setup-Checklist).
2. Confirm `mvn13 verify` or diagnose its failure.
3. Read the current official iDempiere basic installation and development guides.
4. Provision a development-only database using secure local credentials.
5. Import the release-compatible seed database.
6. Run the upstream setup procedure.
7. Configure and launch iDempiere from the isolated Eclipse workspace.

> **Important**
> Do not use historical database commands or default-password examples without validating them against current official documentation. Older Wiki pages are explicitly marked as deprecated.
