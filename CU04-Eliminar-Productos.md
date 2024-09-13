## Descripción

| Campo| Información|
| -----| ---- |
| Autor | @ptorres|
| Nombre |Eliminar productos |
| Descripción |Permitir al usuario eliminar un producto del inventario, siempre y cuando no este vinculado a una compra o venta.|
|Datos de entrada| seleccionar del producto a eliminar |
| Datos salida| mensaje (Producto eliminado)|
| Actor | administrador |
| Requerimiento  base  | RQ-02 |
| Precondiciones  |El producto no debe de estar vinculado a ventas o compras|
| Postcondiciones |N/A|
| Mockup|![Captura de pantalla 2024-09-12 162423](https://github.com/user-attachments/assets/6ea5bcc9-f8c1-4278-a952-ebd2c6a6b998)|

## Flujo 

| Actor | Sistema|
| -----| ---- |
|1.seleccionar el producto que voy a eliminar |  |
|2.dar clic en el botón **Eliminar Producto** |3.Elimina el producto de la base de datos.|
||4.Confirmar con un mensaje **El Producto se ha Eliminado**|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1.Que el producto este vinculado a una compra o a una venta|2.Mostrar un mensaje **No se puede eliminar un producto que esta asociado a una compra o una venta.**|

