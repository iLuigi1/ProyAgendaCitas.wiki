| Código | Nombre | Prioridad | 
|------------------------|-------------------------------------|--------------------------------|
| CU01 | Asignación de Cita | Alta |


### Agendar una cita de Medicina General/Odontología
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Sergio Andrés Argalle - 03/04/2021 |
| Nombre | Asignación de cita |
| Descripción | Se solicitará la información personal del paciente necesaria para la asignación de la cita. Todos los campos deben estar diligenciados en su totalidad. Si todos los campos son llenados pasará a la ventana de disponibilidad de agenda, de no ser así presenta un mensaje en pantalla "Verifique todos los campos e intente de nuevo".  |
| Datos entrada| Información personal del usuario: "(número de documento (id), nombres completos, número teléfono de contacto, correo electrónico, fecha nacimiento)". |
| Datos salida| N/A |
| Actor | Funcionario de la entidad.|
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Llena los campos necesarios de la información del paciente |  |
| 2. Hacer click sobre botón "Guardar información"| 3. Validar que los campos no estén vacíos  |
| | 4. Validar que disponibilidad de agenda sean mayor a hoy|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|