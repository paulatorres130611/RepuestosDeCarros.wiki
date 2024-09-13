## Descripción


| Campo| Información|
| -----| ---- |
| Autor | @ptorres |
| Nombre |Crear Producto|
| Descripción | Permitir al usuario crear un nuevo producto en el inventario ingresando detalles como nombre, marca, línea, modelo, cilindraje, referencia, descripción, ubicación, stock y precio de venta.|
|Datos entrada| Los datos que voy agregarle al producto|
| Datos salida| mensaje (se ha registrado un producto)|
| Actor | Administrador |
| Requerimiento  base  | RQ-02|
| Precondiciones  | Tiene que haber una conexión con una base de datos, para guardar los datos del producto |
| Postcondiciones | N/A |
| Mockup|![Captura de pantalla 2024-09-12 160902](https://github.com/user-attachments/assets/b9fac145-5a10-453b-97d9-e97d0bbb8721)|

## Flujo 

| Actor | Sistema|
| -----| ---- |
|1.Dar clic en un botón que se llame crear producto |2.aparece una interfaz grafica los datos del producto  |
|3.ingresa los datos de los productos |  |
|4.dar clic en el botón guardar | 5.se almacena en la  base de datos |
||6.aparacera un mensaje en pantalla **se ha registrado un producto**|

## Excepciones

| Paso | Solución|
| -----| ---- |
|4.Error al guardar datos |Mostrar un mensaje de **Error al guardar datos** , y solicitar la corrección de los datos ingresados |

