# CU01 Ingreso al Sistema 

|Campo|Información|
|--------|--------------------|
|Autor| Michael Sierra y Paula Torres - 09/09/2024|
|Nombre|Ingreso al Sistema|
|Descripción|El sistema permitirá el ingreso al usuario siempre y cuando ingrese las credenciales correctas (Usuario y Contraseña), previamente creadas por el DBA|
|Datos entrada| Usuario y Contraseña |
|Datos salida|Mensaje (Aprobación o negación)|
|Actor|Cliente|
|Requerimiento base|RQ-01|
|Precondiciones| El usuario y contraseña deben estar previamente creados |
|Postcondiciones| NA|
|Mockup| ![mockup](https://github.com/user-attachments/assets/3f20b956-b0ef-4c5f-a5a0-cf93f9cdef11) |


# Flujo

|Actor|Sistema|
|----|----------------------------|
|1.El funcionario ingresa credenciales||
|2.El funcionario da clic en el botón Iniciar sesión|3. valida las credenciales|
||4. El sistema proporciona mensaje de **exitoso** o **rechazo**|

## Excepciones

| Paso | Solución|
| -----| ---- |
|2.Error al iniciar sesión | Mostrar un mensaje de **usuario** **o** **contraseña** **incorrectos** , y solicitar nuevamente usuario y contraseña. |
