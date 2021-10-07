| Código| Nombre  | Prioridad |
|--------|----------|-----------|
|CU01| Crear Usuario | Alta |
|CU02| Modificar Usuario | Media |
|CU03| Eliminar Usuario | Media |
|CU04| Autenticar Usuario | Media |
|cu05| Crear o Modificar historia clínica | Alta |
|CU06| Acceder Historia Clínica | Alta |
|CU07| Acceder a Repositorio de Información | Media |






### Crear Usuario
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Andres Felipe Herreño Cárdenas - 04/40/2021 |
| Nombre | Crear Usuario |
| Descripción | Se debe autenticar un docente con un correo electrónico y una clave de mínimo 8 caracteres. Si se autentica lo redirige a la pantalla de opciones de docente, si no lo deja en la pantalla de autenticación y presenta mensaje en pantalla "Verifique correo y clave, intente de nuevo"  |
| Datos entrada| correo del docente, clave |
| Datos salida| N/A |
| Actor | docente|
| Requerimiento  base  | RQ02|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón registrar viaje. ![Demo (1)](https://user-images.githubusercontent.com/54365595/115477272-32770b80-a209-11eb-8186-ea46ac5a2655.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que las fechas sean mayores a hoy|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|









