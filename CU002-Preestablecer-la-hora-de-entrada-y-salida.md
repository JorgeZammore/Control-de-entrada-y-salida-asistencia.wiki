### Preestablecer la hora de entrada y salida
## Identificación 
| Campo | Información |
|-------|--------------------|
| Autor | Jorge Enrique Zambrano Moreno |
| Nombre | Preestablecer la hora de entrada y salida |
| Descripción | Se tendra preestablecida una hora de entrada y de salida, despues de a ver pasado esa hora de entrada el empleado se le genara un retraso, pero después de a ver pasado los 5 minutos se le genera una falla y quedaran registrados. | 
| Datos entrada | Nombres, apellidos, identificación, sueldo del empleado, hora de ingreso y salida, fecha de registro. |
| Datos salida | N/A |
| Actor | Eliana Julieth Acosta Lozano | 
| Requerimiento base | CU002 | 
| Precondiciones | Pide al usuario que digite los datos mostrados en pantalla. | 
| Postcondiciones | Guarda si se genera un retraso o una falla y los datos diligenciados. | 
| Mockup | ![Almacenar Datos (1)](https://user-images.githubusercontent.com/79289713/118176621-43c1cb00-b3f7-11eb-93dd-1e62f7ede9d1.png) | 
## Flujo
| Autor | Sistema |
|-------|--------------------|
| 1. Ingresar Nombres |  |
| 2. Ingresar Apellidos |  |
| 3. Ingresar Identificación |  |
| 4. Ingresar Sueldo Empleado |  |
| 5. Ingresar Fecha de Registro |  |
| 6. Ingresar Hora Ingreso |  |
| 7. Ingresar Hora Salida |  |
| 8. Dar clic en el botón "Registrar" | 9.Identificar que los campos no esten vacios |
|  | 10. Indentificar si es un retraso o falla. |
| 11. Se registro datos del empleado |  |
## Excepciones
| Caso | Solución |
|-------|--------------------|
| 10.Identificar que los campos no esten vacios  | |
|   | 10.1 No hay datos para mostrar |
|   | 10.2 Muestra un mensaje "_No se registraron todos los campos necesarios_" |