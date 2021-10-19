| Código| Nombre  | Prioridad |
|--------|----------|-----------|
|CU01| Crear Usuario | Alta |
|CU02| Modificar Usuario | Media |
|CU03| Eliminar Usuario | Media |
|CU04| Autenticar Usuario | Media |
|cu05| Crear o Modificar historia clínica | Alta |
|CU06| Acceder Historia Clínica | Alta |
|CU07| Acceder a Repositorio de Información | Media |


![Demo (1)](https://user-images.githubusercontent.com/90292667/137958997-1f6a99bd-3480-473c-89f6-a61a7670a92e.png)

## Crear Usuario
### Identificación

| Campo| Información|
| -----| ---- |
| Autor | Andres Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Crear Usuario |
| Descripción | Se debe crear un usuario si es la primera vez que este ingresa donde se pedirán datos como  (Nombre, teléfono, edad, Dirección, correo, especialización) para ser almacenados y posteriormente validados para así tener privacidad en la información manejada por cada medico |
| Datos entrada| Crear un Usuario, Crear una Contraseña, teléfono, edad, dirección, correo, especialización |
| Datos salida| Un nuevo usuario y contraseña  creados exitosamente|
| Actor | Usuario/Medico|
| Requerimiento  base  | RQ02|
| Precondiciones  | No tener un usuario creado anteriormente|
| Postcondiciones | Mostrara un usuario creado exitosamente |
| Mockup| Se llega dando clic en crear usuario de la primera interfaz. ![Demo (1)](https://user-images.githubusercontent.com/90292667/137961902-7e37b792-a59a-4702-9de6-0ab752325825.png) |

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer clic sobre botón "Crear"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar el nombre del usuario para evitar repeticiones|
| | 5. Persistir la información, y devolver mensaje de usuario creado exitosamente|


### Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|



## Modificar Usuario
### Identificación
| Campo| Información|
| -----| ---- |
| Autor | Andres Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Modificar Usuario |
| Descripción | So podrá modificar un usuario que ya ha sido creado anteriormente, se podrán actualizar todos los datos y se podrá administrar información adicional si así se desea, al momento de la modificación ya se podrán observar los datos que fueron solicitados dentro de la creación del usuario en la primera instancia.|
| Datos entrada | Se necesitaran los datos o el usuario que quiere ser modificado |
| Datos salida| Datos del usuario actualizados |
| Actor | Usuario |
| Requerimiento  base  | RQ03|
| Precondiciones  | Tener un usuario creado anteriormente|
| Precondiciones  | Un usuario modificado |
| Mockup| Se llega dando clic en modificar usuario en la primera interfaz. ![Demo (1)](https://user-images.githubusercontent.com/90292667/137986828-2d46218c-c03d-4a2a-87b3-e08e70606452.png)

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los nuevos datos |  |
| 2. Hacer clic sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar el nombre del usuario para evitar repeticiones|
| |5. Modifica y almacena los datos|
| | 6. Persistir la información, y devolver mensaje de usuario creado exitosamente|

### Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos no se modificaron | 1.1. No modifica  |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|



