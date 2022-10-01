# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU06 |
| Nombre | Consultar tarea  |
| Actor | Estudiante |
| Descripción | El Estudiante debe dirigirse al apartado "mis tareas" ahí podrá ver todas las tareas que tiene asignadas por parte del profesor, en este apartado podrá visualizar cuáles están pendiente por realizar, las que ya están realizadas y pendientes por calificar y las que ya se encuentran calificadas |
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
|2. Seleccionar filtro de tareas| 3. Darle clic al botón filtrar||

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No tiene tareas asignadas |
|| 3.2 Mostrar mensaje en pantalla "no tiene tareas asignadas hasta el momento" |

| Paso | Solución |
| --- | --- |
|3. No tiene tareas realizadas |
|| 3.3 Mostrar mensaje en pantalla "no tiene tareas realizadas hasta el momento" |

| Paso | Solución |
| --- | --- |
|3. No tiene tareas calificadas |
|| 3.2 Mostrar mensaje en pantalla "no tiene tareas asignadas hasta el momento" |

| Paso | Solución |
| --- | --- |
|3. No tiene tareas asignadas |
|| 3.3 Mostrar mensaje en pantalla "no tiene tareas calificadas hasta el momento" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo dela base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |