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

Hasta ahora hemos desarrollado la aplicación utilizando una base de datos embebida H2. Para utilizar un manejado de base de datos simplemente configuramos la URL y las credenciales para su base de datos a través de `properties`. Por ejemplo, si utilizamos una base de datos Postgres, su archivo application.yml podría ser como el que vemos a continuación.

```yml
spring:
  datasource:
    url: jdbc:postgres://localhost/customerapi
    username: dbuser
    password: dbpass
```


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
