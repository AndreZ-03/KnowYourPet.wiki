| Código| Nombre  | Prioridad |
|--------|----------|-----------|
|CU01| Crear Usuario | Alta |
|CU02| Modificar Usuario | Media |
|CU03| Eliminar Usuario | Media |
|CU04| Autenticar Usuario | Alta|
|CU05| Crear  historia clínica | Alta |
|CU06| Modificar historia clínica | Media |
|CU07| Acceder Historia Clínica | Alta |
|CU08| Acceder a Repositorio de Información | Media |


![Demo (1)](https://user-images.githubusercontent.com/90292667/137958997-1f6a99bd-3480-473c-89f6-a61a7670a92e.png)

## Crear Usuario
### Identificación

| Campo| Información|
| -----| ---- |
| Autor | Andrés Felipe Herreño Cárdenas - 04/10/2021 |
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
| Autor | Andrés Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Modificar Usuario |
| Descripción | Se podrá modificar un usuario que ya ha sido creado anteriormente, se podrán actualizar todos los datos y se podrá administrar información adicional si así se desea, al momento de la modificación ya se podrán observar los datos que fueron solicitados dentro de la creación del usuario en la primera instancia.|
| Datos entrada | Se necesitaran los datos o el usuario que quiere ser modificado |
| Datos salida| Datos del usuario actualizados |
| Actor | Usuario |
| Requerimiento  base  | RQ03|
| Precondiciones  | Tener un usuario creado anteriormente|
| Postcondiciones  | Un usuario modificado |
| Mockup| Se llega dando clic en modificar usuario en la primera interfaz. ![Demo (1)](https://user-images.githubusercontent.com/90292667/137986828-2d46218c-c03d-4a2a-87b3-e08e70606452.png)

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los nuevos datos |  |
| 2. Hacer clic sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar el nombre del usuario para evitar repeticiones|
| |5. Modifica y almacena los datos|
| | 6. Persistir la información, y devolver mensaje de usuario modificado exitosamente|

### Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos no se modificaron | 1.1. No modifica  |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|

## Eliminar Usuario
### Identificación
| Campo| Información|
| -----| ---- |
| Autor | Andrés Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Eliminar Usuario |
| Descripción | Se podrá eliminar un usuario que ya este registrado dentro de la aplicación al eliminarlo todos su datos y registros se perderán por este motivo eliminar un usuario significaría toda la perdida de información, esto puede hacerse en la opción de modificar usuario dentro de la primera interfaz de autenticación de los usuarios, esta acción solo la podrá realizar el administrador|
| Datos entrada | Se necesitara acceder como administrador y tener un usuario que eliminar |
| Datos salida| Dato y usuario eliminados |
| Actor | Administrador |
| Requerimiento  base  | RQ03|
| Precondiciones  | Tener un usuario creado anteriormente|
| Postcondiciones  | Un usuario eliminado |
| Mockup| Se llega dando clic en modificar usuario en la primera interfaz. ![Demo (1)](https://user-images.githubusercontent.com/90292667/138369411-f92c7b9b-2733-4c47-8e99-365a982f6a3c.png)

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Accede como administrador |  |
| 2. Hacer clic sobre botón "Eliminar"| 3. Validar el usuario a eliminar  |
| | 4. eliminara usuario e información|
| |5. Persistir la información, y devolver mensaje de usuario eliminado exitosamente |

### Excepciones

| Paso | Solución|
| -----| ---- |
| 1. No exista un usuario a eliminar| 1.1. No Elimina  |


## Autenticar Usuario
### Identificación

| Campo| Información|
| -----| ---- |
| Autor | Andrés Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Autenticar Usuario|
| Descripción | Para ingresar a la aplicación y los repositorios de información se debe tener un usuario y este debe ser autenticado, esta será la primera interfaz con la que el usuario se encontrara el momento de iniciar la aplicación, la validación se realizara con un usuario creado anteriormente y una contraseña, así se ingresara a la aplicación |
| Datos entrada| Usuario y Contraseña|
| Datos salida| Usuario validado exitosamente, acceso a la aplicación |
| Actor | Usuario/Medico|
| Requerimiento  base  | RQ01|
| Precondiciones  | Se debe haber creado un usuario anteriormente|
| Postcondiciones | Usuario se Valido|
| Mockup| Esta será la primera interfaz de la aplicación. ![Demo (1)](https://user-images.githubusercontent.com/90292667/138400117-8992a43e-cb1e-478e-a454-6efba51bb1a5.png) |

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos del usuario |  |
| 2. Hacer clic sobre botón "Ingresar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar el usuario si ya esta registrado|
| | 5. Dara acceso a la aplicación. |

 


### Excepciones

| Paso | Solución|
| -----| ---- |
| 3. El usuario no esta creado | 3.1. No ingresa a la aplicación  |
|  | 3.2. Mensaje en pantalla "Usuario no existe"|
|  | 3.3. Solicitara de nuevo los datos|


## Crear Historia clínica
### Identificación

| Campo| Información|
| -----| ---- |
| Autor | Andrés Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Crear historia clínica|
| Descripción | Solo puede crear una historia clínica un usuario validado, se creara una historia clínica cada vez que se ingrese un nuevo paciente, solicitara datos definidos en el requisito R01 estos serán de importancia para almacenar la información de la mascota, se podrá crear una historia clínica por mascota y aquí se almacenaran los datos y observaciones que el medico veterinario considere. |
| Datos entrada| Datos de la mascota y observaciones de la consulta |
| Datos salida| Se creara de manera exitosa la historia clínica |
| Actor | Medico|
| Requerimiento  base  | RQ04|
| Precondiciones  | Ser un usuario autenticado |
| Postcondiciones | Se creo la historia clínica|
| Mockup| Se da el acceso al seleccionar la historia clínica ![Caso6](https://user-images.githubusercontent.com/90292667/138403503-57826da8-791d-4248-8805-39045b82a1ff.png)

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Clic en Modificar una historia clínica |  |
| 2. Diligenciar los datos necesarios para la creación de la historia clínica| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que no se repita una historia clínica|
| | 5. Almacenara la información|

### Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Datos vacíos en la historia clínica | 3.1. No crea la historia clínica |
|  | 3.2. Mensaje en pantalla "Diligencie todos los campos correctamente"|
|  | 3.3. Solicitara de nuevo los datos|


## Modificar Historia clínica
### Identificación

| Campo| Información|
| -----| ---- |
| Autor | Andrés Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Modificar historia clínica|
| Descripción | Se podrán modificar los datos dentro de cada historia clínica que ya se haya creado para dar mas información o corregir un error en los datos, igualmente se accederá directamente a las observaciones de el paciente.|
| Datos entrada| No se necesita |
| Datos salida| Se Modificara la historia clínica |
| Actor | Medico|
| Requerimiento  base  | RQ06|
| Precondiciones  | La historia clínica ya ha sido creada |
| Postcondiciones | Se modifico la historia clínica|
| Mockup| Se da el acceso al seleccionar modificar  la historia clínica. ![Caso 6](https://user-images.githubusercontent.com/90292667/138404754-aa35ae82-fc80-4df4-b3b0-4220468cbac7.png) |

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Clic en Modificar una historia clínica |  |
| 2. Modificar datos necesarios|  |
| 3. Clic en guardar| 4. Guardar datos actualizados|
| | 5. Almacenara la información|

### Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Datos iguales | 3.1. No modifica la historia clínica |


## Acceder historia clínica
### Identificación

| Campo| Información|
| -----| ---- |
| Autor | Andrés Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Acceder historia clínica|
| Descripción | Se podrá acceder a la información que haya sido almacenado anteriormente en la creación de la historia clínica donde se tomaran datos de las observaciones de cada paciente y podrá usarse para crear un repositorio de información(Notas) |
| Datos entrada| No se necesita |
| Datos salida| Acceso a la información de cada paciente|
| Actor | Medico|
| Requerimiento  base  | RQ06|
| Precondiciones  | La historia clínica ya ha sido creada y tenga observaciones correspondientes |
| Postcondiciones | Se visualizo la historia clínica|
| Mockup| Se da el acceso al seleccionar modificar  la historia clínica. ![Caso 6](https://user-images.githubusercontent.com/90292667/138404754-aa35ae82-fc80-4df4-b3b0-4220468cbac7.png) |

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Clic en Modificar una historia clínica | 2. Mostrar datos guardados |
| 3. Acceder a la información que se necesite|  |


### Excepciones

| Paso | Solución|
| -----| ---- |
| 3. No existe historia clínica| 3.1. No visualiza una historia clínica |


## Acceder a Repositorio de Información 
### Identificación

| Campo| Información|
| -----| ---- |
| Autor | Andrés Felipe Herreño Cárdenas - 04/10/2021 |
| Nombre | Acceder a Repositorio de Información |
| Descripción | Se crea un repositorio de información según estadísticas tomadas por el medico en cada tipo de revisión o análisis de cada historia clínica, al cual se podrá acceder desde la interfaz principal del usuario dando clic en el botón "Notas", también podrá escribir todos los reportes necesarios en la investigación |
| Datos entrada| Información de análisis medico|
| Datos salida| Repositorio de información|
| Actor | Medico|
| Requerimiento  base  | RQ06|
| Precondiciones  | La historia clínica ya ha sido creada y tenga observaciones correspondientes |
| Postcondiciones | Datos de conclusión medica|
| Mockup| Se da el acceso al seleccionar Notas en la interfaz de usuario. ![Caso 6](https://user-images.githubusercontent.com/90292667/138407333-e658e657-dc0c-4e07-9e09-60b97681cc0d.PNG) |

### Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Clic en Notas | 2. Mostrar datos guardados |
| 3. Colocar información nueva de análisis medico| 4. ayudara a calcular estadística sencilla |


### Excepciones

| Paso | Solución|
| -----| ---- |
| 3. No existe historia clínica| 3.1. no se obtiene informacion |

