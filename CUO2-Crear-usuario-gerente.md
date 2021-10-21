### Crear usuario gerente

| Campo| Información|
| -----| ---- |
| Autor | Anna Sanchez - 02/10/2021 |
| Nombre | Crear usuario gerente |
| Descripción | Se va a crear un usuario gerente para que este pueda tener las funciones básicas de la aplicación, el usuario debe tener al menos una letra en mayúscula y números. Para la contraseña se debe tener en cuenta que sea una combinación entre mayúsculas, números y caracteres especiales |
| Datos entrada| Usuario, contraseña |
| Datos salida| N/A |
| Actor | Usuario administrador |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup|  |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digitar usuario y contraseña nuevo |  |
| 2. Hacer click sobre botón "Crear"| 3. Validar que los datos ingresados sean validos y no estén vacíos |
| | 4. Validar que el usuario no exista |
| | 5. Mostrar en pantalla el mensaje de usuario creado y volver a la pantalla de Ingresar |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. El usuario y contraseña no son validos |
|  | 3.2. Mostrar un mensaje en pantalla "Datos inválidos"|
|  | 3.3. Volver a la pantalla de "Crear usuario"|