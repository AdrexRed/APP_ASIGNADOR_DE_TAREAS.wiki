# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU04 |
| Nombre | Registrar contraseña |
| Actor | usuario |
| Descripción | El usuario (Estudiante, profesor, Administrador) Debe registrar una contraseña en el momento del registro al aplicativo, para ello la contraseña debe cumplir con el requerimiento MU-RF06 y MU-RF07  |
| Datos entrada | contraseña |
| Datos salida | N/A |
| Requerimiento base | RQ01 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ingreso a la pantalla de registro  ||
|2. Llenar los campos requeridos |
|3. Colocar la contraseña del tamaño y complejidad indicada | 3. Darle clic al botón registrar||

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. El usuario no ingresa la contraseña  |
|| 3.2 Mostrar mensaje en pantalla "El campo contraseña esta en blanco, intente de nuevo" |

| Paso | Solución |
| --- | --- |
|3. La contraseña no cumple con la longitud indicada  |
|| 3.3 Mostrar mensaje en pantalla "La contraseña le faltan caracteres, intente nuevamente" |

| Paso | Solución |
| --- | --- |
|3. Contraseña no cumple con el criterio de seguridad |
|| 3.4 Mostrar mensaje en pantalla "Contraseña debe incluir un número, una letra y un símbolo, intente nuevamente" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo de almacenamiento de la base de datos no se encuentra habilitado | Guardar log del error y reiniciar aplicación |