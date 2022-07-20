La autoconfiguración de Spring Boot hace que el manejo de la seguridad de la aplicación sea muy sencilla. Agregamos al archivo `pom.xml` de nuestro proyecto la siguiente dependencia:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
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

# Configuración de almacenes de usuarios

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

# Definiendo el usuario en el dominio y su persistencia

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

## Registro de usuarios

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

# Protección de las solicitudes web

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

# Página de login personalizada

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

# Autenticación por medio de terceros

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

# Evitando falsificación de solicitudes entre sitios (CSRF)


# APIs seguras con OAuth 2

Asegurar o proteger una API REST es diferente de proteger una aplicación web basada en navegador. Veremos a continuación _OAuth 2_, una especificación de autorización creada específicamente para la seguridad de APIs. 

Una opción para proteger los servicios podría ser utilizar autenticación básica HTTP para los endpoints `/api`. Esto podríamos hacerlo agregando `@PreAuthorize` a los métodos del controlador vemos a continuación:

```java
    @PostMapping
    @PreAuthorize("#{hasRole('USER')}")
    public ResponseEntity<EntityModel<Customer>> save(@RequestBody Customer input) {
        Customer customer = customerRepository.save(input);

        EntityModel<Customer> entityModel = assembler.toModel(customer);

        return new ResponseEntity<EntityModel<Customer>>(entityModel, HttpStatus.CREATED);
    }
```

O podemos proteger los endpoints en la configuración de seguridad la siguiente manera:

```java
@Override
protected void configure(HttpSecurity http) throws Exception {
  http
    .authorizeRequests()
      .antMatchers(HttpMethod.POST, "/api").hasRole("USER")
      ...
}
```

De cualquier manera, enviar solicitudes a /api requiere que se envíen credenciales que tengan autoridad "ROLE_USER". Por ejemplo, al usar `curl`, las credenciales las podemos especificar con `-u` vemos a continuación:


```console
lulu:customer-api lstabile$ curl -v -X POST localhost:8080/customer -H 'Content-type:application/json' -d '{"name": "Luis", "phone": "098823864"}' -u admin:password
```

Si bien la autenticación básica HTTP funciona, requiere que el cliente y la API compartan el conocimiento común de las credenciales del usuario. Además, aunque las credenciales de HTTP Basic están codificadas en Base64 en el encabezado de la solicitud, si se interceptara de alguna manera la solicitud, las credenciales podrían obtenerse, decodificarse y usarse fácilmente para fines maliciosos. Si eso sucediera, sería necesario cambiar la contraseña, lo que requeriría una actualización y reautenticación de todos los clientes.

¿Qué sucede si en lugar de requerir que el usuario se identifique en cada solicitud, la API solo solicita algún token que demuestre que está autorizado para acceder a los recursos? Esto sería más o menos como una entrada para un evento deportivo. Para ingresar al juego, la persona en los torniquetes no necesita saber quién eres; solo necesitan saber que tienes un boleto válido. Si es así, entonces se le permite el acceso.

Así es más o menos cómo funciona la autorización de _OAuth 2_. Los clientes solicitan un token de acceso de un servidor de autorización, con el permiso expreso de un usuario. Ese token les permite interactuar con una API en nombre del usuario que autorizó al cliente. En cualquier momento, el token podría caducar o ser revocado, sin necesidad de cambiar la contraseña del usuario. En tales casos, el cliente solo necesitaría solicitar un nuevo token de acceso para poder continuar actuando en nombre del usuario.

OAuth 2 es una especificación de seguridad muy rica que ofrece muchas formas de usarla. Para nuestros propósitos, nos centraremos en el flujo de obtener un token de acceso JSON Web Token (JWT). Para esto necesitamos:

* _El servidor de autorización_: el trabajo de un servidor de autorización es obtener el permiso de un usuario en nombre de una aplicación cliente. Si el usuario otorga el permiso, el servidor de autorización otorga un token de acceso a la aplicación cliente que puede usar para obtener acceso autenticado a una API.
* _El servidor de recursos_: es una API que está protegida por _OAuth 2_. Aunque el servidor de recursos es parte de la propia API, por el bien de la discusión, los dos a menudo se tratan como dos conceptos distintos. El servidor de recursos restringe el acceso a sus recursos a menos que la solicitud proporcione un token de acceso válido con el alcance de permiso necesario. 
* _La aplicación cliente_: es una aplicación que quiere consumir una API pero necesita permiso para hacerlo. 
* _El usuario_: es quién usa la aplicación cliente y otorga permiso a la aplicación para acceder a la API del servidor de recursos en su nombre.

En el flujo de concesión del código de autorización, se produce una serie de redireccionamientos del navegador entre la aplicación del cliente y el servidor de autorización cuando el cliente obtiene un token de acceso. Comienza con el cliente redirigiendo el navegador del usuario al servidor de autorización, solicitando permisos específicos (o _scopes_). El servidor de autorización luego le pide al usuario que inicie sesión y acepte los permisos solicitados. Una vez que el usuario ha otorgado su consentimiento, el servidor de autorización redirige el navegador de vuelta al cliente con un código que el cliente puede cambiar por un token de acceso. Una vez que el cliente tiene el token de acceso, se puede usar para interactuar con la API del servidor de recursos pasándolo en el cabezal _Authorization_ de cada solicitud. 





