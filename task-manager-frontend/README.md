# Administrador de tareas Frontend

Aplicación desarrollada con React, TypeScript, Vite y PNPM.

## Funciones actuales

- Operaciones CRUD de tareas.
- Validación al registrar y editar.
- Búsqueda por título.
- Filtro por estado.
- Ordenamiento de resultados.
- Persistencia mediante localStorage.
- Paginación local de resultados (5 por página).
- Interfaz adaptable.

## Ejecución

```bash
pnpm install
pnpm dev
```

## Validación técnica

```bash
pnpm lint
pnpm build
```

## Estructura principal

- `src/models`: tipos `Task`, `TaskFilter`, `TaskSort` y `TaskViewOptions`.
- `src/utils/task-validation.ts`: regla única de validación de títulos.
- `src/services/task-query.service.ts`: búsqueda, filtro y ordenamiento sin mutar la colección.
- `src/services/task-storage.service.ts`: lectura y escritura validada en localStorage.
- `src/components`: componentes de presentación e interacción.

## Alcance

Esta versión utiliza almacenamiento local del navegador (clave `task-manager.tasks`).
La conexión con la API REST se realizará en el EC3.

# Administrador de tareas Frontend
Aplicación desarrollada con React, TypeScript,
Vite, React Router y PNPM.
## Funciones actuales
- Navegación SPA.
- Página de inicio.
- Administración de tareas.
- Detalle mediante una ruta dinámica.
- Página 404.
- Operaciones CRUD.
- Validación de títulos.
- Búsqueda, filtros y ordenamiento.
- Persistencia mediante localStorage.
- Interfaz adaptable.
## Rutas
- `/`
- `/tasks`
- `/tasks/:taskId`
- `*`
## Ejecución
```bash
pnpm install
pnpm dev
```
## Validación técnica
```bash
pnpm lint
pnpm build
```
## Alcance
Esta versión utiliza almacenamiento local.
La API REST se integrará en la Actividad 10.
