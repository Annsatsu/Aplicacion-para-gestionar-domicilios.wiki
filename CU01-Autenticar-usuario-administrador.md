### Autenticar el usuario administrador

| Campo| Información|
| -----| ---- |
| Autor | Anna Sanchez - 02/10/2021 |
| Nombre | Autenticar usuario administrador |
| Descripción | Se debe autenticar el usuario administrador con un nombre de usuario y una contraseña de mínimo 9 caracteres, sí y solo sí los datos son correctos se redirecciona a la ventana principal con las opciones disponibles para el usuario, en tal caso de que los datos sean incorrectos, se mostrará una ventana emergente de error con el siguiente mensaje: "Datos incorrectos. Verifique la información" |
| Datos entrada| Usuario, contraseña |
| Datos salida| N/A |
| Actor | Usuario administrador |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![accesoadmin](https://user-images.githubusercontent.com/90293283/138375502-e1960e72-20f5-4f77-9a3d-0300ce421c00.png) ![inicio admin](https://user-images.githubusercontent.com/90293283/138378015-558c200b-549a-41a9-acd0-986f9fe35944.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digitar usuario y contraseña |  |
| 2. Hacer click sobre botón "Acceder"| 3. Validar que los datos ingresados sean validos y no estén vacíos  |
| | 4. Validar que el usuario exista|
| | 5. Validar que la contraseña sea correcta|
| | 6. Mostrar en pantalla el mensaje de éxito y la ventana principal con las opciones del usuario administrador |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos son vacíos | 1.1 No almacena la información |
| 2. Los caracteres de la contraseña debe ser mayor a 9 | 2.1. Muestra un mensaje "Ingrese una contraseña valida" |
|  | 2.2. Mostrar un mensaje en pantalla "Datos incorrectos"|
|  | 2.3. Volver a la pantalla de "Ingresar"|