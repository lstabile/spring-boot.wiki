El objetivo a continuación es mostrar algunas opciones que tenemos para crear una imagen con una aplicación desarrollada en Spring Boot.

# Un Dockerfile básico

Es muy sencillo crear un archivo JAR ejecutable a partir de una aplicación en Spring Boot. Con Maven, ejecutamos `./mvnw package` y con Gradle `./gradlew build`. Un archivo `Dockerfile` básico para ejecutar ese JAR, el cual almacenaremos en el nivel superior del proyecto podría ser el siguiente:

```Dockerfile
FROM openjdk:8-jdk-alpine
VOLUME /tmp
ARG JAR_FILE
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

El `JAR_FILE` es pasado como parámetro en el comando docker. Para Maven quedaría:

```console
lulu:customer-api lstabile$ docker build --build-arg=target/*.jar -t lstabile/customer-api:1.0 .
```

Para Gradle quedaría:

```console
lulu:customer-api lstabile$ docker build --build-arg=build/libs/*.jar -t lstabile/customer-api:1.0 .
```

Obviamente una vez que hayamos elegido entre Maven o Gradle, no necesitaríamos el `ARG`; simplemente puedríammos indicar la ubicación del contenedor como vemos a continuación para Maven.

```Dockerfile
FROM openjdk:8-jdk-alpine
VOLUME /tmp
COPY target/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

Luego simplemente ejecutamos `docker run` como vemos a continuación:

```console

```

