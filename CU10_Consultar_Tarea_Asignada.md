## Consultar Tareas Asignadas

| Campo | Información |
| --- | --- |
| Código | CU10 |
| Nombre | Consultar Tareas Asignadas |
| Actor | Profesor |
| Descripción | El profesor se debe dirigir al apartado "mis tareas" selecciona la opción de filtrar tareas y podrá ver las tareas asignadas a los estudiantes, ahi podra ver el estado de cada tarea  |
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04, FP-RF01, FP-RF02 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "mis tareas"|
|2. Seleccionar la opción de filtrar tareas asignada| 3. Darle clic en el "botón"filtrar"|

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No se despliegue la lista de tareas asignadas|
|| 3.2 Mostrar mensaje en pantalla "No hay tareas asignadas en este momento" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos de estudiantes no se encuentra habilitado | Guardar log del error y reiniciar aplicación |