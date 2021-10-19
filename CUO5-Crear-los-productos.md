### Crear los productos

| Campo| Información|
| -----| ---- |
| Autor | Anna Sanchez - 02/10/2021 |
| Nombre | Crear los productos |
| Descripción | El usuario gerente podrá crear los productos que tendrán cada tienda con la siguiente información: nombre, peso, referencia, precio. Al guardar se debe mostrar una ventana emergente con el siguiente mensaje: "Producto creado exitosamente" y la información del producto que se creo. Cada producto se asocia a una tienda |
| Datos entrada| Nombre del producto, peso, referencia, precio |
| Datos salida| N/A |
| Actor | Usuario gerente |
| Requerimiento  base  | RQ05 |
| Precondiciones  | Usuario gerente autenticado |
| Postcondiciones | Regresar a la pantalla de inicio |
| Mockup| ![producto](https://user-images.githubusercontent.com/90293283/137999100-4baa524f-8e55-49b2-a326-90f6caec553c.png) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos pedidos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos sean validos y no estén vacíos  |
| | 4. Persistir la información y devolver un mensaje de éxito |
| | 5. Mostrar en pantalla el mensaje de éxito y la información guardada |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno la información  |
|  | 3.2. Mostrar un mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de "Crear producto"|