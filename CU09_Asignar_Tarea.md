# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU09 |
| Nombre | Asignar tarea  |
| Actor | Profesor |
| Descripción | El profesor se debe dirigir al apartado "mis tareas" ahí seleccionar la tarea que previamente se creó, debe ingresar a la tarea y darle en el botón "asignar tare" se desplegara el listado de estudiantes, se seleccionará un estudiante y darle clic en el botón "asignar" |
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
|2. Seleccionar la tarea a asignar| 
|3. Darle clic en el botón "asignar tarea"|
|4. Asignar estudiante a la tarea "asignar tarea"|5. Darle clic en el botón"Asignar"|
## Flujo alterno

| Paso | Solución |
| --- | --- |
|5. No se despliegue la lista de estudiantes|
|| 3.2 Mostrar mensaje en pantalla "No hay estudiantes registrados en este momento, por favor asignar una fecha" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos de estudiantes no se encuentra habilitado | Guardar log del error y reiniciar aplicación |