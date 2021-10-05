### Creación de tienda

| Campo| Información|
| -----| ---- |
| Autor | Anna Sanchez - 02/10/2021 |
| Nombre | Creación de la tienda |
| Descripción | Crear una tienda con la siguiente información: nombre, dirección, nombre del barrio |
| Datos entrada| Nombre, dirección, nombre del barrio |
| Datos salida| N/A |
| Actor | Usuario gerente |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón registrar viaje. ![Demo (1)](https://user-images.githubusercontent.com/54365595/115477272-32770b80-a209-11eb-8186-ea46ac5a2655.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos pedidos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos sean validos y no estén vacíos  |
| | 4. Validar que la dirección sea valida|
| | 5. Persistir la información y devolver un mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito y la información guardada|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno la información  |
|  | 3.2. Mostrar un mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de "Tienda"|