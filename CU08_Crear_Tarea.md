# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU08 |
| Nombre | Crear tarea  |
| Actor | Profesor |
| Descripción | El profesor se debe dirigir al apartado "mis tareas" ahí seleccionar la opción que dice crear tarea, en él deberá colocar el título de la tarea, la descripción y para cuando debe ser entregada la tarea|
| Datos entrados | N/A |
| Datos salidos | N/A |
| Requerimiento base | MU-RF04, MU-RF05,MU-RF04 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "mis tareas"|
|2. Seleccionar "crear tarea| 
|4. Diligenciar la información indicada|5. Darle clic en el botón"Crear tarea"|

## Flujo alterno

| Paso | Solución |
| --- | --- |
|5. No se diligencie los campos de fecha de entrega |
|| 3.2 Mostrar mensaje en pantalla "Falta asignar una fecha de entrega de la tarea, por favor asignar una fecha" |

| Paso | Solución |
| --- | --- |
|5. La fecha de entrega es anterior a la fecha del día en que se creó la tarea |
|| 3.3 Mostrar mensaje en pantalla "La fecha es errónea, intente nuevamente" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |