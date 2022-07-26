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

