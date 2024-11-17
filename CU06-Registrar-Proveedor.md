## Descripción

| Campo| Información|
| -----| ---- |
| Autor | @ptorres|
| Nombre |Registrar Proveedor |
| Descripción |Permitir al usuario registrar un nuevo proveedor con su RUT, nombre, teléfono, dirección, correo electrónico y productos asociados.|
|Datos entrada| los datos que voy agregarle al proveedor|
| Datos salida| mensaje (Proveedor registrado)|
| Actor | administrador |
| Requerimiento  base  | RQ-04 |
| Precondiciones  |Tiene que haber una conexión con una base de datos para guardar los datos del proveedor|
| Postcondiciones |El proveedor aparece en la lista de proveedores registrados|
| Mockup| ![creacion de proveedor](https://github.com/user-attachments/assets/1f32aaef-85bd-4287-8243-6073d396ab13) |

## Flujo 

| Actor | Sistema|
| -----| ---- |
|1.dar clic en el botón Registrar Proveedor |2. mostrar la interfaz grafica de Registro de proveedores  |
|3.ingresa los datos del proveedor | |
|4.dar clic en el botón guardar |5.se almacena en la  base de datos |
||6.aparacera un mensaje en pantalla **se ha registrado un proveedor**|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 4.error el guardar los datos del proveedor ||Mostrar un mensaje de **Error al guardar datos** , y solicitar la corrección de los datos ingresados|

