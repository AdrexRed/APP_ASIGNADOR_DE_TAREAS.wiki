## Calificar Tareas

| Campo | Información |
| --- | --- |
| Código | CU012 |
| Nombre | Calificares Tareas |
| Actor | Profesor |
| Descripción | El profesor se debe dirigir al apartado "mis tareas" ahí seleccionará la tarea que se encuentre finalizada, luego dará clic en el botón, calificar, una vez ahí podrá dejar correcciones y anotaciones a la tarea y posteriormente dar una nota de 0 a 5, una vez finalizada la edición se procederá a dar clic en el botón guardar  |
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04, FP-RF01,FP-RF02,FE-RF02 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "mis tareas"|
|2. Seleccionar la tarea a calificar| 
|3. Modificar los campos a editar|4. Darle clic en el botón "guardar"|
## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No se despliegue la lista de tareas finalizadas|
|| 3.2 Mostrar mensaje en pantalla "No hay tareas para calificar en este momento" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos tareas no se encuentra habilitado | Guardar log del error y reiniciar aplicación |