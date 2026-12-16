# Flujo de trabajo con Git

- `main` es la rama principal. No se hacen commits directamente en ella.
- `dev` es la rama de integración, creada a partir de `main`.
- Para cada tarea o cambio se crea una rama `feature` a partir de `dev`.
  Los commits de la tarea se realizan en esa rama.
- La rama `feature` se fusiona en `dev` solo cuando lo solicite el responsable
  del proyecto.
- Para integrar `dev` en `main`, se crea un pull request para que el responsable
  del proyecto lo revise.

## Pasos habituales

1. Partir de `dev` actualizada y crear una rama para la tarea:

   ```sh
   git switch dev
   git pull --ff-only origin dev
   git switch -c feature/nombre-de-la-tarea
   ```

2. Realizar y verificar los cambios, y crear los commits en la rama `feature`:

   ```sh
   git add <archivos-de-la-tarea>
   git commit -m "Descripción del cambio"
   ```

3. Cuando el responsable solicite la integración, fusionar la rama en `dev`:

   ```sh
   git switch dev
   git pull --ff-only origin dev
   git merge feature/nombre-de-la-tarea
   git push origin dev
   ```

4. Cuando corresponda integrar en `main`, crear un pull request con `dev` como
   rama de origen y `main` como destino, y esperar la revisión del responsable.

Antes de cambiar de rama, comprobar los cambios pendientes con `git status`
para evitar mezclar trabajo de distintas tareas.
