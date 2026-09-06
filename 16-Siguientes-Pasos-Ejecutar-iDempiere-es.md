# Siguientes pasos: ejecutar iDempiere

[English version](16-Next-Steps-Running-iDempiere)

El entorno prepara fuentes, build, Git y aislamiento de Eclipse. Ejecutar la aplicación completa requiere procedimientos upstream adicionales:

- instalar y proteger PostgreSQL u Oracle;
- obtener e importar la base seed compatible;
- ejecutar el setup de iDempiere;
- configurar conexión y propiedades;
- seleccionar configuraciones de ejecución de Eclipse;
- iniciar, detener y actualizar el servidor.

Este repositorio no automatiza esas tareas. Versiones de base, paquetes seed y comandos deben coincidir con las fuentes reales de release 13 y la documentación oficial vigente.

Flujo recomendado: complete la [lista de verificación](15-Lista-Completa-de-Verificacion-es), confirme el build, lea las guías oficiales, prepare una base sólo de desarrollo con credenciales seguras, importe el seed, ejecute el setup y lance desde el workspace aislado.

> **Importante**
> No use comandos históricos de base de datos o contraseñas predeterminadas sin validarlos. Las páginas antiguas de la Wiki oficial están marcadas como obsoletas.
