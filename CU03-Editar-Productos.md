## Descripción

| Campo| Información|
| -----| ---- |
| Autor | @ptorres|
| Nombre |Editar productos |
| Descripción |Permitir al usuario modificar los datos de un producto ya existente en el inventario. |
|Datos de entrada| Información del producto que voy a modificar |
| Datos salida| mensaje (Producto editado)|
| Actor | administrador |
| Requerimiento  base  | RQ-02 |
| Precondiciones  |El producto tiene que existir en el inventario |
| Postcondiciones |El producto muestra la información actualizada|
| Mockup|![Captura de pantalla 2024-09-12 171559](https://github.com/user-attachments/assets/d5703470-81ac-4fdc-84a9-b879d328ace4)|

## Flujo 

| Actor | Sistema|
| -----| ---- |
|1.seleccionar el producto que se va a editar |  |
|2.dar clic en el botón **Editar Producto** |3.muestra los datos actuales del producto|
|4.modificar los datos del producto||
|5.dar clic en el botón **Editar Producto**|6.Actualiza la base de datos con los nuevos datos|
||7.Confirmar con un mensaje **el producto ha sido actualizado**|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 5.Error al actualizar datos  |Mostrar mensaje **Error al actualizar, intente de nuevo mas tarde**|

