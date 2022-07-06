Spring Boot nos permite sobreescribir la autoconfiguración que trae por defecto simplemente definiendo de forma explícita la configuración deseada. 

# Sobreescribiendo la autoconfiguración de Spring Boot

Si la autoconfiguración nos brinda lo que necesitamos, es la mejor opción dado que no tenemos que perder tiempo manteniendo código que en definitiva terminará haciendo lo mismo que hace por defecto. Esto no siempre sucede y un claro ejemplo es cuando hablamos de seguridad. Si bien Spring Boot proveé alguna configuración por defecto de seguridad, lo más probable es que quiéranos sobreescribirla para ajustarla a nuestras necesidades. Para ver como sobreescribir la autoconfiguración arrancaremos agregando Spring Security a nuestro proyecto. Luego de ver lo que obtenemos por defecto con la autoconfiguración sobreescribiremos la configuración se seguridad básica para ajustarla a nuestras necesidades. 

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

Sobreescribir la configuración es simplemente escribirla como si la configuración por defecto no existiera. Spring permite configuración por medio de clases Java, archivos XML, basadas en Groovy, entre otras. En nuestro caso vamos a utilizar clases Java por lo que definimos una clase extienda de `WebSecurityConfigurerAdapter` tal como vemos a continuación:

```java

```

`SecurityConfig` es una configuración básica de Spring Security. Sin embargo brinda lo que necesitamos en nuestro caso. El hecho de proveer esta configuración personalizada le estamos indicando a Spring Boot que omita la autoconfiguración y use esta configuración. Las clases de configuración que extiendan de `WebSecurityConfigurerAdapter` pueden sobreescribir dos diferentes métodos `configure()`. El primer `configure()` indica que las solicitudes a `/customers` (las cuales a los que los métodos de CustomerController están mapeados) requieren un usuario autenticado con el rol `READER`. Las otras solicitudes son de libre acceso para todos los usuarios. También asigna la url `/login` para la página de login. 

Spring Security ofrece muchas opciones de autenticación, incluyendo autenticación yendo a una base de datos por medio de JDBC, LDAP y hasta almacenamiento en memoria. En nuestro caso iremos contra una base de datos via JPA. 

El segundo `configure()` configura el servicio de los usuarios mediante el cual obtenemos la información de los mismos. Este puede ser cualquier clase que implemente la interfaz `UsersDetailsService` y es usado para buscar detalles de un usuario dado su `username`. En este caso hemos dado una implementación anónima que simplemente llama a `findOne()` de la clase CustomerRepository inyectado (el cual es Spring Data JPA repository interface). 

El siguiente paso es definir el repositorio mediante el cual leeremos los usuarios almacenados en la base de datos.

```java
package uy.lstabile.paymentchain.customerapi.repository;

import org.springframework.data.jpa.repository.JpaRepository;

public interface ReaderRepository extends JpaRepository<Reader, String> {
}
```

La pieza final del puzzle es la clase `Reader` que un simple `Entity` de JPA con unos pocos campos solo para capturar `username`, `fullname` y `password`. 

```java
package uy.lstabile.paymentchain.customerapi.model;

import java.util.Arrays;
import java.util.Collection;
import javax.persistence.Entity;
import javax.persistence.Id;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

@Entity
public class Reader implements UserDetails {

  private static final long serialVersionUID = 1L;

  @Id
  private String username;  ❶
  private String fullname;  ❶
  private String password;  ❶

  public String getUsername() {
    return username;
  }

  public void setUsername(String username) {
    this.username = username;
  }

  public String getFullname() {
    return fullname;
  }

  public void setFullname(String fullname) {
    this.fullname = fullname;
  }

  public String getPassword() {
    return password;
  }

  public void setPassword(String password) {
    this.password = password;
  }

  // UserDetails methods

  @Override
  public Collection<? extends GrantedAuthority> getAuthorities() {
    return Arrays.asList(new SimpleGrantedAuthority("READER"));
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

Como vemos definimos que `username` es el identificador por medio de `@Id`. También debemos notar que `Reader` implementa la interfaz `UserDetails`. Esto hace posible que objetos de la clase `Reader` representen usuario en Spring Security. El método `getAuthorities()` es redefinido conceder autoridad siempre que el rol sea `READER`. Los otros, como ser `isAccountNonExpired()`, `isAccountNonLocked()`, `isCredentialsNonExpired()`, e `isEnabled()` han sido implementados para devolver siempre `true` de modo que la cuenta nunca expira, nunca se bloquea y nunca es revocada. 


