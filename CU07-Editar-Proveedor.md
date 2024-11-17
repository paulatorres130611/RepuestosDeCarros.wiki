## Descripción

| Campo| Información|
| -----| ---- |
| Autor | @ptorres|
| Nombre | Editar Proveedor |
| Descripción |Permitir la modificación de los datos de un proveedor únicamente (rut, nombre, dirección, teléfono y correo.) que se encuentren ya registrado.|
|Datos entrada| únicamente los datos que se pueden modificar |
| Datos salida| mensaje (Proveedor actualizado)|
| Actor | administrador |
| Requerimiento  base  | RQ-04 |
| Precondiciones  |El proveedor debe estar registrado en el sistema |
| Postcondiciones |Los datos de proveedor se muestran actualizados |
| Mockup| ![Editarproveedor](https://github.com/user-attachments/assets/699ce882-27a5-4735-9311-09b8154d7638)|

## Flujo 

| Actor | Sistema|
| -----| ---- |
|1.seleccionar el proveedor que se va a editar |  |
|2.dar clic en el botón Editar Proveedor |3.muestra los datos actuales del proveedor|
|4.modificar los datos del proveedor ||
|5.dar clic en el botón **Editar Proveedor**|6.Actualiza la base de datos, con los nuevos datos|
||7.Confirmar con un mensaje **el proveedor ha sido actualizado**|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 5.Error al actualizar datos |Mostrar mensaje **Error al actualizar, intenta de nuevo mas tarde** |

