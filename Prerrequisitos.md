Para poder trabajar con Spring Boot necesitamos tener instalado la _JDK_ (_Java Development Kit_) y _Maven_ (o _Gradle_). A continuación veremos los pasos para instalar cada uno en una Mac. 

# Instalación de la JDK

Vamos a la url [https://www.oracle.com/java/technologies/downloads](https://www.oracle.com/java/technologies/downloads) y nos descargamos la última versión, en nuestro caso la 18 para el sistema operativo mac [https://www.oracle.com/java/technologies/downloads/#jdk18-mac](https://www.oracle.com/java/technologies/downloads/#jdk18-mac). 

El archivo `.tar.gz` lo descomprimimos en el directorio `/Library/Java/JavaVirtualMachines` por lo que abrimos una consola y ejecutamos `sudo tar xvzf`. El siguiente paso es asignar como owner al usuario `lstabile` y grupo `wheel` con el comando `chown -R`. Finalmente

```console
lulu:~ lstabile$ sudo tar xvzf ~/Downloads/jdk-18_macos-x64_bin.tar -C /Library/Java/JavaVirtualMachines
...
lulu:~ lstabile$ sudo clown -R lstabile:wheel /Library/Java/JavaVirtualMachines
lulu:~ lstabile$ ls -lsa /Library/Java/JavaVirtualMachines
total 0
0 drwxr-xr-x  6 lstabile  wheel  204 May  4 08:21 .
0 drwxr-xr-x  4 lstabile  wheel  136 Oct 25  2017 ..
0 drwxr-xr-x  3 lstabile  wheel  102 Jul 14  2015 1.6.0.jdk
0 drwxr-xr-x  3 lstabile  wheel  102 Apr 25 20:11 jdk-18.0.1.1.jdk
0 drwxr-xr-x  3 lstabile  wheel  102 Feb 28  2016 jdk1.7.0_79.jdk
0 drwxr-xr-x  3 lstabile  wheel  102 Nov  6  2016 jdk1.8.0_111.jdk
```

Finalmente agregamos al archivo de configuración de la consola (`bash` en nuestro caso) la siguiente línea que incorpora a java en la variable de entorno `PATH`, lo ejecutamos con `bash ~/.bash_profile` y revisamos que todo haya quedado bien ejecutando `java -version`.

```console
lulu:~ lstabile$ export PATH="/Library/Java/JavaVirtualMachines/jdk-18.0.1.1.jdk/Contents/Home/bin:$PATH"
lulu:~ lstabile$ bash ~./bash_profile
lulu:~ lstabile$ java -version
java version "18.0.1.1" 2022-04-22
Java(TM) SE Runtime Environment (build 18.0.1.1+2-6)
Java HotSpot(TM) 64-Bit Server VM (build 18.0.1.1+2-6, mixed mode, sharing)
```

# Instalación de Maven


