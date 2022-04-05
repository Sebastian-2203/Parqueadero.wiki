### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Nombre | Salida del parqueadero |
| Descripción | Gestionar la salida del vehículo del parqueadero, solicitando la placa del vehiculo autorizando asi la salida  y aumentando un cupo en el parqueadero. |
| Datos entrada| identificación del conductor ,Fecha de ingreso al parqueadero, Hora de ingreso del vehículo y la placa del vehículo |
| Datos salida| Hora de salida del vehiculo del parqueadero |
| Actor | Usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Autor | Sebastian - 26/03/2022 |
| Mockup| ![Anotación 2022-04-05 115938](https://user-images.githubusercontent.com/63741025/161809603-4498b0eb-f733-4f70-8899-0891c0308087.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de ingreso no sea menor a hoy|
| | 5. Validar que la hora de ingreso no sea menor a la hora actual|
| | 6. Validar que la placa del vehículo no sea repetida|
| | 7. Generar el mensaje de registro del vehículo. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de ingresar los datos|
