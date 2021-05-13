### Limpiar campos GUI
## Identificación 
| Campo | Información |
|-------|--------------------|
| Autor | Jorge Enrique Zambrano Moreno |
| Nombre | Campo de texto|
| Descripción | Se tendra un campo de texto donde el empleado podra justificar su retraso o falla, no tiene que ser obligatorio. | 
| Datos entrada | Nombres, apellidos, identificación, sueldo del empleado, hora de ingreso y salida, fecha de registro. |
| Datos salida | N/A |
| Actor | Eliana Julieth Acosta Lozano | 
| Requerimiento base | CU004 | 
| Precondiciones | Pide al usuario que digite los datos mostrados en pantalla. | 
| Postcondiciones | Guarda si se genera un retraso o una falla y los datos diligenciados. | 
| Mockup | ![Almacenar Datos (2)](https://user-images.githubusercontent.com/79289713/118177874-e595e780-b3f8-11eb-98e1-a56cb98e8008.png) | 
## Flujo
| Autor | Sistema |
|-------|--------------------|
| 1. Ingresar Nombres |  |
| 2. Ingresar Apellidos |  |
| 3. Ingresar Identificación |  |
| 4. Ingresar Sueldo Empleado |  |
| 5. Ingresar Fecha de Registro |  |
| 6. Ingresar Hora Ingreso |  |
| 7. Ingresar el motivo de falla o retraso (NO ES OBLIGATORIO) |  |
| 8. Ingresar Hora Salida |  |
| 9. Dar clic en el botón "Registrar" | 10.Identificar que los campos no esten vacios |
|  | 11. Indentificar si es un retraso o falla. |
| 12. Se registro datos del empleado |  |
## Excepciones
| Caso | Solución |
|-------|--------------------|
| 10.Identificar que los campos no esten vacios  | |
|   | 10.1 No hay datos para mostrar |
|   | 10.2 Muestra un mensaje "_No se registraron todos los campos necesarios_" |