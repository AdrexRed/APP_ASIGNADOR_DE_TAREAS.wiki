# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU06 |
| Nombre | Realizar tarea  |
| Actor | Estudiante |
| Descripción | El Estudiante debe dirigirse al apartado "mis tareas" debe seleccionar la tarea que va a realizar, se habilitara el campo para que el estudiante escriba, pegue los diagramas de la respectiva tarea a realizar, según las indicaciones del docente |
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04,FP-RF02 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "mis tareas"|
|2. Seleccionar filtro de tareas| 3. Darle clic al botón filtrar|
|4. Seleccionar la tarea a realizar|5. Darle clic en el botón"realizar tarea"|
|6. Diligenciar los campos de la tarea a realizar|7 Guardar tarea|

## Flujo alterno

| Paso | Solución |
| --- | --- |
|5. No se habilite el campo para escribir  |
|| 3.2 Mostrar mensaje en pantalla "En este momento aun no se puede realizar esta tarea" |

| Paso | Solución |
| --- | --- |
|3. No se guarde la tarea |
|| 3.3 Mostrar mensaje en pantalla "La tarea no se ha guardado, intente nuevamente" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |