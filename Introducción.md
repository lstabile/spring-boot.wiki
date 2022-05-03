Spring Boot ofrece un nuevo paradigma para desarrollar aplicaciones. Con él podremos desarrollar aplicaciones de forma más ágil y seremos capaz de enfocarnos en las funcionalidades de la aplicación con mínima (o posiblemente ninguna) configuración. 

Sprint comenzó como una alternativa liviana de Java Enterprise Edition (JEE). Antes de desarrollar componentes como los pesados Enterprise Java Beas (EJB), Spring ofrece un enfoque más simple para el desarrollo Java empresarial, utilizando inyección de dependencias y programación orientada a aspectos para alcanzar las capacidades de EJB con POJOs (Plain Old Java Objects). 

Mientas que Spring era liviano en términos de código de componentes, era pesado en términos de configuración. Toda esta configuración representa fricciones para el desarrollo. Cualquier tiempo dedicado en escribir configuración (XML, anotaciones) es tiempo no dedicado a escribir la lógica de la aplicación. El cambio de contexto requerido para pensar en configurar cierta característica de Spring distrae en resolver el problema del negocio. Como cualquier framework, Spring hace mucho por nosotros pero también requiere mucho de nosotros. 

Como sabemos, la gestión de dependencias en los proyectos es una tarea muy ingrata. Decidir que librería necesitan formar parte del proyecto no una tarea un poco tediosa que se vuelve más aún cuando debemos considerar la compatibilidades entre versiones. 

Spring Boot ha cambiado todo esto. Spring Boot aporta mucha magia para el desarrollo de aplicaciones Spring. Hay cuatro puntos que lleva a cabo:

### 1. Configuración automática

Spring Boot puede automáticamente proveer configuración para aplicaciones con funcionalidades comunes. Por ejemplo para acceder a una base de datos relacional debemos probablemente configurar _JdbcTemplate_ de Spring como un bean en el Application Context de Spring. Además esa instancia deberá inyectar la dependencia al _DataSource_ de la base de datos la cual también deberá ser configurada. Ninguno de las dos configuraciones son extremadamente largas o complejas pero simplemente muestran una fracción de la configuración necesaria para una aplicación tradicional. Entonces, si es tan común, ¿por qué deberíamos escribirlo? Aquí es donde Spring Boot entra en juego. Spring Boot puede automáticamente configurar estas configuraciones para escenarios comunes. Por ejemplo, si detecta que tenemos una librería de _H2_ en el _classpath_ de la aplicación, automáticamente configurará la base de datos embebida _H2_. Lo mismo si _JdbcTemplate_ se encuentra en el _classpath_ también lo configurará automáticamente por nosotros y no hay necesidad de que nos preocupemos por dicha configuración, y estarán disponibles para ser inyectados por cualquier bean que nosotros escribamos. Esto mismo es aplicable para _Java Persistence API (JPA)_, _Thymeleaf templates_, _security_ y _Spring MVC_ los cuales veremos más adelante.

### 2. Dependencias de inicio 

Puedes indicarle a Spring Boot que tipo de funcionalidad necesitas y él te asegurará que las librerías necesarias serán incluidas. Suele ser bastante desafiante al momento de arrancar un proyecto definir que librerías necesitamos; cuál es el grupo y el artefacto; cuál versión. Si a esto le sumamos la compatibilidad con el resto de las librerías, la tarea en sí suele ser bastante tediosa. Spring Boot ofrece ayuda con la gestión de las dependencias. Las "Dependencias de inicio" (Starter Dependencies) son simplemente dependencias especiales de Maven o Gradle que consideran para la resolución las dependencias transitivas juntando las librerías comúnmente usadas bajo una _feature_ o característica. Por ejemplo supongamos que vamos a construir una _API Rest_ con _Spring MVC_. Para lograrlo necesitaríamos listar todas las dependencias necesarias y agregarlas a nuestro archivo pom. Con Spring Boot simplemente definimos la feature "web" y listo. También podríamos agregar "jpa", "security", por ejemplo y él se encarga de agregar las dependencias en el archivo pom o oradle. En resumen no tenemos que preocuparnos por pensar que librerías nos dan soporte para las funcionalidades que necesitamos. Con las funcionalidades alcanza. También nos libera de la preocupaciones referentes a la versión de cada una de ellas.

### 3. Interfaces de línea de comando

Permite crear aplicaciones con únicamente le código, sin necesidad de compilar. Spring Boot CLI aprovecha los dos puntos anteriores (_Starter dependency_ y _autoconfiguration_) para que nos enfoquemos en escribir el código. Ya ni siquiera debemos preocuparnos de los imports pues, el CLI detecta los tipos que serán usados y de esa forma él sabe que dependencia de inicio agregar al _classpath_. _Spring Boot's CLI_ es una parte opcional del potencial de _Spring Boot_. Aunque proveé tremendo potencial y simplicidad para el desarrollo también presenta un modelo bastante inconveniente para el desarrollo. Si este modelo es bastante extremo para nuestro gusto, no hay problema. Podemos aprovechar el resto.

### 4. Actuator 

Brinda información sobre que está sucediendo dentro de una aplicación Spring Boot ejecutándose. Es la pieza final del puzzle de _Spring Boot_. Mientras que las otras partes simplifican el desarrollo, ésta ofrece la habilidad de inspeccionar la interna de nuestra aplicación en tiempo de ejecución. Por ejemplo: 

* ¿Qué beans, han sido configurados en el Application context? 
* ¿Qué decisiones fueron tomadas por Spring Boot autoconfiguration? 
* ¿Qué variables de entorno, system properties y command line arguments están disponibles para nuestra aplicación? 
* El estado actual de los hilos de ejecución. 
* La traza de las recientes solicitudes HTTP manejadas por nuestra aplicación. 
* Varias métricas de uso de memoria, garbage collection, web request y uso de data source. 

Actuator expone ésta información de dos formas: a través de _web endpoints_ (web services) o a través de una interfaz de shell (por _SSH_).

## ¿Qué no es Spring Boot?

Dicho todo lo anterior también es importante puntualizar que no es _Spring Boot_. 

1. _Spring Boot_ no es un servidor de aplicaciones. Este malentendido viene del hecho que es posible crear aplicaciones web como archivos JAR autoejecutables que pueden ejecutar en la línea de comandos sin desplegar aplicaciones a un servidor de aplicaciones convencional. Spring Boot logra esto embebiendo un contenedor de servlets (Tomcat, Jetty, Undertow) en la aplicación. Pero es el contenedor de servlets embebido en la aplicación que proveé las funcionalidades del servidor, no Spring Boot en si mismo. 

2. Similarmente _Spring Boot_ no implementa ninguna especificación Java empresarial como ser JPA o JMS. Él da soporte a muchas especificaciones pero lo hace automáticamente configurando los beans en Spring que dan soporte a esas características (features). Por ejemplo, Spring Boot no implementa _JPA_, pero da soporte a _JPA_ por medio de la autoconfiguración de los beans apropiados para la implementación de _JPA_ (como _Hibernate_).

3. _Spring Boot_ no emplea ningún tipo de generación de código que logre su magia. Él simplemente aprovecha las características de configuración condicional de Spring 4 junto con la resolución de dependencias transitivas ofrecidas por Maven y Gradle para automáticamente configurar beans en el contexto de la aplicación Spring (Spring application context).

En resumen, en el fondo _Spring Boot_ es simplemente _Spring_. Adentro Spring Boot esta haciendo el mismo tipo de configuración de beans en Spring que tu mismo puedes hacer si no existiera Spring Boot. Afortunadamente, **al existir Spring Boot, no nos tenemos que preocupar por la tediosa configuración de Spring** y podemos aprovechar para **enfocarnos en la lógica que hace nuestra aplicación única**. 

# Comenzando con Spring Boot

En definitiva, un proyecto Spring Boot es simplemente un proyecto Spring que aprovecha las dependencias de inicio (Spring Boot starter dependencies) y la autoconfiguración de Spring Boot. 

La forma más directa de iniciar un proyecto es utilizar Spring Initializr disponible en [http://start.spring.io](http://start.spring.io) donde vemos el formulario que mostramos a continuación:

![Screen Shot 2022-05-03 at 2 57 43 PM](https://user-images.githubusercontent.com/1918392/166512854-d9c73857-5cba-4571-a01e-8d6aee486475.png)

En la parte izquierda solicita información referida al proyecto como ser el nombre, el nombre del package o si vamos a utilizar Maven o Gradle. En la parte derecha del formulario solicita ingresar información respecto a las dependencias del proyecto, más precisamente solicita el tipo de funcionalidad que vamos a desarrollar en nuestra aplicación como ser una aplicación web con base de datos relacional por ejemplo deberíamos seleccionar el check box _Web_ y _JPA_. Una vez que hemos completado la información solicitada en el formulario, hacemos click en el botón _Generate Project_ y Spring Initializr generará el proyecto por nosotros y lo podremos descargar desde la web como un _.zip_.

Si analizamos el contenido del archivo veremos que hay muy poco código en el proyecto. Simplemente encontramos los siguientes archivos:
* `Application.java`: Una clase con un método `main()` para iniciar la aplicación 
* `ApplicationTest.java`: Una clase vacía de JUnit para cargar la aplicación el contexto de la aplicación Spring usando _Spring Boot auto-configuration_.
* `application.properties`: Un archivo vacío de propiedades para agregar configuración.
* `build.gradle` o `pom.xml`: la especificación para construir el paquete de la aplicación dependiendo si se eligió Gradle o Maven. 

Hasta los directorios vacíos tienen importancia en una aplicación Spring Boot. El directorio _static_ es donde colocamos cualquier contenido estático del proyecto (JavaScript, Stylesheets, imágenes, etc.) para ser entregados por la aplicación del servidor web.

El siguiente paso es importar el proyecto creado por el Initializr dentro del IDE que elijamos.

