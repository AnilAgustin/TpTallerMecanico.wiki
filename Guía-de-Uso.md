### Como trabajar con este repositorio

Para comenzar debe clonar el repositorio.

1. En GitHub.com, se debe navegar a la página principal del repositorio.

2. Encima de la lista de archivos, hacer clic en el botón de color verde "Código".

3. Copia la dirección URL del repositorio.

 * Para clonar el repositorio con HTTPS, en "HTTPS", hacer clic en los cuadrados superpuestos o simplemente copiar la URL con el Ratón.

4. Abrir Git Bash o utilizar la consola Bash en su IDE de preferencia.

5. Cambiar el directorio de trabajo actual a la ubicación en donde quieres clonar el directorio.

6. Escriba **git clone** en la consola Bash y pegue la dirección URL que ha copiado antes.

`git clone https://github.com/SU-NOMBRE/NOMBRE-REPOSITORIO`

Y listo, ya debería de tener el repositorio clonado. 

***

### Como ejecutar el código

Para comenzar con la ejecución del código, primero se deben modificar algunas variables acerca de nuestra información relacionada a la base de datos PostgreSQL. 

Dentro del entorno de desarrollo, dirigirse al archivo **_application.properties_** en la carpeta _Resources_ y modificar las siguientes líneas:

`spring.datasource.username=postgres`
`spring.datasource.password=pass`

En la primer línea debe cambiar "postgres" por su usuario administrador.
En la segunda línea debe cambiar "pass" por la contraseña que haya utilizado para su administrador. 

Modificadas las líneas, para ejecutar el código se debe dirigir a la carpeta **_TallerMecanico_**, y luego al archivo **_TallerMecanicoApplication_**. Correrlo. 

***
### Trabajo con imágenes

Como el sistema cuenta con el soporte para imágenes, se deberá crear una carpeta llamada "TPTaller" en el disco local C.

Luego dentro de la carpeta creada, se deberá crear otra carpeta llamada "Recursos" en donde se guardarán las imágenes subidas por los usuarios. 

La ruta que direccione a la carpeta Recursos debería verse de esta manera: _C:/TPTaller/Recursos_

***
### Archivo application.properties (Base de Datos)

El archivo se encuentra en la siguiente ruta:

![Captura de pantalla 2023-12-14 152658](https://github.com/AnilAgustin/TpTallerMecanico/assets/142526914/fb26eb6b-827a-4e81-872f-7276c30db6e5)

Dentro del mismo se debe configurar el usuario y contraseña correspondiente a la base de datos de la persona que este utilizando el programa. Concretamente se debe modificar **_spring.datasource.username_** (hace referencia al usuario) y **_spring.datasource.password_** (hace referencia a la contraseña). En este caso es la linea 3 y 4 del código.

![Captura de pantalla 2023-12-14 152915](https://github.com/AnilAgustin/TpTallerMecanico/assets/142526914/58ece411-97e8-4f3d-8806-dc971b3f4c70)

