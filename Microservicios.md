Es un enfoque moderno del software mediante el cual el código de la aplicación se entrega en piezas pequeñas, manejables e independientes de las otras. **Debe resolver una tarea atómica del negocio**.

# Creando nuestro primer Microservicio

En esta parte creamos una API bien básica en donde podremos operar con clientes. Por tal motivo definiremos una entidad llamada Customer con un identificador, nombre y teléfono; y que nos permita realizar una operación de crear y otra de consultarlos para ver como opera un microservicio. 

Hay varias formas de iniciar un proyecto con Spring Boot. En este caso usaremos la interfaz de inicialización web publicada en [Spring Initializr](http://start.spring.io) con la siguiente del proyecto:

| Atributo | Valor |
|--|--|
| **Project** | Maven |
| **Language** | Java |
| **Spring Boot** | 2.6.7 (o la última estable) |
| **GroupId** | uy.lstabile.paymentchain |
| **ArtifactId** | customer-api |
| **Packaging** | jar |
| **Package** | uy.lstabile.paymentchain.customer-api |
| **Java version | 18 |


Agregamos en este caso las siguientes _Starters_, los cuales no son más que una preconfiguración de un archivo pom.xml (pues elegimos como tipo de proyecto maven) que nos facilita la manera de de poder inicializar un proyecto sin tener que hacer mucha configuración:

* Spring Web: Nos permite tener un servidor web con un Tomcat embebido de modo que nuestro servicio pueda inicializarse rápidamente sin necesidad de tener que desplegarlo en otro servidor.
* Spring Data JPA: Nos permite poder trabajar con bases de datos.
* H2 Database: Nos permite tener una base de datos en memoria para poder realizar una pequeña prueba.

Cada una de las opciones las iremos viendo más adelante. Elegimos luego **Generate** y nos descargamos la base del proyecto con el archivo pom.xml de configuración. Ese archivo .zip lo descomprimimos y comenzamos a escribir nuestras clases en un IDE como VSC por ejemplo. 

Si analizamos el contenido del proyecto vemos que en el directorio `src/main/java` se encuentra la aplicación, los recursos se encuentran en `src/main/resources` y las pruebas se ubican en el directorio `src/test/java`. En este punto dtodavía no tenemos ningún recurso para las pruebas pero en caso de tenerlos irían en `src/test/resources`.

