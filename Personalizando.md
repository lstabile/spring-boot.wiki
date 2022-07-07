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

O si preferimos por medio de una variable de entorno de la siguiente forma:

```console
lulu:customer-api lstabile$ export spring_main_banner_mode=off
```

En los últimos tres simplemente luego levantamos la aplicación con `java -jar target/customer-api-0.0.1-SNAPSHOT.jar`.

## Seguridad en la aplicación

La autoconfiguración de Spring Boot hace que el manejo de la seguridad de la aplicación sea muy sencilla. Agregamos al archivo `pom.xml` de nuestro proyecto la siguiente dependencia:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>”
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Compilamos el proyecto y ya tenemos una aplicación web segura. Si vamos a la url [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html) veremos un formulario de autenticación. El usuario que debemos ingresar es `user`, la clave es aleatoria y se escribe en el log de la aplicación cuando la misma levanta. Por ejemplo:

```console
Using generated security password: e94b52b3-8ac3-48a8-84e5-fa274e12e894
```

A continuación veremos como sobreescribir la configuración por defecto para poder o bien, definir una página de login personalizada o bien ir contra un servicio de autenticación que puede ir contra una base de datos o _LDAP_.

## Configuración

Sobreescribir la configuración es simplemente escribirla como si la configuración por defecto no existiera. Spring permite configuración por medio de clases Java, archivos XML, basadas en Groovy, entre otras. 

**Spring In Action sección 5.2**
