# Construcción de una API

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

