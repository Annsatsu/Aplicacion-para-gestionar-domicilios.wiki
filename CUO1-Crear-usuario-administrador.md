### Crear usuario administrador

| Campo| Información|
| -----| ---- |
| Autor | Anna Sanchez - 02/10/2021 |
| Nombre | Crear usuario administrador |
| Descripción | Crear un usuario El usuario gerente podrá crear una tienda con la siguiente información: nombre, dirección, nombre del barrio. Al guardar se debe mostrar una ventana emergente con el siguiente mensaje: "Tienda creada exitosamente" |
| Datos entrada| Nombre de la tienda, dirección, nombre del barrio |
| Datos salida| N/A |
| Actor | Usuario gerente |
| Requerimiento  base  | RQ04 |
| Precondiciones  | Usuario gerente autenticado |
| Postcondiciones | Regresar a la pantalla de inicio |
| Mockup| ![crear tienda](https://user-images.githubusercontent.com/90293283/137828232-d3dc5199-05ab-4a2c-9392-b2a7609e2fbb.png) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos pedidos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos sean validos y no estén vacíos  |
| | 4. Validar que la dirección sea valida|
| | 5. Persistir la información y devolver un mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito y la información guardada |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno la información  |
|  | 3.2. Mostrar un mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de "Crear tienda"|