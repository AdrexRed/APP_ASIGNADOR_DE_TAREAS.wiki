# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU05 |
| Nombre | Cerrar sesión  |
| Actor | usuario |
| Descripción | El usuario (Estudiante, profesor, Administrador) Debe dirigirse al apartado "cerrar sesión" una vez ahí debe darle clic al botón cerrar sesión y su perfil se desconectará y lo redireccionará la página de inicio   |
| Datos entrada | N/A |
| Datos salida | N/A |
| Requerimiento base | MU-RF04, MU-RF05 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ir al apartado "cerrar sesión" ||| 2. Darle clic al botón registrar||

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. No se cierra la sesión  |
|| 3.2 Mostrar mensaje en pantalla "No se ha cerrado la sesión, intente de nuevo" |


## Excepciones

| Excepción | Solución |
| --- | --- |
| El módulo autenticación no se encuentra habilitado | Guardar log del error y reiniciar aplicación |