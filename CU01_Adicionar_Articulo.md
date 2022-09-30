# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU01 |
| Nombre | Registro|
| Actor | Administrador |
| Descripción | El administrador creará dos roles (estudiante y profesor) Los cuales tendrán las siguientes características: El estudiante podria ver las tareas asignadas y subir las tareas, en cuanto al profesor podra crear una tarea, asignar una tarea aun estudiante, modificar una tarea, ver sus tareas asignadas y calificar las tareas |
| Datos entrada | Nombre y permisos |
| Datos salida | N/A |
| Requerimiento base | RQ01 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | MU-RF02 Rol cliente MU-RF03 Rol proveedor  |
| Mockup |  |
| Autor | Cristian Felipe Marin Benavides - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Crear rol||
|2. Seleccionar los permisos de cada atributo en el listado de atributos | 3. Oprimir el botón " guardar" ||

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No se selecciona ningún atributo | 3.1 No almaceno los datos |
|| 3.2 Mostrar mensaje en pantalla "No hay atributos seleccionados, Seleccione atributos" |


## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |