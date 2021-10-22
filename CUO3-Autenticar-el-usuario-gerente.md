### Autenticar el usuario gerente

| Campo| Información|
| -----| ---- |
| Autor | Anna Sanchez - 02/10/2021 |
| Nombre | Autenticar usuario gerente |
| Descripción | Se debe autenticar el usuario gerente con un nombre de usuario y una contraseña de mínimo 9 caracteres, sí y solo sí los datos son correctos se redirecciona a la ventana principal con las opciones disponibles para el usuario, en tal caso de que los datos sean incorrectos, se mostrará una ventana emergente de error con el siguiente mensaje: "Datos incorrectos. Verifique la información" |
| Datos entrada| Usuario, contraseña |
| Datos salida| N/A |
| Actor | Usuario gerente |
| Requerimiento  base  | RQ04 |
| Precondiciones  | N/A |
| Postcondiciones | N/A |
| Mockup| ![accesogerente](https://user-images.githubusercontent.com/90293283/138375304-bee69d44-07d5-4dd3-810a-6bf811139447.png) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digitar usuario y contraseña |  |
| 2. Hacer click sobre botón "Acceder"| 3. Validar que los datos ingresados sean validos y no estén vacíos  |
| | 4. Validar que el usuario exista|
| | 5. Validar que la contraseña sea correcta|
| | 6. Mostrar en pantalla el mensaje de éxito y la ventana principal |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. El usuario no existe |
|  | 3.2. Mostrar un mensaje en pantalla "Datos incorrectos"|
|  | 3.3. Volver a la pantalla de "Ingresar"|