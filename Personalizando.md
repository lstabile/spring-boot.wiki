Spring Boot nos permite sobreescribir la autoconfiguración que trae por defecto simplemente definiendo de forma explícita la configuración deseada. 

# Sobreescribiendo la autoconfiguración de Spring Boot

Si la autoconfiguración nos brinda lo que necesitamos, es la mejor opción dado que no tenemos que perder tiempo manteniendo código que en definitiva terminará haciendo lo mismo que hace por defecto. Esto no siempre sucede y un claro ejemplo es cuando hablamos de seguridad. Si bien Spring Boot proveé alguna configuración por defecto de seguridad, lo más probable es que quiéranos sobreescribirla para ajustarla a nuestras necesidades. Para ver como sobreescribir la autoconfiguración arrancaremos agregando Spring Security a nuestro proyecto. Luego de ver lo que obtenemos por defecto con la autoconfiguración sobreescribiremos la configuración se seguridad básica para ajustarla a nuestras necesidades. 

## Externalizando la configuración con properties

En cuestiones de seguridad por ejemplo es razonable que deseemos tener absoluto control de la configuración. Pero no tendría mucho sentido renunciar a la autoconfiguración solo para cambiar el puerto o el nivel de LOG. Por ejemplo si quisiéramos _setear_ la url de una base de datos sería razonable definirla como una _property_.

Los _beans_ que Spring Boot configura automáticamente ofrecen más de 300 propiedades para ajustar. Cuando necesitamos ajustar la configuración, podemos especificar estas propiedades a través de variables de entorno, propiedades del sistema Java, JNDI, argumentos de línea de comandos o archivos de properties.

Para comenzar con estas propiedades, tenemos un ejemplo muy sencillo y es el banner que Spring Boot emite de arte ascii cuando ejecuta la aplicación desde la línea de comandos. Si deseamos deshabilitar ese banner, podemos hacerlo configurando una propiedad llamada spring.main.show-banner en `false`.

```console
lulu:customer-api lstabile$ java -jar target/customer-api-0.0.1-SNAPSHOT.jar --spring.main.banner-mode=off
```

Otra forma es agregar al archivo `application.properties` la siguiente línea:

```properties
spring.main.banner-mode=off
```

También podemos crear un archivo application.yml con el siguiente contenido:

```yml
spring
  main
    banner-off: off
```

O si preferimos por medio de una variable de entorno de la siguiente forma (notar el uso de underscore en lugar de puntos y guiones es obligatorio para el nombre de las variables de entorno):

```console
lulu:customer-api lstabile$ export spring_main_banner_mode=off
```

En los últimos tres simplemente luego levantamos la aplicación con `java -jar target/customer-api-0.0.1-SNAPSHOT.jar`. En caso de estar seteado de más de una forma el orden de precedencia es el siguiente:

1. Argumentos en línea de comandos
2. Atributos JNDI de `java:comp/env`
3. Propiedades de la JVM
4. Variables de entorno del sistema operativo
5. Valores generados aleatoriamente para propiedades con el prefijo random.* (a las que se hace referencia al establecer otras propiedades, como `${random.long})
6. Archivo `application.properties` o `application.yml` fuera de la aplicación
7. Un archivo `application.properties` o `application.yml` empaquetado dentro de la aplicación
8. Fuentes de propiedades especificadas por `@PropertySource`
9. Propiedades predeterminadas

El orden de precedencia quiere decir que los que están más arriba sobreescriben a los de abajo. Por ejemplo cualquier valor seteado de alguna forma es reemplazado por los argumentos pasados por línea de comandos.

En cuanto a los archivos `application.properties` y `application.yml`, pueden residir en cualquiera de las cuatro ubicaciones:

1. Externamente, en un subdirectorio `/config` del directorio desde el que se ejecuta la aplicación
2. Externamente, en el directorio desde el que se ejecuta la aplicación
3. Internamente, en un paquete llamado "config"
4. Internamente, en la raíz del classpath

Una vez más, esta lista está en orden de precedencia. Es decir, un archivo `application.properties` en un subdirectorio /config anulará las mismas propiedades establecidas en un archivo `application.properties` en el classpath de la aplicación.

Además, si tenemos un `application.properties` y `application.yml` uno al lado del otro en el mismo nivel de prioridad, las propiedades en `application.yml` anularán las de `application.properties`.


### Configurar el servidor embebido

Cuando ejecutamos la aplicación Spring Boot desde línea de comandos, la misma levanta un servidor embebido (Tomcat por defecto) el cual escucha en el puerto 8080. Esto es adecuado por lo general pero se vuelve problemático en la medida que queramos tener varias aplicaciones Spring Boot ejecutando al mismo tiempo dado que se produciría una colisión de puertos. Si esta es la situación podemos establecer por medio de la property `server.port` el puerto donde escucha el servidor embebido de la siguiente manera (o cualquier equivalente como ser `application.properties`, `application.yml` o variable de entorno para que el cambio sea más "permanente").

```console
lulu:customer-api lstabile$ java -jar target/customer-api-0.0.1-SNAPSHOT.jar --server.port=8000
```

### Configurar logging

Por defecto Spring Boot configura logging via _Logback_([http://logback.qos.ch/](http://logback.qos.ch/)) para loguear en la consola a nivel _INFO_. Para controlar de forma completa la configuración de Logback podemos crear el archivo `logback.xml` en la raíz del classpath (generalmente se deja en `src/main/resources`). A continuación mostramos un ejemplo que podemos usar.

```xml
<configuration>
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>
        %d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n
      </pattern>
    </encoder>
  </appender>

  <logger name="root" level="INFO"/>

  <root level="INFO">
    <appender-ref ref="STDOUT" />
  </root>
</configuration>
```

Aparte del pattern que se usará para loguear, el resto es más o menos equivalente a la configuración que levantará la aplicación por defecto si no tuviéramos el archivo `logback.xml`. Pero editándolo podemos obtener el control absoluto del logging. Por detalles de lo que puede entrar en `logback.xml` debemos ir ala documentación publicada en [http://logback.qos.ch/](http://logback.qos.ch/). Aun así, los cambios más comunes que realizamos en una configuración de registro son cambiar los niveles de logging y quizás especificar un archivo donde se deben escribir los registros. Con las properties de configuración de Spring Boot, podemos realizar estos cambios sin tener que crear un archivo `logback.xml`.

Para establecer los niveles de logging, creamos properties que tengan el prefijo `logging.level` seguido del nombre del logger para el que deseamos establecer el nivel de logging. Por ejemplo, supongamos que deseamos establecer el nivel de registro `root` en `WARN`, pero loguear los logs de `Spring Security` en el nivel `DEBUG`. Para eso debemos ingresar las siguientes entradas en el archivo `application.yml`.

```yml
logging:
  level:
    root: WARN
    org:
      springframework:
        security: DEBUG
```

O podríamos unir el paquete de Spring Security en una única línea tal como vemos a continuación.

```yml
logging:
  level:
    root: WARN
    org.springframework.security: DEBUG
```

En caso de que quiéranos escribir el log en un archivo específico (suponiendo que se tienen los permisos necesarios en el directorio indicado) podemos hacer uso de las propiedades `logging.path` y `logging.file` de la siguiente forma.

```yml
logging:
  path: /var/logs/
  file: customerapi.log
  level:
    root: WARN
    org:
      springframework:
        security: DEBUG
```

Por defecto los archivos de logging rotarán una vez que alcancen los 10 MB de tamaño. Si aún necesitáramos el control total de la configuración y preferimos nombrar el archivo de configuración forma que no sea logback.xml, podemos especificar un nombre personalizado configurando la propiedad logging.config.

```yml
logging:
  config:
    classpath:logging-config.xml
```

Aunque normalmente no necesitamos cambiar el nombre del archivo de configuración, puede ser útil si deseamos utilizar dos configuraciones diferentes para diferentes perfiles de tiempo de ejecución.

### Configurar un datasource

Hasta ahora hemos desarrollado la aplicación utilizando una base de datos embebida H2. Para utilizar un manejado de base de datos simplemente configuramos la URL y las credenciales para su base de datos a través de `properties`. Por ejemplo, si utilizamos una base de datos Postgres, su archivo application.properties podría ser como el que vemos a continuación.

```properties
spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.datasource.url=jdbc:postgresql://192.168.99.101/customerapi
spring.datasource.username=dbuser
spring.datasource.password=dbpass
```

Va a ser necesario que agreguemos la siguiente dependencia al archivo `pom.xml`.

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

Por lo general no necesitamos especificar el controlador JDBC; Spring Boot puede averiguarlo a partir de la URL de la base de datos. Pero si surge algún problema podemos intentar establecer la propiedad spring.datasource.driver-class-name tal como vemos a continuación:

```properties
spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.datasource.url=jdbc:postgresql://192.168.99.101/customerapi
spring.datasource.username=dbuser
spring.datasource.password=dbpass
spring.datasource.driver-class-name=org.postgresql.Driver
```

En caso que no tengamos el manejador de bases de datos instalado y corriendo, en la en la siguiente sección mostramos como hacerlo con docker.  Es importante que exista la base de datos por lo que si no existe vamos al `psql` y ejecutamos `create database customerapi;`. Finalmente para levantar la aplicación hacemos como hasta ahora con `./mvnw spring-boot:run`.

```psql
dbuser=# create database customerapi;
CREATE DATABASE
dbuser=# \l
                               List of databases
    Name     | Owner  | Encoding |  Collate   |   Ctype    | Access privileges 
-------------+--------+----------+------------+------------+-------------------
 customerapi | dbuser | UTF8     | en_US.utf8 | en_US.utf8 | 
 dbuser      | dbuser | UTF8     | en_US.utf8 | en_US.utf8 | 
 postgres    | dbuser | UTF8     | en_US.utf8 | en_US.utf8 | 
 template0   | dbuser | UTF8     | en_US.utf8 | en_US.utf8 | =c/dbuser        +
             |        |          |            |            | dbuser=CTc/dbuser
 template1   | dbuser | UTF8     | en_US.utf8 | en_US.utf8 | =c/dbuser        +
             |        |          |            |            | dbuser=CTc/dbuser
(5 rows)
```


#### Levantar el manejador con docker

Previo a ejecutar la aplicación vamos a descargar la imagen de `docker`, crear un volumen nominado para el manejador y la contenerizamos con `docker run`. En caso de recibir desde consola el error `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?` ejecutamos lo siguiente:

```console
lulu:customer-api lstabile$ docker info
Client:
 Context:    default
 Debug Mode: false

Server:
ERROR: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
errors pretty printing info
lulu:customer-api lstabile$ docker-machine restart
```

Si no lo hemos hecho antes, es necesario vincular el cliente de Docker (Docker CLI) con Docker Engine utilizando Docker Machine. Lo hacemos con `eval $(docker-machine env)`. Solamente con docker-machine env podemos ver la configuración.

```console
lulu:customer-api lstabile$ docker-machine env
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.99.101:2376"
export DOCKER_CERT_PATH="/Users/lstabile/.docker/machine/machines/default"
export DOCKER_MACHINE_NAME="default"
# Run this command to configure your shell: 
# eval $(docker-machine env)
``` 

Podemos ejecutar `docker info` para verificar que el demonio de docker esté levantado y que el cliente esté apuntando a él. Retomamos lo mencionado anteriormente y vamos a descargar postgres, creamos el volumen nominado y levantamos el manejador.

```console
lulu:customer-api lstabile$ docker pull postgres
Using default tag: latest
latest: Pulling from library/postgres
b85a868b505f: Pull complete 
b53bada42f30: Pull complete 
303bde9620f5: Pull complete 
5c32c0c0a1b9: Pull complete 
302630a57c06: Pull complete 
ddfead4dfb39: Pull complete 
03d9917b9309: Pull complete 
4bb0d8ea11e0: Pull complete 
cb69a02914fd: Pull complete 
295e6398825d: Pull complete 
aadcad7a2f3d: Pull complete 
e69648da3f43: Pull complete 
4f430e112473: Pull complete 
Digest: sha256:4ba3b78788bb284687376b9c1e0565b245375ddee0fe14cef25e315b6bd88b1a
Status: Downloaded newer image for postgres:latest
docker.io/library/postgres:latest
lulu:customer-api lstabile$ docker volume create --name postgres_data
postgres_data
lulu:customer-api lstabile$ docker run -d -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  -e POSTGRES_USER=dbuser \
  -e POSTGRES_PASSWORD=dbpass \
  --name=postgres postgres
00135a74f24d0bc721b1132b89afa36f44847dcdd1be8f880115735fb514cc45
```

Con el comando `docker exec -it postgres "psql" "--username=dbuser" "--dbname=dbuser"` podemos acceder al contenedor de postgres y al cliente del manejador de base de datos. Con `\du` podemos ver todos los usuarios y con `\l` el listado de las bases de datos.

En este caso debemos tener en cuenta que la url de la base de datos debe ser la IP de docker que la obtenemos de la variable de entorno `DOCKER_HOST` por medio del comando `docker-machine env`. Por ejemplo si la misma vale `DOCKER_HOST="tcp://192.168.99.101:2376"` en el application.properties debemos agregar:

```properties
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.PostgreSQLDialect
spring.datasource.url=jdbc:postgresql://192.168.99.101/customerapi
spring.datasource.username=dbuser
spring.datasource.password=dbpass
```

Para que todo funcione debemos crear la base de datos `customerapi` con el comando `create database customerapi;`. Luego podemos conectarnos a esa base de datos con el comando `connect customerapi` (o `\c customerapi` de forma abreviada). Con `\dt` podemos ver las tablas de la base. En [Comandos útiles postgresql](https://github.com/lstabile/spring-boot/wiki/Personalizando#comandos-útiles-postgresql) tenemos varios comandos útiles que nos ayudarán para esta parte.

En caso de que usemos directamente la base de datos definida en el datasource para pruebas, si en las mismas referenciamos ciertos recursos por `id` (por ejemplo). En este caso, al ser los mismos autogenerados a nivel de base de datos van a ir cambiando. Podríamos capturar en cada `POST` el `id` creado encadenando en la invocación del `perform()` con `andReturn()` y almacenándolo en `MvcResult`. Luego construimos el objeto con `new ObjectMapper().readValue(json, Customer.class)` y obtener el `id` creado.

```java
MvcResult resultGet = mockMvc.perform(
    post("/customers/")
        .content(asJsonString(new Customer("name", "phone")))
        .contentType(MediaType.APPLICATION_JSON)
        .accept(MediaType.APPLICATION_JSON))
        .andDo(print())
        .andExpect(status().isCreated())
        .andReturn();

        String json = resultPost.getResponse().getContentAsString();

        Customer customer = new ObjectMapper().readValue(json, Customer.class);

        long id = customer.getId();
```

Otra forma puede ser anotar la clase de pruebas con `@AutoConfigureTestDatabase(replace = Replace.ANY)` para configurar una base de datos de "prueba" para usar, en lugar del origen de datos definido por la aplicación o la configurada automáticamente. De este modo siempre se inicia una base para pruebas y no es necesario hacer seguimiento de los `id` como arriba porque siempre se van a generar a partir de `1`. Esto es porque entre corridas la base de prueba se instancia como nuevas.

### Configurar con perfiles

Cuando las aplicaciones son desplegadas en distintos ambientes, generalmente hay ciertas particularidades en la configuración que van a diferir dependiendo del mismo ambiente. Por ejemplo los detalles de las conexiones a las bases de datos van a ser distintos en un ambiente de desarrollo que en el ambiente de producción. Considerando ésto, Spring Framework introduce soporte para la configuración basada en perfiles. Los perfiles son un tipo de configuración condicional en la que se usan o se ignoran diferentes beans o clases de configuración en función de qué perfiles están activos en tiempo de ejecución

Por ejemplo, supongamos que la configuración de seguridad para el ambiente de producción esta definida en una clase de configuración llamada `SecurityConfig`, pero para desarrollo es suficiente la configuración por defecto. Para estos casos podríamos anotar la clase `SecurityConfig` con `@Profile("prod")` tal como vemos a continuación:

```java
@Profile("prod")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    ...    
}
```

La anotación `@Profile` utilizada acá requiere que el perfil de `prod` este activo en tiempo de ejecución para que se aplique esta configuración. Si el perfil de `prod` no está activo, esta configuración se ignorará y, a falta de otra configuración de seguridad superior, se aplicará la configuración de seguridad configurada por defecto.

Los perfiles se pueden activar configurando la propiedad `spring.profiles.active` usando cualquiera de los medios disponibles para configurar cualquier otra propiedad de configuración. Por ejemplo, podría activar el perfil de `prod` ejecutando la aplicación en la línea de comandos de esta manera:

```console
lulu:customer-api lstabile$ java -jar target/customer-api-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

También podríamos usar cualquiera de las opciones vista hasta ahora como ser agregar la propiedad `spring.profiles.active` al archivo `application.yml` por mencionar alguna otra. 

Debido a que Spring Boot se configura automáticamente, sería muy inconveniente escribir una configuración explícita en una clase solo para que podamos tener un lugar donde colocar `@Profile`. Afortunadamente, Spring Boot admite perfiles para propiedades establecidas en `application.properties` y `application.yml`. Para demostrar las propiedades según cierto perfil, vamos a configurar los logs de forma diferente tanto en producción como en desarrollo. En producción, solo nos interesan las entradas a partir de `WARN` y en desarrollo nos interesa a partir de `DEBUG`. Todo lo que necesitamos es crear archivos de configuración separados para cada entorno. 

#### Configuración de perfiles en archivos properties

Si vamos a utilizar el archivo `application.properties` para expresar propiedades de configuración, podemos proporcionar propiedades específicas de cierto perfil creado archivos con el patrón `aplicación-{perfil}.properties`.

Para el escenario de logging que mencionamos arriba, la configuración de desarrollo estaría en un archivo denominado application-dev.properties y contendría propiedades para el logging detallado escrito en la consola.

```properties
logging.level.root=DEBUG
```

Para el de producción, `application-prod.properties` configuraríamos el registro para estar en el nivel `WARN` y para escribiríamos en un archivo de log.

```properties
logging.file.path=/var/logs/
logging.file.name=customerapi.log
logging.level.root=WARN
```

Mientras tanto, cualquier propiedad que no sea específica de ningún perfil o que sirva como predeterminada (en caso de que una configuración específica del perfil no especifique lo contrario) puede seguir expresándose en el archivo `application.properties`.

#### Configuración de múltiples perfiles en archivo yaml

Si utilizamos el archivo de configuración `application.yml` para las propiedades de configuración, podríamos seguir una convención de nomenclatura similar a la de los archivos de propiedades. Es decir, podemos crear archivos YAML cuyos nombres sigan un patrón de "aplicación-{perfil}.yml" y continuar colocando las propiedades sin perfil en el archivo `application.yml`.

Adicionalmente con YAML tenemos la opción de expresar las propiedades de configuración para todos los perfiles en un solo archivo `application.yml`. Por ejemplo, la configuración de logging que queremos la podemos declarar como vemos a continuación:

```yml
logging:
  level:
    root: INFO

---
spring.config.activate.on-profile: dev

logging:
  level:
    root: DEBUG

---
spring.config.activate.on-profile: prod

logging:
  file:
    path: /tmp/
    name: customerapi.log
  level:
    root: WARN
```

Como podemos ver, el archivo `application.yml` está dividido en tres secciones por un conjunto de guiones triples (---). La segunda y tercera sección especifican un valor para `spring.config.activate.on-profile`. Esta propiedad indica a qué perfil se aplican las propiedades de esa sección. 

Por otro lado, en la primera sección no especificamos un valor para `spring.config.activate.on-profile`, por lo que sus propiedades son comunes a todos los perfiles o son valores predeterminados si el perfil activo no tiene establecidas esas las propiedades.

## Seguridad en la aplicación

La autoconfiguración de Spring Boot hace que el manejo de la seguridad de la aplicación sea muy sencilla. Agregamos al archivo `pom.xml` de nuestro proyecto la siguiente dependencia:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>”
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Compilamos el proyecto y ya tenemos una aplicación web segura. Si vamos a la url [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html) veremos un formulario de autenticación. El usuario que debemos ingresar es `user`, la clave (que es aleatoria) se escribe en el log de la aplicación cuando la misma levanta. Por ejemplo:

```console
Using generated security password: e94b52b3-8ac3-48a8-84e5-fa274e12e894
```

En definitiva, simplemente agregando la dependencia de arriba obtenemos las siguientes features de seguridad:

* Todas las solicitudes HTTP (HTTP request) de la aplicación requieren autenticación
* No se requieren roles o autoridades (authorities) específicas
* La autenticación es solicitada con una página de inicio de sesión simple
* Solo hay un usuario y el nombre del mismo es _user_

Si bien es un buen comienzo, las necesidades de seguridad de la mayoría de las aplicaciones serán bastante diferentes de estas características de seguridad tan rudimentarias. Si queremos asegurar adecuadamente una aplicación deberemos configurar Spring Security para hacer lo siguiente:

* Proporcionar una página de inicio de sesión que esté diseñada para coincidir con el estilo del sitio web
* Proporcionar múltiples usuarios y habilitar una página de registro para que los nuevos clientes puedan registrarse
* Aplicar diferentes reglas de seguridad para diferentes URLs. La página de inicio y las páginas de registro no deberían requerir autenticación.

Para conseguir lo de arriba tendremos que escribir configuración explícita de modo que anule la que nos brinda por defecto. Comenzaremos configurando un repositorio de usuarios para poder tener más de uno.

### Configuración de almacenes de usuarios

Sobreescribir la configuración es simplemente escribirla como si la configuración por defecto no existiera. Spring permite configuración por medio de clases Java, archivos XML, basadas en Groovy, entre otras. 

Para comenzar, escribimos la clase de configuración que mostramos a continuación:

```java
package uy.lstabile.paymentchain.customerapi.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

}
```

Lo que hace la clase de configuración es declarar un bean `PasswordEncoder`, que usamos tanto al crear nuevos usuarios como al autenticar a los usuarios al iniciar sesión. Usaremos en este caso `BCryptPasswordEncoder`, uno de los codificadores de contraseña proporcionados por Spring Security. A continuación listamos los codificadores disponibles: 

* `BCryptPasswordEncoder` aplica codificación hash con bcrypt
* `Pbkdf2PasswordEncoder` aplica codificación hash con PBKDF2
* `SCryptPasswordEncoder` aplica codificación hash con Scrypt
* `StandardPasswordEncoder` aplica codificación hash con SHA-256
* `NoOpPasswordEncoder` no aplica codificación

Sin importar cual usemos (salvo `NoOpPasswordEncoder`) la clave en la base de datos nunca se decodifica. 

Además del codificador de contraseñas, completaremos la clase `SecurityConfig` con más beans para definir los detalles de seguridad para nuestra aplicación. Comenzaremos configurando un _user store_ con fines de autenticación para poder manejar más de un usuario. Para esto debemos declarar un bean `UserDetailsService. La interfaz de `UserDetailsService` es relativamente simple e incluye solo un método que debe implementarse tal como vemos a continuación:

```java
public interface UserDetailsService { 
    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```

El método `loadUserByUsername()` recibe un `username` que es utilizado para buscar un objeto de tipo `UserDetails`. En caso de no encontrarse para el `username` indicado, el tira una excepción de tipo `UsernameNotFoundException`. Spring Security ofrece varias implementaciones listas para usar de `UserDetailsService`, incluidas las siguientes:

* Almacen de usuarios (_user store_) por _JDBC_
* Almacen de usuarios por _LDAP_

O también podríamos crear nuestra propia implementación para satisfacer las necesidades de seguridad específicas cierta aplicación. A continuación veremos como hacerlo por _JDBC_ y _LDAP_. 

#### Configuración de _user store_ por medio de _JDBC_

Ya hemos visto como usar Spring Data JPA para la persistencia para todos los datos del sistema. Podríamos aprovechar este escenario para utilizar la autenticación por _JDBC_. De esta forma incluso podríamos aprovechar el repositorio Spring Data JPA que se usa para almacenar usuarios.

A continuación vamos a crear el objeto de dominio y la interfaz del repositorio que representa y conserva la información del usuario.

##### Definiendo el usuario en el dominio y su persistencia

Cuando los usuarios se registran en la aplicación, generalmente, aparte del usuario y contraseña, otros datos son requeridos como ser dirección, correo y teléfono de contacto. Esta información es utilizada para varios propósitos que puede incluir campañas de marketing. Para almacenar esta información crearemos una clase `User` en el dominio de la aplicación con el siguiente contenido.

```java
package uy.lstabile.paymentchain.customerapi.entities;

import java.util.Arrays;
import java.util.Collection;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;
import lombok.AccessLevel;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.RequiredArgsConstructor;

@Entity
@Data
@NoArgsConstructor(access = AccessLevel.PRIVATE, force = true)
@RequiredArgsConstructor
public class User implements UserDetails {

    private static final long serialVersionUID = 1L;

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;

    private final String username;
    private final String password;
    private final String email;
    private final String phoneNumber;
    private final String street;
    private final String city;
    private final String state;
    private final String zip;

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return Arrays.asList(new SimpleGrantedAuthority("ROLE_USER"));
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }

}
```

Lo primero que debemos notar es que además de definir conjunto de atributos del usuario, `User` implementa la interfaz `UserDetails` de Spring Security. Las implementaciones de `UserDetails` proporcionan información esencial del usuario para Spring Security como ser que autoridades se otorgan al usuario y si la cuenta del mismo está habilitada. El método `getAuthorities()` debería devolver una colección de autorizaciones otorgadas al usuario. Los diversos métodos `is*` devuelven un valor booleano para indicar si la cuenta del usuario está habilitada, bloqueada o vencida. Para la entidad `User`, el método `getAuthorities()` simplemente devolverá una colección que indica que todos los usuarios se les habrá otorgado la autoridad `ROLE_USER`. Y, al menos por ahora no necesitamos deshabilitar las cuentas de los usuarios, por lo que todos los métodos `is*` devolverán `true` para indicar que los usuarios están activos. 

Con la entidad `User` definida vamos a definir la interfaz del repositorio de la siguiente manera:

```java
package uy.lstabile.paymentchain.customerapi.repository;

import org.springframework.data.repository.CrudRepository;
import uy.lstabile.paymentchain.customerapi.entities.User;

public interface UserRepository extends CrudRepository<User, Long> {

    User findByUsername(String username);

}
```

Además de las operaciones CRUD proporcionadas al extender CrudRepository, en `UserRepository` definimos el método `findByUsername()` que usaremos en `UserDetailsService` para buscar un usuario por `username`.

Como vimos Spring Data JPA genera automáticamente la implementación de esta interfaz en tiempo de ejecución por lo que estamos listos para escribir un servicio `UserDetailsService` personalizado que use este repositorio.

Como vimos, la interfaz `UserDetailsService` define un único método `loadUserByUsername()`. Eso significa que es una interfaz funcional y por lo tanto la podemos implementar como una función lambda (también lo podríamos hacer por medio de una clase que implemente la interfaz). Debido a que todo lo que necesitamos es que nuestro `UserDetailsService` personalizado delegue en `UserRepository`, podemos declararlo simplemente como un bean usando el siguiente método de configuración.

```java
@Bean
public UserDetailsService userDetailsService(UserRepository userRepository) {
  return username -> {
    User user = userRepository.findByUsername(username);
    if (user != null) {
      return user;
    }
 
    throw new UsernameNotFoundException("User '" + username + "' not found");
  };
}
```

El método `userDetailsService()` recibe un `UserRepository` como parámetro y devuelve una función lambda que toma como parámetro `username` y lo usa para invocar a `findByUsername()` del `UserRepository`. El método `loadByUsername()` tiene una regla simple: **nunca debe devolver un valor ** `null`. Por lo que si la llamada a `findByUsername()` de `UserRepository` devuelve `null`, la función lambda generará una excepción `UsernameNotFoundException` (definida por Spring Security). En caso contrario, se devolverá el Usuario encontrado.

Ahora que tenemos el `UserDetailsService` personalizado que lee la información del usuario a través de un repositorio JPA, solo necesitamos hacer que que los usuarios ingresen a la base de datos. Debemos crear una página de registro para que los usuarios se registren en la aplicación.

En caso de usar manejador de base de datos Postgresql, no es posible definir una tabla `user` sin encerrarla entre comillas. En ese caso sesteamos la siguiente propiedad a true.

```yml
spring:
  jpa:
    properties:
      hibernate:
        globally_quoted_identifiers: true
```

Otra alternativa puede ser renombrar la tabla, agregándole comillas desde la definición del `@Entity` de la siguiente manera:

```java
@Table(name="\"user\"")
```

##### Registro de usuarios

Aunque Spring Security maneja muchos aspectos de seguridad, no está directamente involucrado en el proceso de registro de usuarios, por lo que dependerá un poco de Spring MVC para manejar esa tarea. La clase `RegistrationController` que definimos a continuación presenta y procesa formularios de registro.

```java
package uy.lstabile.paymentchain.customerapi.security;

import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import uy.lstabile.paymentchain.customerapi.repository.UserRepository;
import uy.lstabile.paymentchain.customerapi.security.model.RegistrationForm;

@Controller
@RequestMapping("/register")
public class RegistrationController {

    private UserRepository userRepository;
    private PasswordEncoder passwordEncoder;

    public RegistrationController(
            UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @GetMapping
    public String registerForm() {
        return "registration";
    }

    @PostMapping
    public String processRegistration(RegistrationForm form) {
        userRepository.save(form.toUser(passwordEncoder));
        return "redirect:/login";
    }

}
```

Como cualquier controlador Spring MVC, anotamos a `RegistrationController` con `@Controller` para designarlo como un controlador y marcarlo para el escaneo de componentes. También lo anotamos con `@RequestMapping` de modo que maneje las solicitudes a `/register`. La idea es que cuando llegue una solicitud `GET` para `/register` la misma será manejada por el método `registerForm()` que simplemente devolverá el nombre de la view de registro que será atendida por la siguiente plantilla de _Thymeleaf_.

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org">
  <head>
    <title>Customer API</title>
  </head>

  <body>
    <h1>Register</h1>  

    <form method="POST" th:action="@{/register}" id="registerForm">

        <label for="username">Username: </label>
        <input type="text" name="username"/><br/>

        <label for="password">Password: </label>
        <input type="password" name="password"/><br/>

        <label for="confirm">Confirm password: </label>
        <input type="password" name="confirm"/><br/>

        <label for="fullname">Email: </label>
        <input type="text" name="email"/><br/>

        <label for="fullname">Phone: </label>
        <input type="text" name="phone"/><br/>

        <label for="street">Street: </label>
        <input type="text" name="street"/><br/>

        <label for="city">City: </label>
        <input type="text" name="city"/><br/>

        <label for="state">State: </label>
        <input type="text" name="state"/><br/>

        <label for="zip">Zip: </label>
        <input type="text" name="zip"/><br/>

        <input type="submit" value="Register"/>
    </form>
  </body>
</html>
```

Cuando se envía el formulario, el método `processRegistration()` maneja la solicitud `POST`. Spring MVC vinculará los campos del formulario a un objeto `RegistrationForm` y los pasará al método `processRegistration()` para su procesamiento. `RegistrationForm` se define en la siguiente clase:

```java
package uy.lstabile.paymentchain.customerapi.security.model;

import org.springframework.security.crypto.password.PasswordEncoder;

import lombok.Data;
import uy.lstabile.paymentchain.customerapi.entities.User;

@Data
public class RegistrationForm {

    private String username;
    private String password;
    private String email;
    private String phone;
    private String street;
    private String city;
    private String state;
    private String zip;

    public User toUser(PasswordEncoder passwordEncoder) {
        return new User(
                username, passwordEncoder.encode(password),
                email, phone, street, city, state, zip);
    }

}
```

Como vemos `RegistrationForm` es una clase básica de _Lombok_ con un grupo de propiedades. El método `toUser()` usará esas propiedades para crear un nuevo objeto de tipo `User`, que es lo que guardará `processRegistration()`, usando el UserRepository inyectado.

Notar también que `RegistrationController` se inyecta con un `PasswordEncoder`. Este es exactamente el mismo bean `PasswordEncoder` que declaramos anteriormente. Al procesar el envío de un formulario, `RegistrationController` lo pasa al método `toUser()`, que lo usa para codificar la contraseña antes de guardarla en la base de datos. De esta manera, la contraseña enviada se escribe en forma codificada y el `UserDetailsService` podrá autenticarlo con esa contraseña codificada.

Tener en cuenta que para poder usar _Thymeleaf_ debemos agregar la siguiente dependencia en el archivo `pom.xml`.

```xml
<!-- Thymeleaf -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

A este punto solo nos queda un pequeño detalle. Por defecto, todas las solicitudes requieren autenticación; incluyendo las solicitudes de usuarios a registrarse por medio de la URL `/register`. A continuación veremos como interceptamos y aseguramos que los usuarios puedan registrarse y así solucionar esta situación del huevo y la gallina. 

##### Protección de las solicitudes web

Los requisitos de seguridad antes de realizar operaciones con `Customer`, pero la página de inicio de sesión y la página de registro deberían estar disponibles para usuarios no autenticados.

Para configurar estas reglas de seguridad, necesitaremos declarar un bean `SecurityFilterChain`. El siguiente método `@Bean` muestra una declaración del bean `SecurityFilterChain` mínima:

```java
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http.build();
    }
```

El método `filterChain()` recibe un objeto `HttpSecurity`, que se puede usar para configurar cómo manejar la seguridad a nivel web. Una vez que se establece la configuración de seguridad a través del objeto `HttpSecurity`, una llamada a `build()` crea un `SecurityFilterChain` que devolvemos desde el método bean. A continuación vemos algunas configuraciones que podemos hacer con `HttpSecurity`:

* Exigir que se cumplan ciertas condiciones de seguridad antes de permitir que se atienda una solicitud
* Configurar una página de inicio de sesión personalizada
* Permitir que los usuarios cierren sesión en la aplicación
* Configurar la protección contra falsificación de solicitudes entre sitios (cross-site request forgery protection que veremos más adelante)

Interceptar solicitudes para garantizar que el usuario tenga la autoridad adecuada es una de las cosas más comunes para configurar `HttpSecurity`. Debemos asegurar que las solicitudes a `/customers` estén disponibles solo para usuarios autenticados; las demás solicitudes debemos permitirlas para todos los usuarios. Con el siguiente bean logramos exactamente eso:

```java
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http.authorizeRequests()
                .antMatchers("/customers").hasRole("USER")
                .antMatchers("/", "/**").permitAll()
                .and()
                .build();
    }
```

La invocación a `AuthorizeRequests()` devuelve un objeto (`ExpressionUrlAuthorizationConfigurer.ExpressionInterceptUrlRegistry`) en el que podemos especificar rutas y patrones de URL, y los requisitos de seguridad para esas rutas. En este caso, especificamos las siguientes dos reglas de seguridad:

* Las solicitudes `/customers` deben ser para usuarios con una autoridad otorgada de `ROLE_USER`. No incluimos el prefijo `ROLE_` en los roles pasados a hasRole() dado que será incluido por defecto
* Todas las solicitudes serán permitidas a todos los usuarios 

El orden de estas reglas es importante. Las reglas de seguridad declaradas primero tienen prioridad sobre las declaradas más abajo. Si intercambiáramos el orden de esas dos reglas de seguridad, todas las solicitudes tendrían `permitAll()` aplicado por lo que la regla para solicitudes de `/customers` no tendría efecto.

Los métodos `hasRole()` y `permitAll()` son solo algunos de los métodos para declarar los requisitos de seguridad para las rutas. El listado completo de métodos los podemos encontrar en la tabla 5.1 del libro Spring in Action. 

También podemos usar el método `access()` para proporcionar una expresión `SpEL` para declarar reglas de seguridad más potentes. Spring Security amplía SpEL para incluir varios valores y funciones específicos de seguridad. Usando el método `access()` junto con las expresiones `hasRole()` y `permitAll`, podríamos reescribir la configuración de `SecurityFilterChain` de la siguiente manera: 

```java
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.antMatcher("/api/**")                                   
		.authorizeHttpRequests(authorize -> authorize
			.anyRequest().hasRole("USER")
		)
		.httpBasic(withDefaults());

        http.authorizeRequests().antMatchers("/", "/**").permitAll();

        return http.build();
    }
```

Por más información invitamos a revisar la tabla 5.2 del libro Spring In Action. 

##### Página de login personalizada

Una página de login personalizada es mucho mejor que la básica que viene por defecto. Para reemplazarla, primero debemos indicarle a Spring Security en qué ruta estará nuestro login personalizado. Esto lo podemos hacer llamando a `formLogin()` en el objeto `HttpSecurity`, como vemos a continuación.

```java
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.antMatcher("/api/**")
                .authorizeHttpRequests(authorize -> authorize
                        .anyRequest().hasRole("USER"))
                .httpBasic(withDefaults());

        http.authorizeRequests().antMatchers("/", "/**").permitAll();

        http.formLogin()
                .loginPage("/login");

        return http.build();
    }
```

Tener en cuenta que antes de invocar `formLogin()`, debemos conectar esta sección de configuración y la sección anterior con una invocación al método `and()`. El método `and()` significa que ha terminado con la configuración de autorización y estamos listos para aplicar alguna configuración HTTP adicional. Usaremos `and()` varias veces a medida que comencemos nuevas secciones de configuración.

La llamada a `loginPage()` designa la ruta donde estará la página login personalizada. Cuando Spring Security determine que el usuario no está autenticado lo redirigirá a esta ruta. Ahora debemos proporcionar un controlador que maneje las solicitudes en esa ruta. Dado que la página de inicio de sesión es bastante simple, necesitamos solamente una vista que declaramos por medio de un controlador en `WebConfig`. El siguiente método `addViewControllers()` configura el controlador de vista de la página de inicio de sesión junto con el controlador de vista que asigna "/" al controlador de inicio:

```java
@Override
public void addViewControllers(ViewControllerRegistry registry) {
  registry.addViewController("/").setViewName("home");
  registry.addViewController("/login");
}
```

Finalmente, definimos la vista de la página de inicio de sesión. Debido a que estamos utilizando Thymeleaf la plantilla de inicio de sesión queda como vemos a continuación:

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" 
      xmlns:th="http://www.thymeleaf.org">
  <head>
    <title>Customers API</title>
  </head>
 
  <body>
    <h1>Login</h1>
 
    <div th:if="${error}">
      Unable to login. Check your username and password.
    </div>
 
    <p>New here? Click
       <a th:href="@{/register}">here</a> to register.</p>
 
    <form method="POST" th:action="@{/login}" id="loginForm">
      <label for="username">Username: </label>
      <input type="text" name="username" id="username" /><br/>
 
      <label for="password">Password: </label>
      <input type="password" name="password" id="password" /><br/>
 
      <input type="submit" value="Login"/>
    </form>
  </body>
</html>
```

Algunas cosas clave a tener en cuenta sobre esta página de inicio de sesión son la ruta a la que se publica y los nombres de los campos de nombre de usuario y contraseña. Por defecto Spring Security espera solicitudes de inicio de sesión en `/login` y espera que los campos de nombre de usuario y contraseña se llamen `username` y `password`. De todos modos esto es configurable y lo podríamos personalizar de la siguiente forma donde se que Spring Security debe escuchar las solicitudes de `/authenticate` para manejar los inicio de sesión y los campos serían `user` y `pwd`.

```java
  http.formLogin()
      .loginPage("/login")
      .loginProcessingUrl("/authenticate")
      .usernameParameter("user")
      .passwordParameter("pwd")
```

Por defecto, un inicio de sesión exitoso llevará al usuario directamente a la página a la que estaba navegando cuando Spring Security determinó que necesitaba iniciar sesión. Si el usuario navegara directamente a la página de inicio de sesión, un inicio de sesión exitoso lo llevaría a la ruta raíz (por ejemplo, la página de inicio). Podríamos cambiar eso especificando una página de éxito predeterminada, como lo vemos a continuación:

```java
  http.formLogin()
      .loginPage("/login")
      .defaultSuccessUrl("/customers")
```

Podríamos opcionalmente forzar al usuario a una página después de iniciar sesión, incluso si estaba navegando a otra (antes de iniciar sesión), pasando `true` como segundo parámetro a `defaultSuccessUrl`. 

Iniciar sesión con nombre de usuario y contraseña es la forma más común de autenticarse en una aplicación web. Pero hay otras formas como veremos a continuación.

##### Autenticación por medio de terceros

La idea de la autenticación por medio de terceros es que en lugar de solicitarle a un usuario que ingrese sus credenciales en una página de inicio de sesión de un sitio web, se le solicita que lo haga en otro sitio web como Facebook.

Este tipo de autenticación se basa en _OAuth2_ u _OpenID Connect_ (_OIDC_). Aunque _OAuth2_ es una especificación de autorización, también se puede usar para realizar la autenticación a través de un sitio web de terceros. _OpenID Connect_ es otra especificación de seguridad que se basa en _OAuth2_ para formalizar la interacción que tiene lugar durante una autenticación de terceros.

Para usar este tipo de autenticación debemos agregar la dependencia del starter del cliente de OAuth2 de la siguiente manera:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

Debemos configurar a continuación los detalles sobre uno o más servidores _OAuth2_ u _OpenID Connect_ contra los que deseamos autenticarnos. Spring Security admite el inicio de sesión con Facebook, Google, GitHub y Okta pero podríamos configurar otros clientes especificando algunas propiedades adicionales.

Las propiedades que debemos configurar para que la aplicación actúe como un cliente _OAuth2/OpenID Connect_ son las siguientes:

```yml
spring:
  security:
    oauth2:
      client:
        registration:
          <nombre del proveedor>:
            clientId: <identificador del cliente>
            clientSecret: <token secreto>
            scope: <lista de scopes separados por coma>
```

Por ejemplo si usaremos Facebook, el ID y el token secreto son las credenciales que identifican nuestra aplicación en Facebook. Podemos obtener un ID de cliente y un token secreto creando una nueva entrada para la aplicación en [https://developers.facebook.com/](https://developers.facebook.com/). La propiedad scope especifica el acceso que se otorgará a la aplicación. Por ejemplo aplicación podría tener acceso a la dirección de correo electrónico del usuario y a la información esencial de su perfil público. Quedaría como vemos a continuación:

```yml
spring:
  security:
    oauth2:
      client:
        registration:
          facebook:
            clientId: <identificación del cliente en facebook>
            clientSecret: <token secreto en facebook>
            scope: email, public_profile
```

En nuestra aplicación esto es todo lo que necesitamos. Cuando el usuario intenta acceder a una página que requiere autenticación, el navegador lo redirigirá a Facebook. Si aún no ha iniciado sesión en Facebook será redirigido a la página de inicio de sesión de Facebook. Después de iniciar sesión en Facebook, se les pedirá que autoricen su aplicación y otorgue el alcance solicitado en _scope_. Finalmente, será redirigidos a nuestra aplicación, donde habrán sido autenticados. 

Sin embargo, si quisiéramos personalizar la seguridad al declarar el bean `SecurityFilterChain`, entonces debemos habilitar el inicio de sesión de _OAuth2_ junto con el resto de la configuración de seguridad de la siguiente manera:

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
  return http
    .authorizeRequests()
      .mvcMatchers("/api").hasRole("USER")
      .anyRequest().permitAll()
    .and()
      .formLogin()
        .loginPage("/login") 
    .and()
      .oauth2Login()
  ...
    .and()
    .build();
}
```

También es posible ofrecer inicio de sesión de nombre de usuario y contraseña tradicional, y un inicio de sesión de terceros. En ese caso, podemos especificar la página de inicio de sesión con la siguiente configuración:

```java
.and()
  .oauth2Login()
    .loginPage("/login")
```

Esto hará que la aplicación lleve al usuario a la página de inicio de sesión de la aplicación, donde puede optar por iniciar sesión con su nombre de usuario y contraseña. Pero también puede proporcionar un enlace en esa misma página de inicio de sesión que le ofrece la posibilidad de iniciar sesión con Facebook. Dicho enlace estaría en la página de inicio de sesión como vemos a continuación:

```html
<a th:href="/oauth2/authorization/facebook">Sign in with Facebook</a>”
```

Ahora que tenemos el inicio de sesión, pasemos a cómo puede permitir que un usuario cierre misma. Para habilitar el cierre de sesión, simplemente necesitamos llamar al cierre de sesión en el objeto HttpSecurity de la siguiente manera:

```java
.and()
  .logout()
```

Esto configura un filtro de seguridad que intercepta las solicitudes POST para `/logout`. Por lo tanto, para proporcionar la capacidad de cierre de sesión, solo necesita agregar un formulario de cierre de sesión y un botón a las vistas de la aplicación como vemos a continuación:

```html
<form method="POST" th:action="@{/logout}">
  <input type="submit" value="Logout"/>
</form>
```

Cuando el usuario hace click en el botón, su sesión se borrará y se cerrará la sesión de la aplicación. De forma predeterminada, serán redirigidos a la página de inicio de sesión donde podrán volver a iniciar sesión. Si preferimos que se envíen a una página diferente, podemos llamar a `logoutSuccessUrl()` para especificar una página de destino posterior al cierre de sesión diferente de la siguiente manera:

```java
.and()
  .logout()
    .logoutSuccessUrl("/")
```

En este caso, los usuarios son enviados a la página de inicio después de cerrar la sesión.

##### 5.3.4 Preventing cross-site request forgery

# Comandos útiles Postgresql

| Comando | Información adicional |
|:--------|:----------------------|
| `psql -d database -U user -W` | Connects to a database under a specific user | `-d`: used to state the database name `-U`:used to state the database user |
| `psql -h host -d database -U user -W` | Connect to a database that resides on another host | `-h`: used to state the host `-d`: used to state the database name `-U`:used to state the database user |
| `psql -U user -h host “dbname=db sslmode=require”` | Use SSL mode for the connection | `-h`: used to state the host `-U`:used to state the database user |
| `\c dbname` | Switch connection to a new database | |
| `\l` | List available databases | |
| `\dt` | List available tables | |
| `\d table_name` | Describe a table such as a column, type, modifiers of columns, etc. | |
| `\dn` | List all schemes of the currently connected database | |
| `\df` | List available functions in the current database | |
| `\dv` | List available views in the current database | |
| `\du` | List all users and their assign roles | |
| `SELECT version();` | Retrieve the current version of PostgreSQL server | |
| `\g` | Execute the last command again | |
| `\s` | Display command history | |
| `\s filename` | Save the command history to a file | |
| `\i filename` | Execute psql commands from a file | |
| `\?` | Know all available psql commands | |
| `\h` | Get help	Eg:to get detailed information on ALTER TABLE statement use the \h ALTER TABLE | |
| `\e` | Edit command in your own editor | |
| `\a` | Switch from aligned to non-aligned column output | |
| `\H` | Switch the output to HTML format | |
| `\q` | Exit psql shell | |



