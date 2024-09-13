## Descripción

| Campo| Información|
| -----| ---- |
| Autor | @ptorres|
| Nombre |Permitir Actualizar Stock|
| Descripción |El sistema tiene que Actualizar automáticamente el stock del inventario tras registrar una compra o una venta.|
|Datos entrada |Registrar una compra o una venta |
| Datos salida| mensaje (stock actualizado en el inventario)|
| Actor | administrador |
| Requerimiento  base  | RQ-03 |
| Precondiciones  |El administrador debe registrar una compra o venta.|
| Postcondiciones |El inventario refleja los cambios correctos en el stock de los productos a los que se les realizo compra o venta.|
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
|1.dar clic en el botón **registrar compra** o **registrar venta** |2.calcular y ajustar el stock del inventarió en tiempo real |
| |3.mostrar un mensaje **stock actualizado en el inventario**  |


## Excepciones

| Paso | Solución|
| -----| ---- |
|2.Error en el calculo de stock|3.mostrar mensaje **Error al actualizar el stock** |

