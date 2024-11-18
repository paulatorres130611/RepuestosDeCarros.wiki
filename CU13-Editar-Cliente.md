## Descripción

| Campo| Información|
| -----| ---- |
| Autor | Michael Sierra|
| Nombre | Editar Cliente |
| Descripción |Permitir la modificación de los datos de un Cliente únicamente (nombre, dirección, teléfono y correo.) que se encuentren ya registrado.|
| Datos entrada|Unicamente los datos que se pueden modificar |
| Datos salida| mensaje (Cliente actualizado)|
| Actor | administrador |
| Requerimiento  base  | RQ-09 |
| Precondiciones  |El Cliente debe estar registrado en el sistema |
| Postcondiciones |Los datos del cliente se muestran actualizados |
| Mockup| ![editarcliente](https://github.com/user-attachments/assets/eb98ef1a-e1f8-455b-a1ef-8ffd26af9bb0) |

## Flujo 

| Actor | Sistema|
| -----| ---- |
|1.Seleccionar el cliente que se va a editar |  |
|2.Dar clic en el botón Editar Cliente |3.Muestra los datos actuales del Cliente|
|4.Modificar los datos del Cliente||
|5.Dar clic en el botón **Editar Cliente**|6.Actualiza la base de datos, con los nuevos datos|
||7.Confirmar con un mensaje **el Cliente ha sido actualizado**|
