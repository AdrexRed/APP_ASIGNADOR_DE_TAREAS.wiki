## Modificar Tareas

| Campo | Información |
| --- | --- |
| Código | CU011 |
| Nombre | Modificar Tareas |
| Actor | Profesor |
| Descripción | El profesor se debe dirigir al apartado "mis tareas" ahí seleccionará la tarea que desea modificar, luego dará clic en el botón, editar, una vez ahí podrá editar cualquier aspecto de la tarea, una vez finalizada la edición se procederá a dar clic en el botón guardar  |
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04, FP-RF01 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "mis tareas"|
|2. Seleccionar la tarea a editar| 
|3. Modificar los campos a editar|4. Darle clic en el botón "guardar"|
## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No se despliegue la lista de tareas|
|| 3.2 Mostrar mensaje en pantalla "No hay tareas creadas en este momento" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos tareas no se encuentra habilitado | Guardar log del error y reiniciar aplicación |