El objetivo a continuación es mostrar algunas opciones que tenemos para crear una imagen con una aplicación desarrollada en Spring Boot.

# Dockerfile básico

Es muy sencillo crear un archivo JAR ejecutable a partir de una aplicación en Spring Boot. Con Maven, ejecutamos `./mvnw package` y con Gradle `./gradlew build`. Un archivo `Dockerfile` básico para ejecutar ese JAR, el cual almacenaremos en el nivel superior del proyecto podría ser el siguiente:

```Dockerfile
FROM openjdk:18-jdk-alpine
VOLUME /tmp
ARG JAR_FILE
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

El `JAR_FILE` es pasado como parámetro en el comando docker. Para Maven quedaría:

```console
lulu:customer-api lstabile$ docker build --build-arg JAR_FILE=target/*.jar -t lstabile/customer-api .
Sending build context to Docker daemon    533kB
Step 1/5 : FROM openjdk:8-jdk-alpine
8-jdk-alpine: Pulling from library/openjdk
e7c96db7181b: Pull complete 
f910a506b6cb: Pull complete 
c2274a1a0e27: Pull complete 
Digest: sha256:94792824df2df33402f201713f932b58cb9de94a0cd524164a0f2283343547b3
Status: Downloaded newer image for openjdk:8-jdk-alpine
 ---> a3562aa0b991
Step 2/5 : VOLUME /tmp
 ---> Running in c8cb88464957
Removing intermediate container c8cb88464957
 ---> 101dd317389e
Step 3/5 : ARG JAR_FILE
 ---> Running in 166c94ded82f
Removing intermediate container 166c94ded82f
 ---> 6efe8aae78b4
Step 4/5 : COPY ${JAR_FILE} app.jar
 ---> 84a1dc2e69dd
Step 5/5 : ENTRYPOINT ["java","-jar","/app.jar"]
 ---> Running in 3bb8a6a72bc7
Removing intermediate container 3bb8a6a72bc7
 ---> 1e8401daf19a
Successfully built 1e8401daf19a
Successfully tagged lstabile/customer-api:latest
```

> En caso de recibir el siguiente mensaje: `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?` ejecutamos `docker-machine env` y luego `eval $(docker-machine env)`.
>
> ```console
> lulu:customer-api lstabile$ docker-machine env
> export DOCKER_TLS_VERIFY="1"
> export DOCKER_HOST="tcp://192.168.99.101:2376"
> export DOCKER_CERT_PATH="/Users/lstabile/.docker/machine/machines/default"
> export DOCKER_MACHINE_NAME="default"
> # Run this command to configure your shell: 
> # eval $(docker-machine env)
> lulu:customer-api lstabile$ eval $(docker-machine env)
```

Para Gradle quedaría:

```console
lulu:customer-api lstabile$ docker build --build-arg JAR_FILE=build/libs/*.jar -t lstabile/customer-api .
```

Obviamente una vez que hayamos elegido entre Maven o Gradle, no necesitaríamos el `ARG`; simplemente puedríammos indicar la ubicación del contenedor como vemos a continuación para Maven.

```Dockerfile
FROM openjdk:8-jdk-alpine
VOLUME /tmp
COPY target/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

Con el siguiente comando verificamos que haya construido la imagen:

```console
lulu:customer-api lstabile$ docker image ls
REPOSITORY              TAG            IMAGE ID       CREATED         SIZE
lstabile/customer-api   latest         bbac17e15d7b   7 minutes ago   105MB
postgres                latest         b2261d3c6ce0   4 weeks ago     376MB
openjdk                 8-jdk-alpine   a3562aa0b991   3 years ago     105MB
```

Luego simplemente ejecutamos `docker run` como vemos a continuación:


```console
lulu:customer-api lstabile$ docker run -p 8080:8080 lstabile/customer-api

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v2.6.7)

2022-07-26 18:10:25.623  INFO 1 --- [           main] u.l.p.c.CustomerApiApplication           : Starting CustomerApiApplication v0.0.1-SNAPSHOT using Java 18-ea on 08ce473b1401 with PID 1 (/app.jar started by root in /)
2022-07-26 18:10:25.653  INFO 1 --- [           main] u.l.p.c.CustomerApiApplication           : No active profile set, falling back to 1 default profile: "default"
2022-07-26 18:10:28.309  INFO 1 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFAULT mode.
2022-07-26 18:10:28.489  INFO 1 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 146 ms. Found 1 JPA repository interfaces.
```

Si deseamos hurgar dentro de la imagen, podemos abrir una consola sh (alpine no tiene bash):

```console
lulu:customer-api lstabile$ docker run -ti --entrypoint /bin/sh lstabile/customer-api
/ # ls
app.jar  dev      home     media    proc     run      srv      tmp      var
bin      etc      lib      mnt      root     sbin     sys      usr
/ #
```

La configuración de docker ha sido muy sencilla hasta ahora pero la imagen generada no es muy eficiente. La imagen de tiene una sola capa de sistema de archivos con un jar gordo sobre ella. Cada cambio que hacemos en el código de la aplicación cambia esa capa, que puede ser de 10 MB o más (incluso hasta 50 MB para algunas aplicaciones). Podemos mejorar esto dividiendo el JAR en varias capas como haremos a continuación.

## Activar perfil por medio de variables de entorno

Cuando ejecutamos la aplicación, Spring Boot busca `SPRING_PROFILES_ACTIVE` para activar el perfil que corresponda. Podemos entonces en el comando de ejecución de docker podemos indicar los perfiles de Spring que necesitamos activar. 

```console
lulu:customer-api lstabile$ docker run -e "SPRING_PROFILES_ACTIVE=dev" lstabile/customer-api
```

A continuación vamos a levantar la aplicación activando el ambiente de producción. En este caso necesitamos además asegurarnos que el manejador de base de datos esté levantado. Para eso ejecutamos los siguientes comandos:

```console
lulu:customer-api lstabile$ docker ps -a
CONTAINER ID   IMAGE                   COMMAND                  CREATED          STATUS                       PORTS                    NAMES
432cc38b3edb   lstabile/customer-api   "java -jar /app.jar"     4 minutes ago    Exited (130) 4 minutes ago                            funny_clarke
08ce473b1401   lstabile/customer-api   "java -jar /app.jar"     34 minutes ago   Exited (1) 34 minutes ago                             nostalgic_lehmann
00135a74f24d   postgres                "docker-entrypoint.s…"   2 weeks ago      Exited (255) 4 hours ago     0.0.0.0:5432->5432/tcp   postgres
lulu:customer-api lstabile$ docker start 00135a74f24d
00135a74f24d
lulu:customer-api lstabile$ docker ps -a
CONTAINER ID   IMAGE                   COMMAND                  CREATED          STATUS                       PORTS                    NAMES
432cc38b3edb   lstabile/customer-api   "java -jar /app.jar"     5 minutes ago    Exited (130) 4 minutes ago                            funny_clarke
08ce473b1401   lstabile/customer-api   "java -jar /app.jar"     34 minutes ago   Exited (1) 34 minutes ago                             nostalgic_lehmann
00135a74f24d   postgres                "docker-entrypoint.s…"   2 weeks ago      Up 2 seconds                 0.0.0.0:5432->5432/tcp   postgres
```

Luego ejecutamos `docker run -e "SPRING_PROFILES_ACTIVE=prod" lstabile/customer-api`.

```console
lulu:customer-api lstabile$ docker run -e "SPRING_PROFILES_ACTIVE=prod" lstabile/customer-api

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v2.6.7)

2022-07-26 18:45:13.539  WARN 1 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning
```

En caso de que sea relevante podemos activar más de un perfil a la vez por medio de valores separados por coma. 

# Mejorando el Dockerfile

Un archivo jar gordo naturalmente tiene capas debido a la forma en que es empaquetado. Si lo desempaquetamos veremos que esta dividido en dependencias internas y externas. Para hacer el armado en un solo paso en el `docker build` primero debemos desempaquetar jar de la siguiente manera (ejemplo si estamos trabajando con maven):

```console
lulu:customer-api lstabile$ mkdir target/dependency
lulu:customer-api lstabile$ (cd target/dependency; tar -zxf ../*.jar)
```

Luego, con el siguiente `Dockerfile` ejecutamos `docker build -t lstabile/customer-api .`. 

```Dockerfile
FROM openjdk:18-jdk-alpine
VOLUME /tmp
ARG DEPENDENCY=target/dependency
COPY ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY ${DEPENDENCY}/META-INF /app/META-INF
COPY ${DEPENDENCY}/BOOT-INF/classes /app
ENTRYPOINT ["java","-cp","app:app/lib/*","uy.lstabile.paymentchain.customerapi.CustomerApiApplication"]
```

Ahora tenemos 3 capas con todos los recursos de la aplicación en las primeras dos. Si las dependencias de la aplicación no cambian entonces la primera capa (from `BOOT-INF/lib`) no cambiará por lo que el proceso de construcción y ejecución será más rápido pues el startup del contenedor ya estará cacheado. 

> Notar que `uy.lstabile.paymentchain.customerapi.CustomerApiApplication` es la clase de la aplicación principal la cual podríamos parametrizarla de la misma manera que hicimos con el parámetro `DEPENDENCY`. 

## Construcción en varias etapas

El archivo `Dockerfile` anterior asume que el JAR ya fue generado. En realidad podríamos generarlo en un paso de docker utilizando **multi-stage build**, copiando el resultado de la primer imagen a la otra. Por ejemplo (con Maven):

```Dockerfile
FROM openjdk:18-jdk-alpine as build
WORKDIR /workspace/app

COPY mvnw .
COPY .mvn .mvn
COPY pom.xml .
COPY src src

RUN ./mvnw install -DskipTests
RUN mkdir -p target/dependency && (cd target/dependency; jar -xf ../*.jar)

FROM openjdk:18-jdk-alpine
VOLUME /tmp
ARG DEPENDENCY=/workspace/app/target/dependency
COPY --from=build ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY --from=build ${DEPENDENCY}/META-INF /app/META-INF
COPY --from=build ${DEPENDENCY}/BOOT-INF/classes /app
ENTRYPOINT ["java","-cp","app:app/lib/*","uy.lstabile.paymentchain.customerapi.CustomerApiApplication"]
```

La primera imagen está etiquetada como "build" y se usa para ejecutar Maven, construir el JAR y luego desempaquetarlo. Notar que el código fuente se ha dividido en 4 capas. Los últimos dos capas (`COPY`) contienen la configuración de compilación y el código fuente de la aplicación, y los los primeras dos contienen el propio sistema de compilación (el wrapper de Maven). 

Cada vez que cambie el código fuente, compilación será lenta porque el caché de Maven debe volver a crearse en la primera sección EJECUTAR. Pero tiene una compilación completamente independiente que cualquiera puede ejecutar para que su aplicación se ejecute siempre que tenga docker. Eso puede ser bastante útil en algunos entornos, p. donde necesita compartir su código con personas que no conocen Java.

