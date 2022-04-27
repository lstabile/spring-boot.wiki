Es un enfoque moderno del software mediante el cual el código de la aplicación se entrega en piezas pequeñas, manejables e independientes de las otras. **Debe resolver una tarea atómica del negocio**.

# Creando nuestro primer Microservicio

En esta parte creamos una API bien básica en donde podremos operar con clientes. Por tal motivo definiremos una entidad llamada Customer con un identificador, nombre y teléfono. 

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
| **Java version | 11 (por ejemplo) |


Agregamos en este caso las siguientes lo cual no es más que una preconfiguración de un archivo pom.xml (pues elegimos como tipo de proyecto maven):
* Spring Web: _Build web, including RESTful, applications using Spring MVC. Uses Apache Tomcat as the default embedded container._
* Spring Data JPA: _Persist data in SQL stores with Java Persistence API using Spring Data and Hibernate._
* H2 Database: _Provides a fast in-memory database that supports JDBC API and R2DBC access._

Cada una de las opciones las iremos viendo más adelante. Elegimos luego **Generate** y nos descargamos la base del proyecto con el archivo pom.xml de configuración. Ese archivo .zip lo descomprimimos y comenzamos a escribir nuestras clases en un IDE como VSC por ejemplo. 

