# Preguntas de cierre EC2 F3 A8

## 1 ¿Por qué las reglas de validación se colocaron en una utilidad?

Porque la misma regla se usa en dos lugares: al registrar (TaskForm) y al editar (TaskItem). Si cada componente tuviera su propia validación, tendría que cambiarla en dos partes y podrían quedar diferentes. Con `validateTaskTitle` en `src/utils` hay una sola fuente de las reglas y los componentes solo la llaman.

## 2 ¿Qué significa el retorno string | null de validateTaskTitle?

Si el título tiene un problema, la función regresa un texto con el mensaje de error. Si el título es válido regresa `null`. Así el componente pregunta "¿hay mensaje?": si lo hay lo muestra y detiene el envío; si es `null` continúa con la operación. TypeScript obliga a revisar ese caso antes de seguir.

## 3 ¿Qué función cumplen aria-invalid, aria-describedby y role alert?

`aria-invalid` le indica a los lectores de pantalla que el campo tiene un valor incorrecto (y también lo uso en CSS para pintar el borde rojo). `aria-describedby` conecta el campo con el texto de ayuda y con el mensaje de error mediante sus `id`, para que se lean junto con el campo. `role="alert"` hace que el mensaje de error se anuncie en cuanto aparece.

## 4 ¿Por qué query, filter y sortBy son estados controlados?

Porque el valor que muestran los controles viene del estado de App y cada cambio se avisa con una función (`onQueryChange`, `onFilterChange`, `onSortChange`). De esta forma App siempre conoce los criterios actuales, puede usarlos para calcular la vista y puede reiniciarlos con "Limpiar criterios".

## 5 ¿Por qué visibleTasks no debe almacenarse como estado independiente?

Porque se puede calcular en cada renderizado a partir de `tasks`, `query`, `filter` y `sortBy`. Si la guardara como otro estado tendría dos colecciones que mantener sincronizadas, y al agregar, editar o eliminar una tarea podría quedar desactualizada. Calcularla evita duplicar datos.

## 6 ¿Cómo se normaliza una búsqueda?

Se quitan los espacios del inicio y del final con `trim()` y se convierte a minúsculas con `toLocaleLowerCase('es-MX')`. El título de cada tarea también se pasa a minúsculas antes de comparar con `includes`, por lo que "  REACT " y "react" encuentran lo mismo.

## 7 ¿Por qué se crea una copia antes de utilizar sort?

Porque `sort` modifica el arreglo sobre el que se ejecuta. Si se ordenara directamente el estado se estaría mutando y React podría no detectar el cambio. Con `[...filteredTasks].sort(...)` se ordena una copia y la colección original queda igual.

## 8 ¿Qué responsabilidad tiene task-query.service.ts?

Recibir la lista de tareas y los criterios de consulta y regresar la lista que se debe mostrar: filtra por título y estado, y ordena por actualización, creación o título. No conoce componentes ni modifica el estado; solo transforma datos.

## 9 ¿Por qué el resultado de JSON.parse se trata como unknown?

Porque lo guardado en localStorage puede ser cualquier cosa: alguien pudo modificarlo desde las herramientas del navegador o pudo quedar de otra versión. Tratarlo como `unknown` obliga a comprobar su forma antes de usarlo como `Task[]` en lugar de confiar en que es correcto.

## 10 ¿Qué comprueba la función isTask?

Que el valor sea un objeto y que tenga `id` y `title` de tipo texto, `status` igual a `pending` o `completed`, y `createdAt` y `updatedAt` como textos que se puedan convertir en una fecha válida. Si todos los elementos del arreglo pasan, se usan; si no, se cargan las tareas de respaldo.

## 11 ¿Qué ventaja ofrece la inicialización diferida de useState?

Al pasar una función (`() => loadTasks(initialTasks)`) React la ejecuta solo cuando crea el estado. Así localStorage se lee una sola vez al iniciar y no en cada renderizado.

## 12 ¿Por qué localStorage se sincroniza mediante useEffect?

Porque localStorage es un sistema externo a React. `useEffect` se ejecuta después del renderizado y, con la dependencia `[tasks]`, solo vuelve a guardar cuando cambia la colección. Así cualquier operación CRUD queda guardada sin tener que llamar a `saveTasks` en cada función.

## 13 ¿Por qué TaskSummary recibe tasks y TaskList recibe visibleTasks?

El resumen debe mostrar los totales reales de todas las tareas, sin importar la búsqueda o el filtro. La lista, en cambio, debe mostrar solo los resultados de la consulta. (Con el desafío de paginación, la lista recibe la página actual de `visibleTasks`).

## 14 ¿Qué información se pierde y cuál permanece al recargar?

Permanecen las tareas con sus títulos, estados y fechas porque están en localStorage. Se pierden la búsqueda, el filtro, el orden y la página actual, que regresan a sus valores iniciales, así como cualquier edición que no se haya guardado.

## 15 ¿Qué dificultad encontraste y cómo la resolviste?

Escribe aquí tu experiencia. Ejemplo: al ordenar por "Actualización reciente" no entendía por qué una tarea editada cambiaba de lugar; revisé que `handleEditTask` actualiza `updatedAt` y que el servicio ordena por esa fecha, así que era el comportamiento esperado.
