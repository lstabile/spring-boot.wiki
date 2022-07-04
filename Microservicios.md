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
* Lombok: Biblioteca de anotaciones de Java que ayuda a reducir el código repetitivo.

Cada una de las opciones las iremos viendo más adelante. Elegimos luego **Generate** y nos descargamos la base del proyecto con el archivo pom.xml de configuración. Ese archivo .zip lo descomprimimos y comenzamos a escribir nuestras clases en un IDE como VSC por ejemplo. 

Si analizamos el contenido del proyecto vemos que en el directorio `src/main/java` se encuentra la aplicación, los recursos se encuentran en `src/main/resources` y las pruebas se ubican en el directorio `src/test/java`. En este punto dtodavía no tenemos ningún recurso para las pruebas pero en caso de tenerlos irían en `src/test/resources`.

Ejecutamos la aplicación con el comando `mvn spring-boot:run` como vemos a continuación.

```console
lulu:customer-api lstabile$ mvn spring-boot:run
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building customer-api 0.0.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] >>> spring-boot-maven-plugin:2.6.7:run (default-cli) > test-compile @ customer-api >>>
[INFO] 
[INFO] --- maven-resources-plugin:3.2.0:resources (default-resources) @ customer-api ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Using 'UTF-8' encoding to copy filtered properties files.
[INFO] Copying 1 resource
[INFO] Copying 0 resource
[INFO] 
[INFO] --- maven-compiler-plugin:3.8.1:compile (default-compile) @ customer-api ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] --- maven-resources-plugin:3.2.0:testResources (default-testResources) @ customer-api ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Using 'UTF-8' encoding to copy filtered properties files.
[INFO] skip non existing resourceDirectory /Users/lstabile/Projects/spring-boot/customer-api/src/test/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.8.1:testCompile (default-testCompile) @ customer-api ---
[INFO] Nothing to compile - all classes are up to date
[INFO] 
[INFO] <<< spring-boot-maven-plugin:2.6.7:run (default-cli) < test-compile @ customer-api <<<
[INFO] 
[INFO] --- spring-boot-maven-plugin:2.6.7:run (default-cli) @ customer-api ---
[INFO] Attaching agents: []

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v2.6.7)

2022-05-04 15:07:59.802  INFO 76746 --- [           main] u.l.p.c.CustomerApiApplication           : Starting CustomerApiApplication using Java 18.0.1.1 on lulu with PID 76746 (/Users/lstabile/Projects/spring-boot/customer-api/target/classes started by lstabile in /Users/lstabile/Projects/spring-boot/customer-api)
2022-05-04 15:07:59.813  INFO 76746 --- [           main] u.l.p.c.CustomerApiApplication           : No active profile set, falling back to 1 default profile: "default"
2022-05-04 15:08:02.276  INFO 76746 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFAULT mode.
2022-05-04 15:08:02.313  INFO 76746 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 7 ms. Found 0 JPA repository interfaces.
2022-05-04 15:08:03.599  INFO 76746 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2022-05-04 15:08:03.630  INFO 76746 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2022-05-04 15:08:03.631  INFO 76746 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.62]
2022-05-04 15:08:03.781  INFO 76746 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2022-05-04 15:08:03.781  INFO 76746 --- [           main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 3823 ms
2022-05-04 15:08:04.263  INFO 76746 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2022-05-04 15:08:04.558  INFO 76746 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed.
2022-05-04 15:08:04.722  INFO 76746 --- [           main] o.hibernate.jpa.internal.util.LogHelper  : HHH000204: Processing PersistenceUnitInfo [name: default]
2022-05-04 15:08:04.916  INFO 76746 --- [           main] org.hibernate.Version                    : HHH000412: Hibernate ORM core version 5.6.8.Final
2022-05-04 15:08:05.487  INFO 76746 --- [           main] o.hibernate.annotations.common.Version   : HCANN000001: Hibernate Commons Annotations {5.1.2.Final}
2022-05-04 15:08:05.789  INFO 76746 --- [           main] org.hibernate.dialect.Dialect            : HHH000400: Using dialect: org.hibernate.dialect.H2Dialect
2022-05-04 15:08:06.335  INFO 76746 --- [           main] o.h.e.t.j.p.i.JtaPlatformInitiator       : HHH000490: Using JtaPlatform implementation: [org.hibernate.engine.transaction.jta.platform.internal.NoJtaPlatform]
2022-05-04 15:08:06.378  INFO 76746 --- [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2022-05-04 15:08:06.453  WARN 76746 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning
2022-05-04 15:08:07.217  INFO 76746 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2022-05-04 15:08:07.230  INFO 76746 --- [           main] u.l.p.c.CustomerApiApplication           : Started CustomerApiApplication in 8.532 seconds (JVM running for 9.48)
```

Si exploramos el proyecto, dentro del directorio `src/main/java` tenemos la raíz de los packages _Java_. Yendo al package `uy.lstabile.paymentchain.customerapi` tenemos la clase `CustomerApiApplication` con un `main()` que básicamente tiene dos propósitos: configuración e iniciar la aplicación. Es la clase central de configuración de Spring. Aunque Spring Boot auto-configuration elimina la necesidad de tener mucha configuración, necesitamos al menos una pequeña porción de configuración justamente para habilitar la auto-configuración. En la clase a continuación observamos que hay una única línea de configuración en el código.

```java
package uy.lstabile.paymentchain.customerapi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class CustomerApiApplication {
	public static void main(String[] args) {
		SpringApplication.run(CustomerApiApplication.class, args);
	}
}
```

En el código `@SpringBootApplication` habilita el escaneo de componentes y la auto-configuración y la línea dentro del main `SpringApplication.run(CustomerApiApplication.class, args)` inicia la aplicación. En realidad `@SpringBootApplication` combina otras tres anotaciones:

* `@Configuration` de Spring designa a una clase como una clase de configuración (por medio de “Spring’s Java-based configuration”). Aunque con Spring Boot no escribimos mucha configuración, preferimos la configuración basada en Java sobre la basad en XML. 
* `@ComponentScan` de Spring que habilita en escaneo de componentes de modo que las clases de los controladores web y otros componentes que escribamos serán automáticamente descubiertos y registrados como beans en el contexto de la aplicación Spring. Más adelante veremos un controlador de Spring MVC que será anotado con `@Controller` d modo que el escaneo de componentes de Spring pueda encontrarlo.
* `@EnableAutoConfiguration` de Spring Boot es la anotación de Spring Boot que realiza la magia de Spring Boot auto-configuration. Esta línea nos evita tener que escribir páginas de configuración que serían necesarias si no existiera Spring Boot.

En versiones más viejas de Spring Boot era necesario agregar las 3 anotaciones. Desde la versión 1.2.0 `@SpringBootApplication` es todo lo que necesitamos. 

Como mencionamos, `CustomerApiApplication` es también una clase de arranque (bootstrap). hay muchas formas de correr la aplicación de Spring Boot, incluyendo la forma tradicional por medio de deployar un archivo WAR. Pero por ahora el `main()` nos permitirá correr la aplicación como un archivo JAR ejecutable desde la línea de comandos. Básicamente lo que hace es pasarle una referencia a la clase `CustomerApiApplication` a `SpringApplication.run()` junto con los argumentos de la línea de comandos para iniciar la aplicación.

En general nunca vamos a tener necesidad de modificar el archivo `CustomerApiApplication.java` Si la aplicación requiere configuración adicional a a la realizada por Spring Boot autoconfiguration, generalmente s mejor utilizar una clase de configuración separada con la anotación `@Configuration` la cual será levantada y utilizada por el escaneo de componentes. Aunque en caso excepcionales se podría agregar una pequeña configuración a la clase `CustomerApiApplication`.

## Probando la aplicación

El inicializador de Spring Boot también nos da un esqueleto de clase test para ayudarnos a comenzar con la escritura de las pruebas de la aplicación en la clase `CustomerApiApplicationTest`. 

```java
package uy.lstabile.paymentchain.customerapi;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class CustomerApiApplicationTests {

	@Test
	void contextLoads() {
	}

}
```

`@SpringBootTest` carga el contexto vía Spring Boot y `contextLoads()` prueba que el contexto carga correctamente. Si bien `contextLoads()` es un método vacío, es suficiente para verificar que el contexto de la aplicación carga sin ningún problema. Si la configuración definida en `CustomerApiApplication` está bien, la prueba pasará. En caso de que haya algún problema, la prueba fallará. Podemos ejecutar las pruebas corriendo desde la consola `mvn test`. 

## Configurando propiedades de la aplicación

El archivo `application.properties` dado por el inicilizador está inicialmente vacío. En realidad este archivo es completamente opcional de modo que podríamos borrarlo sin afecta a la aplicación. Más adelante veremos como agregar entradas al archivo. Por ahora por ejemplo podríamos cambiar el puerto a 8000 en lugar de 8080 en el que estará escuchando el Tomcat embebido

```properties
server.port=8000
```

Esto demuestra que el archivo es útil para configurar propiedades finas de Spring de forma automática. Pero también lo podemos usar para configurar propiedades usadas por el código de la aplicación. Es importante notar que en ningún lado explícitamente solicitamos a Spring Boot que cargue el archivo `application.properties` por nosotros. De hecho, si existe, el mismo será cargado y sus propiedades estarán disponibles para configurar tanto Spring como el código de la aplicación.

## Construcción de la API

A continuación vamos a agregar tres packages a nuestro proyecto. Uno para poner la entidad del modelo que llamamos `entities`, otro que va a ser la parte de acceso a datos que llamamos `repository`; y otro que es el controlador (que llamamos `controller`) que es quién va a tener la definición de la API. Nos quedan entonces agregados los siguientes packages:

* `uy.lstabile.paymentchain.customerapi.entities` 
* `uy.lstabile.paymentchain.customerapi.repository` 
* `uy.lstabile.paymentchain.customerapi.controller` 


### Definiendo el dominio

Dentro del directorio entities creamos una clase que llamamos `Customer`, que es la que representa al cliente con el siguiente contenido:

```java
package uy.lstabile.paymentchain.customerapi.entities;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

import lombok.Data;

@Entity
@Data
public class Customer {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private long id;
    private String name;
    private String phone;

    protected Customer() {}

    public Customer(String name, String phone) {
        this.name = name;
        this.phone = phone;
    }

    public String getName() {
        return name;
    }

    public String getPhone() {
        return phone;
    }

    public void setPhone(String phone) {
        this.phone = phone;
    }

    public void setName(String name) {
        this.name = name;
    }

    @Override
    public String toString() {
        return String.format(
            "Customer[id=%d, name='%s', phone='%s']",
            id, name, phone);
    }

}
```

Como podemos ver la clase `Customer` es una clase simple con un puñado de propiedades describiendo al cliente y los métodos necesarios para acceder a ellos. Esta anotado con `@Entity` designándola como una entidad de JPA. La propiedad de identificador es anotada con `@Id` y `@GeneratedValue` para indicar que este campo es la identidad de la entidad y que su valor será provisto de forma automática.

### Definiendo la interfaz repository

A continuación vamos a definir el repositorio a través del cual los objetos `Customer` serán persistidos en la base de datos. Las dependencias que debimos haber elegido en el inicilizador son `Spring Data JPA` y `H2 Database`. En la clase etiquetada con `@Entity` debemos definir un constructor por defecto que es necesario para JPA. Dado que no lo vamos a usar directamente le designamos la visibilidad `protected`. El otro constructor (`public Customer(String name, String phone)`) es el que usaremos para crear instancias de la clase `Customer` para almacenarlas en la base de datos.

Creamos entonces la entidad `CustomerRepository` dentro del package `uy.lstabile.paymentchain.customerapi.repository` que extiende de `JpaRepository`. El tipo de las entidades y el identificador, que es con el que va a trabajar (`Customer` and `Long`) son indicados en los parámetros genéricos de `JpaRepository`. Extendiendo de `JpaRepository`, `CustomerRepository` hereda 18 métodos que nos permiten trabajar con las operaciones de persistencia de `Customer`, como ser métodos para guardar, borrar y buscar. 

```java
package uy.lstabile.paymentchain.customerapi.repository;

import org.springframework.data.jpa.repository.JpaRepository
import uy.lstabile.paymentchain.customerapi.entities.Customer;

public interface CustomerRepository extends JpaRepository<Customer, Long> {
    List<Customer> findByName(String name);
}
```

Spring Data JPA nos permite definir métodos de consultas declarando la firma del método. Por ejemplo `findByName()`. En una aplicación Java típica esperamos escribir la clase que implementa la interfaz `CustomerRepository`. Sin embargo esto es lo que hace a Spring Data JPA tan poderoso. No necesitamos escribir la implementación de una interfaz repository. Spring crea una implementación cuando corremos la aplicación. 

### Definiendo el controlador

Ahora que tenemos el dominio de la aplicación definida y un repositorio para persistir objetos del dominio a la base de datos, solo resta escribir el controlador que atenderá las peticiones HTTP de la aplicación. Dentro del package `uy.lstabile.paymentchain.customerapi.controller` creamos una clase que llamamos CustomerController la cual anotamos con `@RestController` de modo que sea levantada por el escaneo de componentes y automáticamente registrada como un bean en el contexto de la aplicación. También la anotamos con `@RequestMapping` para mapear todos sus métodos a la URL base de `/customer`.

El controlador tiene los dos métodos:
* `list` maneja las solicitudes GET HTTP enviadas a _/customer_ trayendo la lista de clientes del repository que fue inyectado con `@Autowired`
* `save` maneja las solicitudes POST HTTP enviadas a _/customer_ vinculando los datos del body de la solicitud con el objeto Customer a guardar.

`@GetMapping` y `@PostMapping` son atajos de las anotaciones `@RequestMapping(method = RequestMethod.GET)` y `@RequestMapping(method = RequestMethod.GET)`. 

```java
package uy.lstabile.paymentchain.customerapi.repository;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import uy.lstabile.paymentchain.customerapi.entities.Customer;

@RestController
@RequestMapping("/customer")
public class CustomerController {
    
    @Autowired
    private CustomerRepository customerRepository;

    @GetMapping()
    public List<Customer> list() {
        return customerRepository.findAll();
    }

    @PostMapping
    public ResponseEntity<Customer> save(@RequestBody Customer input) {
        Customer customer = customerRepository.save(input);

        return ResponseEntity.ok(customer);
    }

}
```

### Documentando la API con Swagger 3 (Open API Specification)

OpenAPI Specification (antes Swagger Specification) es un formato de descripción para APIs REST. Un archivo OpenAPI nos permite describir toda nuestra API. Swagger es un conjunto de herramientas de código abierto construidas 


is an API description format for REST APIs. An OpenAPI file allows you to describe your entire API. Swagger es un conjunto de herramientas de open source creadas en torno a la especificación OpenAPI que puede ayudarlo a diseñar, crear, documentar y consumir APIs REST.

En los últimos años, Swagger se ha convertido en el estándar para definir o documentar APIs. Anteriormente conocido como Swagger Specification. Esto ha mejorado las especificaciones con respecto a los anteriores. La biblioteca `springdoc-openapi` implementa la especificación OpenAPI 3.0.0 y es la que usaremos a continuación. En el archivo pom agregamos la dependencia:

```xml
<!-- Swagger UI -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-ui</artifactId>
    <version>1.6.8</version>
</dependency>
```

Si ejecutamos el proyecto y vamos a la url [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html) veremos la interfaz swagger de la api. También si vamos a la url  [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs) la descripción de la OpenAPI estará disponible en formato json. 

Si quisiéramos cambiar el título y otras propiedades para swagger. Podemos hacerlo usando anotación `OpenAPIDefinition` en la clase del `main()` de Spring como vemos a continuación.

```java
package uy.lstabile.paymentchain.customerapi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import io.swagger.v3.oas.annotations.OpenAPIDefinition;
import io.swagger.v3.oas.annotations.info.Info;

@SpringBootApplication
@OpenAPIDefinition(info = @Info(title = "Customer API", version = "2.0", description = "Customer Information"))
public class CustomerApiApplication {
	public static void main(String[] args) {
		SpringApplication.run(CustomerApiApplication.class, args);
	}
}
```

Otra alternativa puede ser [Spring REST Docs](https://spring.io/projects/spring-restdocs#overview) que actualmente se encuentra en etapa de pruebas. 

### Ejecutando la aplicación

Para correr la aplicación ejecutamos el siguiente comando `mvn spring-boot:run`. Podemos acceder a la aplicación yendo a [http://localhost:8080](http://localhost:8080). 

### Pruebas de Integración 
 
La primera cosa que podemos hacer es escribir una prueba simple de sanidad que fallará si el contexto de la aplicación no puede levantar. El código de la clase `CustomerApiApplicationTests`, la cual está en el directorio `src\main\test` y package `uy.lstabile.paymentchain.customerapi`, que creó Spring Boot por nosotros hace precisamente eso.

```java
package uy.lstabile.paymentchain.customerapi;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class CustomerApiApplicationTests {

	@Test
	void contextLoads() {
	}

}
```

La anotación `@SpringBootTest` le indica a Spring Boot que busque por una clase de configuración (una con la anotación `@SpringBootApplication` por ejemplo) y que inicie el contexto de la aplicación Spring. Podemos correr esta prueba desde la consola ejecutando `mvn test`. Para estar seguros de que el contexto crea nuestro controlador podríamos inyectarlo y ejecutar el siguiente `Assert`.

```java
package uy.lstabile.paymentchain.customerapi;

import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import uy.lstabile.paymentchain.customerapi.controller.CustomerController;

@SpringBootTest
class CustomerApiApplicationTests {

    @Autowired
    private CustomerController customerController;

    @Test
    void contextLoads() {
        Assertions.assertThat(customerController).isNotNull();
    }

}
```

Spring interpreta la anotación `@Autowired` y el controlador es inyectado antes de que los métodos `@Test` ejecuten. Estamos usando `AssertJ` (que proveé `assertThat()` y otros métodos) para expresar los Asserts de las pruebas. 

Una característica muy interesante de Spring Test es que soporta que el contexto de la aplicación sea cacheada entre tests. En ese sentido si tenemos múltiples métodos en el mismo caso de prueba o múltiples casos de prueba que usan la misma configuración, se incurre solo el costo de iniciar la aplicación una única vez. Se puede controlar el uso de la aplicación usando la anotación `@DirtiesContext`. 

Es importante tener chequeos de sanidad pero deberíamos también escribir pruebas que aseguren (confirmen) el comportamiento de la aplicación. Para hacer esto podríamos levantar la aplicación, que comience a escuchar por conexiones y entonces enviarle solicitudes HTTP y verificar la respuestas como vemos en el ejemplo de abajo. 

```java
package uy.lstabile.paymentchain.customerapi;

import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.context.SpringBootTest.WebEnvironment;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.boot.web.server.LocalServerPort;

@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class CustomerApiApplicationTests {

    @LocalServerPort
    private int port;

    @Autowired
    private TestRestTemplate restTemplate;

	@Test
    void contextLoads() {
        Assertions.assertThat(restTemplate.getForObject("http://localhost:" + port + "/customer/",
                String.class)).contains("[]");
    }
}
```
Notar el uso de `webEnvironment=RANDOM_PORT` para iniciar el servidor en un puerto aleatorio (útil para evitar conflictos en entornos de testing) y la inyección del puerto a través de `@LocalServerPort`. Notar también que Spring Boot también proveé automáticamente la clase `TestRestTemplate`. Todo lo que tenemos que hacer es inyectarlo por medio de `@Autowired`. 


Otro enfoque útil es sin iniciar el servidor, probar solo la capa debajo del mismo, donde Spring maneja las solicitudes HTTP entrantes y se la pasa a nuestro controlador. De esta forma, se invocará el código código exactamente de la misma manera que se hace si estuviera procesando una solicitud HTTP real, pero sin el costo de iniciar el servidor. Para hacer eso usamos `MockMvc` de Spring, el cual solicitamos que sea inyectado por medio de la anotación `@AutoConfigureMockMvc`. En el ejemplo de abajo mostramos como usarlo.

```java
package uy.lstabile.paymentchain.customerapi;

import org.hamcrest.Matchers;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@SpringBootTest()
@AutoConfigureMockMvc
class CustomerApiApplicationTests {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void contextLoads() throws Exception {
        mockMvc.perform(
                get("/customer/"))
                .andDo(print())
                .andExpect(status().isOk())
                .andExpect(content()
                        .string(Matchers.containsString("[]")));
    }
}
```

En esta prueba, el contexto completo de la aplicación Spring es iniciado pero sin el servidor. Podemos incluso reducir las pruebas a únicamente la capa web usando `@WebMvcTest`, en lugar de `@AutoConfigureMockMvc` y `@SpringBootTest`. El chequeo del test sería exactamente igual que al de arriba solo que en este test solo instanciará la capa web antes de todo el contexto. En una aplicación con múltiples controladores podemos incluso solicitar solo que se inyecten instancias de un controlador por medio de por ejemplo `@WebMvcTest(CustomerController.class)` (donde `CustomerController.class` es la clase del controlador). El código a continuación muestra como probar este controlador.

```java
package uy.lstabile.paymentchain.customerapi;

import org.hamcrest.Matchers;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.test.web.servlet.MockMvc;

import uy.lstabile.paymentchain.customerapi.controller.CustomerController;
import uy.lstabile.paymentchain.customerapi.repository.CustomerRepository;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(CustomerController.class)
class CustomerApiApplicationTests {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private CustomerRepository customerRepository;

    @Test
    void contextLoads() throws Exception {
        mockMvc.perform(get("/customer/"))
                .andDo(print())
                .andExpect(status().isOk())
                .andExpect(content()
                        .string(Matchers.containsString("[]")));
    }
}
```

Usamos `@MockBean` para crear e inyectar un mock de la clase `CustomerRepository` (si no lo hacemos la aplicación no levantará y dará el error de abajo). De esta forma hemos desarrollado una aplicación y la hemos probado con `JUnit` y `Spring MockMvc`. Hemos además usado Spring Boot para aislar la capa web y cargar un contexto especial de la aplicación.

```bash
***************************
APPLICATION FAILED TO START
***************************

Description:

Field customerRepository in uy.lstabile.paymentchain.customerapi.controller.CustomerController required a bean of type 'uy.lstabile.paymentchain.customerapi.repository.CustomerRepository' that could not be found.

The injection point has the following annotations:
        - @org.springframework.beans.factory.annotation.Autowired(required=true)


Action:

Consider defining a bean of type 'uy.lstabile.paymentchain.customerapi.repository.CustomerRepository' in your configuration.
```

Las pruebas realizadas hasta ahora han sido de integración. En caso de realizar pruebas unitarias, una buena opción es usar **Mockito** con el fin de simular las clases de las que la clase objetivo (sometida bajo pruebas unitarias) depende. A continuación tenemos una breve explicación del uso de Mockito y luego un ejemplo de como integrarlo a nuestro proyecto.

### Pruebas Unitarias con Mockito

Mockito es un Framework que hace muy sencilla la creación de Mocks (objetos que simulan ser objetos reales) para las clases e interfaces con las cuales la clase a probar interactúa. Mockito proveé una API muy sencilla para la creación de Mocks y asignar su comportamiento. Permite especificar rápidamente el comportamiento esperado y verificar las interacciones con los Mocks. 

Mockito tiene esencialmente dos fases, una o ambas son ejecutadas como parte de las pruebas unitarias. 

* Stubbing
* Verificación

**Stubbing** es el proceso de especificar el comportamiento de nuestros Mocks. Es como le indicamos a Mockito lo que nosotros queremos que suceda cuando interactuemos con nuestro mocks. Stubbing nos permite crear las condiciones para que se den los escenarios posibles de nuestras pruebas. Nos permite tener control sobre las respuestas de los mocks, incluyendo por ejemplo poder forzarlo a que devuelva un valor específico o lanzar cierta excepción. En resumen, nos permite codificar diferentes comportamiento bajo diferentes condiciones. Stubbing nos permite controlar exactamente lo que los mocks harán. 

**Verificación** es el proceso en el que chequeamos las interacciones con nuestros mocks. Nos permite determinar como nuestros mocks son invocados, cuántas veces, y asegurarnos que los valores que esperamos sean pasados a los mocks. Verificación nos permite conocer exactamente que sucedió con los mocks.

Unir estas dos fases nos permite construir pruebas unitarias totalmente flexibles y potentes, codificar comportamientos complejos de los mocks y verificar las interacciones con una API muy sencilla. 

No obstante Mockito tiene algunas limitaciones que son: noo podemos hacer mock de una clase o método marcado como _final_, de métodos estáticos (_static_) ni de _equals()_ o _hashCode()_.

##### Un pequeño ejemplo de Stubbing

Imaginemos que tenemos una clase que habla con una API de un sensor de temperatura. Queremos invocar el método `double getDegreesC()` y devolver, basado en lo que devuelva el sensor, uno de los siguientes strings: “Hot”, “Mild”, “Cold”. Sería muy difícil tener pruebas unitarias que alteren la temperatura de una habitación para probar nuestra funcionalidad. Mockito en este contexto nos permite crear un mock (simulador) que sustituya la funcionalidad del del sensor. Podemos hacerlo escribiendo código como el que sigue en nuestras pruebas unitarias:

```java
when(sensor.getDegreesC()).thenReturn(15.0);
```

Lo cual le indica a Mockito que cuando el mock del sensor reciba una invocación a la función `getDegreesC()` debería retornar el valor `15.0`.

##### Un pequeño ejemplo de Verificación

Imaginemos que tenemos una clase la cual hace algunos cálculos y es responsable de notificar a un observador cuando finalice su cálculo. Necesitamos asegurarnos que el método `notify()` del observador es llamado una única vez como parte de la ejecución del método de cálculo. Podríamos sestear algún boleado en el observador y chequearlo desde las pruebas unitarias, pero eso implica alterar el código de producción; código que quizás ni siquiera tengamos. ¿Qué tal si el observador es un mock? Podríamos escribir el siguiente código:

```java
verify(observer).notify();
```

Lo cual le indica a Mockito que el método `notice()` debe ser invocado una única vez. En otro caso las pruebas unitarias fallarán.

Volviendo a nuestro proyecto podríamos realizar pruebas unitarias (previo a las de integración obviamente) del `CustomerController`, aislándolo del resto. En particular, aisándolo de la clase `CustomerRepository` lo cual va a ser un mock. Vamos a definir que la invocación a `CustomerRepository.findAll()` devuelva siempre un elemento. Para eso utilizamos `org.mockito.Mockito.when` tal como vimos en la parte de Stubbing.

```java
package uy.lstabile.paymentchain.customerapi;

import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.http.MediaType;

import uy.lstabile.paymentchain.customerapi.controller.CustomerController;
import uy.lstabile.paymentchain.customerapi.entities.Customer;
import uy.lstabile.paymentchain.customerapi.repository.CustomerRepository;

import static org.hamcrest.Matchers.*;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;

import java.util.Arrays;

@WebMvcTest(CustomerController.class)
class CustomerApiApplicationUnitTests {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private CustomerRepository customerRepository;

    private static Customer customer = null;

    @BeforeAll
    public static void init() {
        customer = new Customer("Luis", "098823864");
    }

    @Test
    void getACustomer() throws Exception {

        when(customerRepository.findAll()).thenReturn(
                Arrays.asList(customer));

        mockMvc.perform(get("/customer/"))
                .andDo(print())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$[0].id", is(0)))
                .andExpect(jsonPath("$[0].name").value("Luis"));
    }
}
```

## Afinando las respuestas de la API

Hasta ahora hemos manejado las respuestas de la API bastante a la ligera. Deberíamos asegurarnos que en todos los casos devuelva una respuesta adecuada. Por ejemplo, cuando se envía un HTTP POST al recurso `/customer` y se crea el `Customer` deberíamos retornar el código `201` en lugar de `200`. De esta manera vemos que el comportamiento de Spring por defecto no es el más deseado. Haciendo uso de la clase ResponseEntity podemos cambiar ese comportamiento permitiéndonos refinar las respuestas.

Extenderemos los métodos del controlador `CustomerController` de modo que queden disponibles los siguientes:

* `list` maneja las solicitudes GET HTTP enviadas a _/customer_ trayendo la lista de clientes del repositorio (`customerRepository`) que fue inyectado con `@Autowired`
* `get` maneja las solicitudes GET HTTP enviadas a _/customer/{id}_ devolviendo el `Customer` cuyo identificador es el indicado en la url.
* `save` maneja las solicitudes POST HTTP enviadas a _/customer_ vinculando los datos del body de la solicitud con el objeto `Customer` a guardar.
* `update` maneja las solicitudes PUT HTTP enviadas a _/customer/{id}_ modificando los datos asociados al `Customer` indicado en el cuerpo de la solicitud.
* `delete` maneja las solicitudes DELETE HTTP enviadas a _/customer/{id}_ eliminando al `Customer` cuyo identificador es el indicado en la url.

A continuación analizaremos uno a uno en detalle

### Listar `list()`

En el siguiente fragmento de código vemos la implementación del método `list` (de la clase `CustomerController`) el cual devuelve un objeto de la clase `ResponseEntity` la cual sirve de wrapper y nos permite, además de enviar la respuesta en el body, agregar el estado de la solicitud HTTP. 

```java
@GetMapping()
public ResponseEntity<List<Customer>> list() {
    List<Customer> customerList = customerRepository.findAll();

    return new ResponseEntity<List<Customer>>(customerList, HttpStatus.OK);
}
```

Una posible prueba a este servicio podría ser la que vemos a continuación, la cual está definida en la clase `CustomerControllerTest`. En la misma enviamos una solicitud HTTP de tipo POST al recurso `/customer` con un objeto de tipo `Customer` en el body, a los efectos de crear un instancia y luego traerla en el listado. Luego de crearla chequeamos que la misma efectivamente se haya creado con la invocación a `.andExpect(status().isCreated())`. Luego realizamos una solicitud HTTP de tipo GET al recurso `/customer` y debería devolver al menos una instancia la cual chequeamos con la sentencia `.andExpect(jsonPath("$[*].id").exists())`. En este caso indicamos que será una colección y que cualquier elemento (`*`) deberá tener el atributo `id`. También chequeamos que la solicitud haya devuelto `status().isOk()`.

```java
@Test
void getListTest() throws Exception {
    mockMvc.perform(
            post("/customer/")
                    .content(asJsonString(new Customer("name", "phone")))
                    .contentType(MediaType.APPLICATION_JSON)
                    .accept(MediaType.APPLICATION_JSON))
            .andDo(print())
            .andExpect(status().isCreated());

    mockMvc.perform(
            get("/customer/"))
        .andDo(print())
        .andExpect(status().isOk())
        .andExpect(jsonPath("$[*].id").exists());
}
```

Utilizamos en muchos casos la función auxiliar `asJsonString` cuya implementación es la que vemos a continuación. 

```java
private static String asJsonString(final Object obj) {
    try {
        return new ObjectMapper().writeValueAsString(obj);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```

### Obtener una instancia puntual por id (`get()`)

En el siguiente fragmento de código vemos la implementación del método `get` (de la clase `CustomerController`) el cual devuelve, al igual que antes un objeto de la clase `ResponseEntity`. Vemos que en la implementación, en caso de que el `Customer` con ese `id` exista, lo devuelve junto con `HttpStatus.OK` como status code.

```java
@GetMapping(value = "/{id}")
public ResponseEntity<Customer> get(@PathVariable("id") long id) throws CustomerNotFoundException {
    Customer customer = customerRepository.findById(id)
        .orElseThrow(() -> new CustomerNotFoundException(id));

    return new ResponseEntity<Customer>(customer, HttpStatus.OK);
}
```

Una posible prueba a este servicio podría ser la que vemos a continuación, definida en la clase `CustomerControllerTest`. Básicamente lo que hacemos en enviar una solicitud HTTP GET al recurso `/customer/1`. Chequeamos que en el json devuelto exista un atributo llamado `id` y que el mismo valga `1`. Además chequeamos que `status().isOk()`.

```java
@Test
public void getTest() throws Exception {

    mockMvc.perform(get("/customer/{id}", 1)
            .accept(MediaType.APPLICATION_JSON))
            .andDo(print())
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(1)
    );
}
```

También deberíamos chequear que efectivamente arroje la excepción en caso de que no encuentre una instancia con `id` indicado. La misma podría ser como vemos a continuación. Vamos a necesitar para este ejemplo agregar un `import` estático de `assertThatThrownBy` con `import static org.assertj.core.api.Assertions.assertThatThrownBy;`.

```java
public void getWithCustomerNotFoundExceptionTest() throws Exception {

    long id = 99;

    assertThatThrownBy(() -> mockMvc.perform(get("/customer/{id}", id)
            .accept(MediaType.APPLICATION_JSON))
            .andDo(print()))
            .hasCause(new CustomerNotFoundException(id));
```

### Guardar (`save()`)

En el siguiente fragmento de código vemos la implementación del método save (de la clase CustomerController) el cual devuelve, al igual que antes un objeto de la clase `ResponseEntity`. Vemos que en la implementación que cuando el objeto se almacena sin problemas devuelve además del mismo, el estado `HttpStatus.CREATED` (código `201`) como status code.

```java
@PostMapping
public ResponseEntity<Customer> save(@RequestBody Customer input) {
    Customer customer = customerRepository.save(input);

    return new ResponseEntity<Customer>(customer, HttpStatus.CREATED);
}
```

Una posible prueba podría ser la de abajo en donde almacenamos una instancia con la información enviada al constructor del `Customer`. Luego de enviado el HTTP POST request, aparte de imprimir el resultado chequeamos que haya devuelto el status code `status().isCreated()` (`201`) y que en el body de la respuesta tengamos un json con clave `id`.

```java
@Test
public void saveTest() throws Exception {

    mockMvc.perform(
            post("/customer/")
                    .content(asJsonString(new Customer("name", "phone")))
                    .contentType(MediaType.APPLICATION_JSON)
                    .accept(MediaType.APPLICATION_JSON))
            .andDo(print())
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").exists());
}
```

### Actualizar (`update()`)

En el siguiente fragmento de código vemos la implementación del método update (de la clase CustomerController) el cual devuelve, al igual que antes, un objeto de la clase `ResponseEntity` con el objeto, cuyo `id` se envió como parámetro, modificado. Por medio de `customerRepository.save(editedCustomer)` impactamos el cambio en la base de datos y luego lo devolvemos con status code `200`.

```java
@PutMapping(value = "/{id}")
public ResponseEntity<Customer> update(@PathVariable Long id, @RequestBody Customer input)
        throws CustomerNotFoundException {
    Customer editedCustomer = customerRepository.findById(id)
            .map(customer -> {
                customer.setName(input.getName());
                customer.setPhone(input.getPhone());

                return customer;
            })
            .orElseThrow(
                    () -> new CustomerNotFoundException(id));

    editedCustomer = customerRepository.save(editedCustomer);

    return new ResponseEntity<Customer>(editedCustomer, HttpStatus.OK);
}
```

Una posible prueba podría ser la de abajo en solicitamos la modificación del `Customer` con `id` igual `1`. En el mismos chequeamos que el objeto devuelto sea el mismo modificado pero no chequeamos que el mismo haya sido actualizado en la base de datos. A esta prueba podríamos combinarla con un request de tipo HTTP GET al recurso `/customer/1` a los efectos de chequear que efectivamente el mismo se modificó a nivel de base de datos.


```java
@Test
public void updateTest() throws Exception {

    Customer customer = new Customer("name2", "phone2");

    mockMvc.perform(
            put("/customer/{id}", 1)
                    .content(asJsonString(customer))
                    .contentType(MediaType.APPLICATION_JSON)
                    .accept(MediaType.APPLICATION_JSON))
            .andDo(print())
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.name").value(customer.getName()))
            .andExpect(jsonPath("$.phone").value(customer.getPhone()));
}
```

### Eliminar (`delete()`)

Finalmente en el fragmento de código de abajo tenemos a implementación del método delete (de la clase CustomerController) el cual devuelve, un objeto de la clase `ResponseEntity` sin contenido. Esto se hace así generalmente por convención cuando se envía una solicitud HTTP DELETE. El  `id` que se envía como parámetro es justamente la entidad que se quiere eliminar. El status code `noContent()` es una respuesta de `204`, la cual quiere decir que se procesó correctamente pero que no hay nada para devolver.

```java
@DeleteMapping("/{id}")
public ResponseEntity<Customer> deleteEmployee(@PathVariable Long id) {
    customerRepository.deleteById(id);

    return ResponseEntity.noContent().build();
}
```

Para este caso simplemente ejecutamos el request por medio de `mockMvc.perform(delete("/customer/{id}", 1)` y chequeamos que devuelva el status code `204`. Nuevamente podríamos agregar además una prueba cuando se envía un id que no existe; en cuyo caso devuelve la excepción `CustomerNotFoundException`. Lo agregamos más abajo.

```java
@Test
public void deleteTest() throws Exception {

    mockMvc.perform(delete("/customer/{id}", 1)
            .accept(MediaType.APPLICATION_JSON))
            .andDo(print())
            .andExpect(status().isNoContent());
}

@Test
public void deleteWithCustomerNotFoundExceptionTest() throws Exception {

    long id = 99;

    assertThatThrownBy(() -> mockMvc.perform(delete("/customer/{id}", 99)
            .accept(MediaType.APPLICATION_JSON))
            .andDo(print()))
            .hasCause(new CustomerNotFoundException(id));
}
```
## Probando la aplicación con `curl`

Para probar la aplicación podemos utilizar el maven que viene con Spring Initializr (`./mvnw`) ejecutando el siguiente comando. 

```console
lulu:customer-api lstabile$ ./mvnw clean spring-boot:run
```

En caso de tener Maven instalado podemos ejecutar:

```console
lulu:customer-api lstabile$ mvn clean spring-boot:run
```

Comenzamos por guardar un cliente y seguimos el ciclo de modo que en cada paso nos devuelva un resultado de valor. En todos los casos, al comando `curl` le agregamos la opción `-v` para que la salida sea `verbose`. Con la opción `-X` indicamos el método particular dado que por defecto es `GET`. Adicionalmente, cuando corresponda, con `-H` indicamos contenido del `header` y con `-d` los datos.

### Guardar

```console
lulu:customer-api lstabile$ curl -v -X POST localhost:8080/customer -H 'Content-type:application/json' -d '{"name": "Luis", "phone": "098823864"}'
* Rebuilt URL to: POST/
* Could not resolve host: POST
* Closing connection 0
curl: (6) Could not resolve host: POST
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#1)
> POST /customer HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> Content-type:application/json
> Content-Length: 38
> 
* upload completely sent off: 38 out of 38 bytes
< HTTP/1.1 201 
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Fri, 27 May 2022 17:29:23 GMT
< 
* Connection #1 to host localhost left intact
{"id":1,"name":"Luis","phone":"098823864"}
```

### Listar

```console
lulu:customer-api lstabile$ curl -v localhost:8080/customer/
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> GET /customer/ HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Fri, 27 May 2022 17:47:40 GMT
< 
* Connection #0 to host localhost left intact
[{"id":1,"name":"Luis","phone":"098823864"}]
```

### Obtener

```console
lulu:customer-api lstabile$ curl -v localhost:8080/customer/1
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> GET /customer/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Fri, 27 May 2022 18:11:38 GMT
< 
* Connection #0 to host localhost left intact
{"id":1,"name":"Luis","phone":"098823864"}
```

### Actualizar 

```console
lulu:customer-api lstabile$ curl -v -X PUT localhost:8080/customer/1 -H 'Content-type:application/json' -d '{"name": "Luis2", "phone": "098823864"}'
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> PUT /customer/3 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> Content-type:application/json
> Content-Length: 39
> 
* upload completely sent off: 39 out of 39 bytes
< HTTP/1.1 200 
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Mon, 30 May 2022 12:17:36 GMT
< 
* Connection #0 to host localhost left intact
{"id":1,"name":"Luis2","phone":"098823864"}
```

### Borrar

```console
lulu:customer-api lstabile$ curl -v -X DELETE localhost:8080/customer/1
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> DELETE /customer/3 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 204 
< Date: Mon, 30 May 2022 12:18:49 GMT
< 
* Connection #0 to host localhost left intact
```

## Manejando las Excepciones con `@ControllerAdvice`

Si probamos invocar `curl -v localhost:8080/customer/99` desde la consola veremos que el servidor devuelve `Internal Server Error` (`500`) lo cual no sería correcto pues el error se produjo a que estamos solicitando un recurso que no existe. Lo más adecuado en este caso sería que el servidor responda `Resource Not Found` (`404`). Para manejar las excepciones arrojadas por los métodos anotados con `@RequestMapping` (recordar que las anotaciones `@GetMapping()`, `@PostMapping()`, etcétera, son en realidad atajos de `@RequestMapping`) Spring lo resuelve por medio de una componente anotada con `@ControllerAdvice` la cual permite manejar las excepciones de forma centralizada. Así podremos devolver una respuesta HTTP acorde a lo solicitado. Podemos pensarlo como un interceptar de excepciones arrojados por los métodos anotados con `@RequestMapping` y similar.

Dentro del package `uy.lstabile.paymentchain.customerapi.exception` creamos la clase `ControllerAdvisor` con el siguiente contenido. 

```java
package uy.lstabile.paymentchain.customerapi.exception;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.ResponseStatus;

@ControllerAdvice
public class ControllerAdvisor {
    @ResponseBody
    @ExceptionHandler(CustomerNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    String customerNotFoundHandler(CustomerNotFoundException e) {
        return e.getMessage();
    }
}
```

* `@ResponseBody` indica que se transmite directamente `body` de la respuesta
* `@ExceptionHandler` configura el `advisor` para que solo responda si la excepción `CustomerNotFoundException` fue arrojada
* `@ResponseStatus` indica que envíe `HttpStatus.NOT_FOUND`, es decir `HTTP 404`
* El cuerpo del método `advice` (`customerNotFoundHandler`) genera el contenido. En este caso devuelve el mensaje de la excepción en el `body` de la respuesta

De esta forma si ejecutamos nuevamente `curl -v localhost:8080/customer/99` obtendremos `404 NOT FOUND`. Tener en cuenta que debemos modificar las pruebas que antes esperaban una excepción, ahora esperan `404` (`getWithCustomerNotFoundExceptionTest` y  `deleteWithCustomerNotFoundExceptionTest`). Quedarían como vemos a continuación:

```java
    @Test
    public void getWithCustomerNotFoundExceptionTest() throws Exception {

        long id = 99;

        mockMvc.perform(get("/customer/{id}", id)
                .accept(MediaType.APPLICATION_JSON))
                .andDo(print())
                .andExpect(status().isNotFound());
    }

    @Test
    public void deleteWithCustomerNotFoundExceptionTest() throws Exception {

        long id = 99;

        mockMvc.perform(delete("/customer/{id}", id)
                .accept(MediaType.APPLICATION_JSON))
                .andDo(print())
                .andExpect(status().isNotFound());
    }
```

A continuación mostramos el resultado de la invocación de `curl` lo cual devuelve un resultado mucho más prolijo que un `Internal Server Error`.

```console
lulu:customer-api lstabile$ curl -v localhost:8080/customer/99
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> GET /customer/99 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 404 
< Content-Type: text/plain;charset=UTF-8
< Content-Length: 26
< Date: Mon, 30 May 2022 19:57:15 GMT
< 
* Connection #0 to host localhost left intact
Could not find employee 99
```

## Esquema de direccionamiento

Hasta ahora tenemos un servicio web que maneja las solicitudes relacionadas con datos de clientes (`Customers`). Pero eso no es suficiente para hacer un servicio RESTful. Es decir:

* Tener bonitas URLs como /customer/3 no son REST
* Usar verbos HTTP como ser `POST`, `GET`, etcétera no es REST
* Tener todas las operaciones CRUD establecidas para los clientes tampoco es REST

De hecho, lo que hemos construido hasta ahora se describe mejor como RPC (Remote Procedure Call). Eso es porque no hay forma de saber cómo interactuar con este servicio. Si publicaste esto hoy, también tendrías que escribir un documento o alojar un portal de desarrolladores en algún lugar con todos los detalles.

Esta declaración de [Roy Fielding](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) puede dar una pista sobre la diferencia entre REST y RPC:

>_I am getting frustrated by the number of people calling any HTTP-based interface a REST API. Today’s example is the SocialSite REST API. That is RPC. It screams RPC. There is so much coupling on display that it should be given an X rating._
>
>_What needs to be done to make the REST architectural style clear on the notion that hypertext is a constraint? In other words, if the engine of application state (and hence the API) is not being driven by **hypertext**, then it cannot be RESTful and cannot be a REST API. Period. Is there some broken manual somewhere that needs to be fixed?_

** — Roy Fielding **
[https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven)

El efecto secundario de **NO** incluir hipermedia (relaciones entre elementos de cualquier tipo de medio como ser texto, imágenes, sonidos, animaciones, videos, etcétera) en nuestras representaciones es que los clientes **DEBEN** codificar URI para navegar por la API. Esto conduce a la misma naturaleza frágil que precedió al auge del e-commerce en la web. Esto es una clara una señal de que nuestras salidas JSON necesitan un poco de ayuda.

[Spring HATEOAS](https://spring.io/projects/spring-hateoas) ES un proyecto de Spring destinado a ayudarNOS a escribir resultados basados ​​en **hipermedia**. Para actualizar nuestro servicio a **RESTful**, agregamos la siguiente dependencia en el `pom.xml` del proyecto:

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

Esta dependencia nos dará las construcciones para definir un servicio **RESTful** y luego presentarlo en un formato aceptable para el consumo del cliente. Un ingrediente crítico para cualquier servicio RESTful es agregar enlaces a operaciones relevantes. Para hacer que nuestro controlador sea más RESTful, agreguemos enlaces como estos:

```java
@GetMapping("/employees/{id}")
EntityModel<Customer> get(@PathVariable Long id) {

  Customer customer = repository.findById(id) //
      .orElseThrow(() -> new CustomerNotFoundException(id));

  return EntityModel.of(customer, //
      linkTo(methodOn(CustomerController.class).get(id)).withSelfRel(),
      linkTo(methodOn(CustomerController.class).list()).withRel("customers"));
}
```

> Esta sección esta basada en Spring MVC  y usa el métodos estáticos de `WebMvcLinkBuilder` para construir los links. En caso de usar Spring WebFlux en el proyecto, debemos usar `WebFluxLinkBuilder`.

Esto es muy similar a lo que teníamos antes salvo los siguientes cambios:

* El tipo devuelto por el método ha cambiado de `Customer` a `EntityModel<Customer>`. `EntityModel<T>` es un contenedor genérico de Spring HATEOAS que incluye además de los datos una colección de links.
* `linkTo(methodOn(CustomerController.class).get(id)).withSelfRel()` solicita que Spring HATEOAS construya un link al método `get()` del CustomerController, y marcarlo como un [self](https://www.iana.org/assignments/link-relations/link-relations.xhtml) link.
* `linkTo(methodOn(CustomerController.class).list()).withRel("customers")` solicita a Spring HATEOAS que construya un link para la raíz, método `list()` del controlador, y lo llama "customer".

¿Qué queremos decir con "construir un enlace"? Uno de los tipos principales de Spring HATEOAS es el Link. Incluye una URI y una rel (relación). Los enlaces son los que potencian la web. Antes de la World Wide Web, otros sistemas de documentos representaban información o links, pero fue la vinculación de documentos con este tipo de metadatos de relación lo que unió y vinculó toda la web.

Roy Fielding (el creador de RESTful) fomenta la creación de API con las mismas técnicas que hicieron que la web fuera exitosa, y los enlaces son una de ellas. 

Considerando que en nuestro proyecto ya habíamos agregado `ResponseEntity` el método `get()` nos quedaría como vemos a continuación:

```java
@GetMapping(value = "/{id}")
public ResponseEntity<EntityModel<Customer>> get(@PathVariable("id") long id) throws CustomerNotFoundException {

    Customer customer = customerRepository.findById(id)
            .orElseThrow(() -> new CustomerNotFoundException(id));

    EntityModel<Customer> entityModel = EntityModel.of(customer, //
            linkTo(methodOn(CustomerController.class).get(id)).withSelfRel(),
            linkTo(methodOn(CustomerController.class).list()).withRel("customers"));

    return new ResponseEntity<EntityModel<Customer>>(entityModel, HttpStatus.OK);
}
```

Si reiniciamos la aplicación, agregamos un `Customer` y lo consultamos obtendremos en la respuesta los links antes declarados. De hecho para que se vea más lindo podemos usar el comando `json_pp` (json pretty print) junto con `curl` de la siguiente manera (segundo comando, el primero es solo para crear un `Customer`):

```console
lulu:customer-api lstabile$ curl -v -X POST localhost:8080/customer -H 'Content-type:application/json' -d '{"name": "Luis", "phone": "098823864"}'
Note: Unnecessary use of -X or --request, POST is already inferred.
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> POST /customer HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> Content-type:application/json
> Content-Length: 38
> 
* upload completely sent off: 38 out of 38 bytes
< HTTP/1.1 201 
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Thu, 02 Jun 2022 12:30:26 GMT
< 
* Connection #0 to host localhost left intact
{"id":1,"name":"Luis","phone":"098823864"}
lulu:customer-api lstabile$ curl -v localhost:8080/customer/1 | json_pp 
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> GET /customer/1 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 
< Content-Type: application/hal+json
< Transfer-Encoding: chunked
< Date: Thu, 02 Jun 2022 12:30:33 GMT
< 
{ [164 bytes data]
100   158    0   158    0     0    539      0 --:--:-- --:--:-- --:--:--   539
* Connection #0 to host localhost left intact
{
   "name" : "Luis",
   "id" : 1,
   "_links" : {
      "self" : {
         "href" : "http://localhost:8080/customer/1"
      },
      "customers" : {
         "href" : "http://localhost:8080/customer"
      }
   },
   "phone" : "098823864"
}
```

La salida de arriba muestra, no solo los elementos de datos que vimos anteriormente (id, name y phone), sino también una entrada _links que contiene dos URI, una con un link `self` (algo así como una declaración `this` en el código) junto con un enlace de regreso a la raíz que llamamos `customers` permitiéndole así a los consumidores navegar entre la API.

De la misma forma que hicimos para `get()`, podemos hacer la salida de `list()` más RESTful.

```java
@GetMapping()
public ResponseEntity<CollectionModel<EntityModel<Customer>>> list() {
    List<EntityModel<Customer>> customerList = customerRepository.findAll().stream()
            .map(customer -> {

                ResponseEntity<EntityModel<Customer>> selfLink = null;
                try {
                    selfLink = methodOn(CustomerController.class).get(customer.getId());
                } catch (CustomerNotFoundException e) {
                    e.printStackTrace();

                    selfLink = null;
                }

                EntityModel<Customer> entityModel = null;

                if (selfLink != null) {
                    entityModel = EntityModel.of(customer,
                            linkTo(selfLink).withSelfRel(),
                            linkTo(methodOn(CustomerController.class).list()).withRel("customers"));
                } else {
                    entityModel = EntityModel.of(customer,
                            linkTo(methodOn(CustomerController.class).list()).withRel("customers"));
                }

                return entityModel;
            }).collect(Collectors.toList());

    CollectionModel<EntityModel<Customer>> collectionModel = CollectionModel.of(customerList,
            linkTo(methodOn(CustomerController.class).list()).withSelfRel());

    return new ResponseEntity<CollectionModel<EntityModel<Customer>>>(collectionModel, HttpStatus.OK);
}
```

Notar que el `try` y `catch` en medio del método se debe a que `get()` devuelve la excepción `CustomerNotFoundException` y, como `list()` no devuelve excepciones hay que manejarla internamente. A continuación explicamos con mas detalle el resto del código. 

`CollectionModel<>` es otro contenedor de Spring HATEOAS. Su objetivo es encapsular colecciones de recursos y enlaces (en lugar de una sola entidad de recursos, como `EntityModel<>` visto antes). Dado que estamos hablando REST, encapsula colecciones de recursos de `Customer`. Es por eso que recorremos todos los clientes, pero luego transformarlos en una lista de objetos EntityModel<Customer>. 

Lo siguiente que vamos a hacer es ejecutar un `mvn clean install -Dmaven.test.skip=true` dado que sino van a fallar algunas pruebas que ya veremos como corregirlas. Luego, levantamos nuevamente la aplicación, creamos un `Customer` como antes (`curl -v -X POST localhost:8080/customer -H 'Content-type:application/json' -d '{"name": "Luis", "phone": "098823864"}'`) y hacemos un request HTTP GET al recurso raíz veremos que la salida se ve como a continuación:

```console
lulu:customer-api lstabile$ curl -v localhost:8080/customer/ | json_pp
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> GET /customer/ HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> 
< HTTP/1.1 200 
< Content-Type: application/hal+json
< Transfer-Encoding: chunked
< Date: Thu, 02 Jun 2022 17:45:34 GMT
< 
{ [257 bytes data]
100   251    0   251    0     0    933      0 --:--:-- --:--:-- --:--:--   936
* Connection #0 to host localhost left intact
{
   "_embedded" : {
      "customerList" : [
         {
            "_links" : {
               "customers" : {
                  "href" : "http://localhost:8080/customer"
               },
               "self" : {
                  "href" : "http://localhost:8080/customer/1"
               }
            },
            "id" : 1,
            "phone" : "098823864",
            "name" : "Luis"
         }
      ]
   },
   "_links" : {
      "self" : {
         "href" : "http://localhost:8080/customer"
      }
   }
}
```

La solicitud enviada devuelve la colección de los recursos de `Customer` la cual cuenta con un de nombre `self` que apunta a la url solicitada. La colección en sí aparece debajo de la sección `_embedded` (así es como [HAL](https://stateless.group/hal_specification.html) representa las colecciones). Vemos también que cada miembro individual de la colección tiene su información, así como enlaces relacionados.

¿Cuál es el punto de agregar todos estos enlaces? Hace posible la evolución de los servicios REST a lo largo del tiempo. Los enlaces existentes se pueden mantener mientras se pueden agregar nuevos enlaces en el futuro. Los clientes más nuevos pueden aprovechar los nuevos enlaces, mientras que los clientes heredados pueden mantenerse con los enlaces antiguos. Esto es especialmente útil si los servicios se reubican y se mueven. Mientras se mantenga la estructura del enlace, los clientes AÚN podrán encontrarlos e interactuar con ellos.

Volviendo a las pruebas de integración, en los casos de pruebas que se ejecutan a través de los métodos `CustomerControllerTests.getListTest()` y `CustomerControllerUnitTest.getAllCustomersTest()` debemos considerar el cambio de la estructura del `json` que devuelve `list()` por lo que lo modificamos como a continuación. 

```java
@Test
public void getListTest() throws Exception {
    mockMvc.perform(
            post("/customer/")
                    .content(asJsonString(new Customer("name", "phone")))
                    .contentType(MediaType.APPLICATION_JSON)
                    .accept(MediaType.APPLICATION_JSON))
            .andDo(print())
            .andExpect(status().isCreated());

    mockMvc.perform(
            get("/customer/"))
            .andDo(print())
            .andExpect(status().isOk())
            .andExpect(jsonPath("_embedded.customerList[0].id").exists());
}
``` 

```java
@Test
void getAllCustomersTest() throws Exception {

    when(customerRepository.findAll()).thenReturn(
            Arrays.asList(customer));

    mockMvc.perform(get("/customer/"))
            .andDo(print())
            .andExpect(status().isOk())
            .andExpect(jsonPath(
                    "_embedded.customerList[0].id", is(0)))
            .andExpect(jsonPath("_embedded.customerList[0].name").value("Luis"));
}
```

Podemos ejecutar las pruebas particulares ejecutando `./mvnw clean -Dtest=CustomerControllerTests#getListTest test` y `./mvnw clean -Dtest=CustomerControllerUnitTests#getAllCustomersTest test`.

### Simplificando la creación de links

En el código anterior es notoria la repetición en la creación de enlaces de un solo cliente. El código para proporcionar un enlace único a un cliente, así como para crear un enlace de "clientes" a la raíz, lo mostramos dos veces. 

Podríamos haber definido una función que convierta los objetos `Customer` en objetos `EntityModel<Customer>`. Si bien podríamos escribir fácilmente este método, es preferible utilizar la interfaz `RepresentationModelAssembler` de Spring HATEOAS que hará el trabajo nosotros.

```java
package uy.lstabile.paymentchain.customerapi.api.model;

import static org.springframework.hateoas.server.mvc.WebMvcLinkBuilder.*;

import org.springframework.hateoas.EntityModel;
import org.springframework.hateoas.server.RepresentationModelAssembler;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Component;

import uy.lstabile.paymentchain.customerapi.controller.CustomerController;
import uy.lstabile.paymentchain.customerapi.entities.Customer;
import uy.lstabile.paymentchain.customerapi.exception.CustomerNotFoundException;

import static org.springframework.hateoas.server.mvc.WebMvcLinkBuilder.methodOn;

@Component
public class CustomerModelAssembler implements RepresentationModelAssembler<Customer, EntityModel<Customer>> {

    @Override
    public EntityModel<Customer> toModel(Customer customer) {

        ResponseEntity<EntityModel<Customer>> selfLink = null;
        try {
            selfLink = methodOn(CustomerController.class).get(customer.getId());
        } catch (CustomerNotFoundException e) {
            e.printStackTrace();

            selfLink = null;
        }

        EntityModel<Customer> entityModel = null;

        if (selfLink != null) {
            entityModel = EntityModel.of(customer,
                    linkTo(selfLink).withSelfRel(),
                    linkTo(methodOn(CustomerController.class).list()).withRel("customers"));
        } else {
            entityModel = EntityModel.of(customer,
                    linkTo(methodOn(CustomerController.class).list()).withRel("customers"));
        }

        return entityModel;
    }
}
```

Esta interfaz tiene el método `toModel()` y see basa en convertir un objeto (`Customer`) en otro objeto basado el `EntityModel` (`EntityModel<Employee>`).

Podemos llevar todo el código escrito anteriormente a esta clase. Al aplicar la anotación `@Component` de Spring Framework, el `Assembler` se creará automáticamente cuando se inicie la aplicación. Para aprovechar este ensamblador (`Assembler`), solo tenemos que modificar el `CustomerController` para que la misma sea inyectado cuando se instancia la misma. Nos quedaría entonces como vemos a continuación:

```java
@RestController
@RequestMapping("/customer")
public class CustomerController {

    @Autowired
    private CustomerRepository repository;

    @Autowired
    private CustomerModelAssembler assembler;
...
```

De esta forma podemos usar el ensamblador desde el método `get()` de la siguiente manera:

```java
@GetMapping(value = "/{id}")
public ResponseEntity<EntityModel<Customer>> get(@PathVariable("id") long id) throws CustomerNotFoundException {

    Customer customer = repository.findById(id)
            .orElseThrow(() -> new CustomerNotFoundException(id));

    EntityModel<Customer> entityModel = assembler.toModel(customer);

    return new ResponseEntity<EntityModel<Customer>>(entityModel, HttpStatus.OK);
}
```

Este código es casi el mismo que antes a diferencia que en lugar de crear la instancia de `EntityModel<Employee>` acá mismo, se la delega al ensamblador.

Si aplicamos lo mismo al método `list()` nos queda como vemos a continuación: 

```java
@GetMapping()
public ResponseEntity<CollectionModel<EntityModel<Customer>>> list() {
    List<EntityModel<Customer>> customerList = repository.findAll().stream()
            .map(assembler::toModel).collect(Collectors.toList());

    CollectionModel<EntityModel<Customer>> collectionModel = CollectionModel.of(customerList,
            linkTo(methodOn(CustomerController.class).list()).withSelfRel());

    return new ResponseEntity<CollectionModel<EntityModel<Customer>>>(collectionModel, HttpStatus.OK);
}
```

El código es también casi el mismo, sin embargo, podemos reemplazar toda la lógica de creación de `EntityModel<Customer>` con `map(assembler::toModel)` gracias al **operador de referencia de métodos** (**::**) de Java 8, es muy fácil conectarlo y simplificar su controlador. `assembler::toModel` actúa como una referencia y lo que hacemos es pasarlo como una función lambda.

Hemos creado entonces un controlador Spring MVC REST que en realidad produce contenido hypermedia. Los clientes que no hablan HAL pueden ignorar los bits adicionales mientras consumen los datos puros. Los clientes que SI hablan HAL pueden navegar por su API habilitada.

Hemos visto que con una biblioteca adicional y unas pocas líneas de código, hemos agregado hipermedia a nuestra API. 

## Evolución de la API

REST es una colección de restricciones arquitectónicas que, cuando se adoptan, hacen que su aplicación sea mucho más resiliente. Un factor clave de resiliencia es que cuando realiza actualizaciones a sus servicios, sus clientes no sufren tiempos de inactividad. Hasta hace un tiempo las actualizaciones eran notorias por romper clientes. En otras palabras, una actualización del servidor requería una actualización del cliente. 

Los servicios web basados en SOAP y CORBA eran demasiado frágiles por lo que era muy difícil implementar un servidor que pudiera soportar tanto clientes antiguos como nuevos. Con prácticas basadas en REST, es mucho más fácil. Especialmente usando el Stack de Spring. A continuación vamos a ver distintas estrategias para versiones la API y permitir así tener clientes viejos y nuevos trabajando sobre la misma API. 

## Versionando la API

A continuación mencionamos algunas buenas prácticas o procedimientos recomendados para versionar APIs. El diseño de la URI (_Uniform Resource Identifiers_) es la parte más notoria y destacada de una API REST y por lo tanto un potencial compromiso a largo plazo con los usuarios de esa API. Cuanto mayor sea la vida útil de la aplicación, mayor será el compromiso con los usuarios de la API. Por otro lado, sabemos que es difícil prever todos los recursos y sus aspectos que se consumirían a través de la API. Por suerte, no es necesario diseñar toda la API que se utilizará durante toda la vida de la aplicación. Es suficiente definir correctamente todos los _endpoints_ de recursos y el esquema de direccionamiento de cada recurso.

Con el tiempo, es posible que se deban agregar nuevos recursos y nuevos atributos a cada recurso, pero el **método** que siguen los usuarios de la API para acceder a un recurso en particular no debería cambiar una vez que un esquema de direccionamiento se vuelve público. Este **método** se aplica a la semántica de verbos **HTTP** (p. ej., `PUT` siempre debe actualizar/reemplazar) y los códigos de estado **HTTP** que deben ser compatibles con versiones anteriores de la API.


https://nordicapis.com/everything-you-need-to-know-about-api-versioning/
https://stackoverflow.com/questions/389169/best-practices-for-api-versioning

**Pendiente**: Building links into your REST API https://spring.io/guides/tutorials/rest/

# Personalizando la configuración


