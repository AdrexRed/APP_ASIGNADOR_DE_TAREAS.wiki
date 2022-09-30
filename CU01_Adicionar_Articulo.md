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
|2. Seleccionar los permisos de cada atributo en el listado de atributos | 3. Validar que los campos de los datos no estén vacíos |
|| 4. Validar que el serial sea un numero entero no negativo y el nombre no contenga caracteres especiales |
|| 5. Almacenar articulo con el nombre y la serial |
|| 6. Generar alerta con el mensaje "¡Ingresado exitosamente!" |

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. Los campos de los datos están vacíos | 3.1 No almaceno los datos |
|| 3.2 Mostrar mensaje en pantalla "No hay datos ingresados, ingrese datos nuevamente" |

| Paso | Solución |
| --- | --- |
|4. El nombre contiene caracteres especiales o el serial no es un numero positivo | 4.1 No almaceno los datos |
|| 4.2 Mostrar mensaje en pantalla "Información no valida contiene (caracteres especiales) o el numero no es un entero positivo" |
|| 4.3 Mostrar mensaje en pantalla "Error, Ingrese nuevamente los datos" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |