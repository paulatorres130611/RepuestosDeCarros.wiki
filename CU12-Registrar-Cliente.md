## Descripción

| Campo| Información|
| -----| ---- |
| Autor | Michael Sierra |
| Nombre |Registrar Cliente |
| Descripción |Permitir al usuario registrar un nuevo cliente con su RUT, nombre, teléfono, dirección, correo electrónico.|
| Datos entrada| Los datos que voy agregarle al proveedor|
| Datos salida| mensaje (Cliente registrado)|
| Actor | administrador |
| Requerimiento  base  | RQ-08 |
| Precondiciones  |Tiene que haber una conexión con una base de datos para guardar los datos del Cliente|
| Postcondiciones |El cliente aparece en la lista de proveedores registrados|
| Mockup| 
![ceacoin cliente](https://github.com/user-attachments/assets/1ab54c88-c13f-4c71-9730-db9180d459a1) |

## Flujo 

| Actor | Sistema|
| -----| ---- |
|1.Dar clic en el botón Registrar cliente|2. Mostrar la interfaz grafica de Registro del cliente |
|3.Ingresa los datos del Cliente | |
|4.Dar clic en el botón guardar |5.Se almacena en la  base de datos |
||6.Aparacera un mensaje en pantalla **se ha registrado un Cliente**|
