# SuriOS-COROS

Proyecto independiente para watchfaces COROS.

CorosLink se utilizará para edición, previsualización y envío.
Orca/Codex gestionará el código y la documentación.

## Estado del PACE 3

La versión vigente es la [V1 de 22 capas](docs/SPRINT_2.md), con instalación confirmada. La [V0](docs/SPRINT_1.md) queda como referencia. Los tres sprints están cerrados, incluida la [reorganización](docs/SPRINT_3.md).

## Archivos locales

- [Recursos gráficos](assets/) y [procedimiento de intercambio](docs/COROSLINK_HANDOFF.md).
- Las carpetas locales `exports/incoming` y `exports/outgoing` se reservan para intercambios.
- El 28/12/2026 se verificaron copias de V0 y V1 en `exports/backups/PACE3-V*-20261228.zip`. Cada ZIP conserva el directorio original del proyecto, su manifiesto, resumen, plantilla y vista previa. Para recuperar los archivos, extraer primero en una carpeta temporal y comparar con la versión instalada antes de reemplazar nada.

Git excluye todo `exports/`. Estas copias locales son respaldos de edición, no paquetes para instalar en el reloj.

[Sprint 4 · Conservación de los proyectos PACE 3](docs/SPRINT_4.md) · Cierre documental del 28/12/2026
