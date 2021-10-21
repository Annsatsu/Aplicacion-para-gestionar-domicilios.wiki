### Sectorizar las tiendas

| Campo| Información|
| -----| ---- |
| Autor | Anna Sanchez - 02/10/2021 |
| Nombre | Sectorizar las tiendas |
| Descripción | El usuario gerente podrá sectorizar las tiendas teniendo en cuenta el barrio donde están ubicada cada tienda |
| Datos entrada| Información de la tienda |
| Datos salida| N/A |
| Actor | Usuario gerente |
| Requerimiento  base  | RQ06 |
| Precondiciones  | Usuario gerente autenticado |
| Postcondiciones | Regresar a la pantalla de tiendas |
| Mockup|  |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Elegir la tienda para ser sectorizada |  |
| 2. Digitar un barrio y hacer click sobre botón "Asignar"| 3. Validar que los datos sean validos y no estén vacíos |
| | 4. Persistir la información y devolver un mensaje de éxito |
| | 5. Mostrar en pantalla el mensaje de éxito y la información guardada |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno la información  |
|  | 3.2. Mostrar un mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de "Tiendas"|