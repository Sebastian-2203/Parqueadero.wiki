### Proyecto
## Parqueadero

| Campo| Información|
| -----| ---- |
| Nombre | Calcular el precio a pagar en el parqueadero. |
| Descripción | Calcular el precio que se debe pagar de acuerdo al tiempo transcurrido en el parqueadero, para que el usuario al poner la placa de su vehiculo ademas de los datos del tiempo tambien le arroje el precio que debe pagar en el momento de retirar el vehiculo. |
| Datos entrada| Placa del vehiculo |
| Datos salida| Precio a pagar por el tiempo en el parqueadero |
| Actor | Usuario |
| Requerimiento  base  | RQ01-RQ02|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Autor | Sebastian - 26/03/2022 |
| Mockup| ![Anotación 2022-04-05 115938](https://user-images.githubusercontent.com/63741025/161809603-4498b0eb-f733-4f70-8899-0891c0308087.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Salir"| 3. Validar que los datos no estén vacíos  |
| | 3. Calcular el valor a cancelar por el uso del parqueadero. |
| | 4. Generar el mensaje de registro del vehículo. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de ingresar los datos|
