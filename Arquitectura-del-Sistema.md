# **Detalles de la Arquitectura**
Se detallan los aspectos técnicos que comprenden el desarrollo de la Arquitectura (Framework utilizado, lenguaje de programación). También se detallan las clases que forman parte del trabajo. 

## Framework utilizado
Java Spring Boot (Spring Boot) es una herramienta que hace que el desarrollo de aplicaciones web y microservicios con Spring Framework sea más rápido y fácil a través de tres funcionalidades principales:

* Configuración automática
* Un enfoque obstinado de la configuración
* La capacidad de crear aplicaciones independientes

Estas características funcionan juntas para brindar una herramienta que permite configurar una aplicación basada en Spring con una configuración y preparación mínimas.

***

## Lenguaje de programación

Para el desarrollo de la aplicación se ha utilizado el lenguaje de programación Java en su versión JDK17. Pero, ¿Qué es Java?

Java es un lenguaje de programación ampliamente utilizado para codificar aplicaciones web. 
Es un lenguaje multiplataforma, orientado a objetos y centrado en la red que se puede utilizar como una plataforma en sí mismo. 
Es un lenguaje de programación rápido, seguro y confiable para codificarlo todo, desde aplicaciones móviles y software empresarial hasta aplicaciones de macrodatos y tecnologías del servidor.

***

## Clases del trabajo

En el desarrollo de software utilizando Spring Boot, las clases Entity, Controller, Interface y Service desempeñan roles específicos dentro de la arquitectura de la aplicación, especialmente en el contexto de la arquitectura de aplicaciones basadas en el patrón Modelo-Vista-Controlador (MVC) y la inversión de control (IoC) que Spring promueve.


### **Entity (Entidad):**

Las clases Entity representan los objetos que serán almacenados en la base de datos. Cada instancia de una entidad generalmente corresponde a una fila en una tabla de la base de datos. Estas clases por lo general están anotadas con **_@Entity_** para indicar que están mapeadas a tablas de la base de datos. Las propiedades de la entidad suelen ser mapeadas a columnas en la tabla


### **Controller (Controlador):**

Las clases Controller manejan las solicitudes HTTP y gestionan las respuestas en una aplicación web. Estas clases están anotadas con _@Controller_. Los métodos dentro de un controlador son anotados con **_@RequestMapping_** u otras anotaciones similares para vincular las URL a métodos específicos. 


### **Interface (Interfaz):**

Las interfaces definen métodos que especifican las operaciones que un servicio debe implementar. Luego, las clases concretas implementan estas interfaces y proporcionan la lógica real detrás de las operaciones.

### **Service (Servicio):**

Las clases Service contienen la lógica de negocio de una aplicación. Estas clases están anotadas con **_@Service_** para que Spring las gestione como componentes.
Los servicios encapsulan la lógica de negocio y se utilizan para realizar operaciones como la validación, el procesamiento de datos y la coordinación entre múltiples entidades o componentes. Suelen interactuar con las entidades y pueden realizar operaciones de lectura/escritura en la base de datos a través de repositorios u otras clases de acceso a datos.