### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Sebastian - 26/03/2022 |
| Nombre | Gestionar Parqueadero |
| Descripción | Gestionar el ingreso y salida de vehículos en un parqueadero teniendo en cuenta los 20 espacios disponibles del parqueadero y los datos necesarios para el ingreso del vehículo y la salida, como lo son: La placa del vehículo, la fecha de ingreso al parqueadero, la hora de ingreso del vehículo, la identificación del conductor.  |
| Datos entrada| identificación del conductor ,Fecha de ingreso al parqueadero, Hora de ingreso del vehículo y la placa del vehículo |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad del paciente|
| | 7. Generar el mensaje de creación de la cita. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|

