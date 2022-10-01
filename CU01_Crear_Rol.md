# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU02 |
| Nombre | Registrar usuarios|
| Actor | Administrador |
| Descripción | El sistema le solicitará al usuario (estudiante, administrador y profesor) que introduzca nombre de usuario, contraseña, correo electrónico y debe seleccionar el rol, que se almacenara en la base de datos  |
| Datos entrada | Nombre de usuario, contraseña, correo electrónico |
| Datos salida | N/A |
| Requerimiento base | MU-RF01,MU-RF02,MU-RF03 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | MU-RF05 Ingreso al sistema ,MU-RF06 Complejidad Contraseña, MU-RF07 Registro Contraseña  |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez- 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. selecciona la opción de registro||
|2. Colocar los datos indicados ( nombre de usuario, contraseña y correo) y seleccionar el respectivo rol | 3. Oprimir el botón " guardar" ||

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. no | 3.1 No almaceno los datos |
|| 3.2 Mostrar mensaje en pantalla "No hay atributos seleccionados, Seleccione atributos" |


## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |