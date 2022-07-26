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
 ---> Running in 749339a8a792
Removing intermediate container 749339a8a792
 ---> bbac17e15d7b
[Warning] One or more build-args [target/*.jar] were not consumed
Successfully built bbac17e15d7b
Successfully tagged lstabile/customer-api:1.0
```

En caso de recibir el siguiente mensaje: `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?` ejecutamos `docker-machine env` y luego `eval $(docker-machine env)`.

```console
lulu:customer-api lstabile$ docker-machine env
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.99.101:2376"
export DOCKER_CERT_PATH="/Users/lstabile/.docker/machine/machines/default"
export DOCKER_MACHINE_NAME="default"
# Run this command to configure your shell: 
# eval $(docker-machine env)
lulu:customer-api lstabile$ eval $(docker-machine env)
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

Con el siguiente comando verificamos que haya construido la imagen:

```console
lulu:customer-api lstabile$ docker image ls
REPOSITORY              TAG            IMAGE ID       CREATED         SIZE
lstabile/customer-api   1.0            bbac17e15d7b   7 minutes ago   105MB
postgres                latest         b2261d3c6ce0   4 weeks ago     376MB
openjdk                 8-jdk-alpine   a3562aa0b991   3 years ago     105MB
```

Luego simplemente ejecutamos `docker run` como vemos a continuación:


```console
lulu:customer-api lstabile$ docker run -p 8080:8080 lstabile/customer-api

```
