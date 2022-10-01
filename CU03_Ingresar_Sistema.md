# Adicionar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU03 |
| Nombre | Ingresar al sistema |
| Actor | usuario |
| Descripción | El usuario (Estudiante, profesor, Administrador) Debe ingresar al sistema colocando su correo electrónico y su contraseña previamente definida en el registro   |
| Datos entrada | Correo electrónico y contraseña |
| Datos salida | N/A |
| Requerimiento base | RQ01 |
| Precondiciones | Debe estar previamente resgistrado  |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup |  |
| Autor | Andres Camilo Machuca Rodriguez - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
|1. Ingresar a la pantalla de inicio de sesión  ||
|2. Colocar el correo electrónico y contraseña | 3. Darle clic al botón ingresar||

## Flujo alterno

| Paso | Solución |
| --- | --- |
|3. El usuario no este registrado  |
|| 3.2 Mostrar mensaje en pantalla "Usuario no está registrado, regístrese en el siguiente apartado" |

| Paso | Solución |
| --- | --- |
|3. El usuario es incorrecto  |
|| 3.3 Mostrar mensaje en pantalla "Usuario incorrecto, intente nuevamente" |

| Paso | Solución |
| --- | --- |
|3. Contraseña incorrecta  |
|| 3.4 Mostrar mensaje en pantalla "Contraseña incorrecta, intente nuevamente" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |