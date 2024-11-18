## Descripción

| Campo| Información|
| -----| ---- |
| Autor | Michael Sierra|
| Nombre |Eliminar Cliente |
| Descripción |Permitir la eliminación de un cliente del sistema, siempre y cuando no esté asociado a una compra.|
| Datos salida| mensaje (Cliente eliminado)|
| Actor | administrador |
| Requerimiento  base  | RQ-09 |
| Precondiciones  |El Cliente no debe tener compras registradas.|
| Postcondiciones |El Cliente ya no aparece en el sistema.|
| Mockup| ![eliminarcliente](https://github.com/user-attachments/assets/c96bd614-6187-48ef-b801-13b960e2e115) |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| 1.Busca los datos del cliente con su NUI |  |
| 2.Se da click en el botón buscar  | 3. El sistema recupera los datos del Cliente |
| 4.Se da click en el botón Eliminar| 5. Mensaje ('El Cliente a sido Eliminado con exito') |
