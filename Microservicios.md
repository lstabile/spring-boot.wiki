Es un enfoque moderno del software mediante el cual el código de la aplicación se entrega en piezas pequeñas, manejables e independientes de las otras. **Debe resolver una tarea atómica del negocio**.

# Creando nuestro primer Microservicio

En esta parte creamos una API bien básica en donde podremos operar con clientes. Por tal motivo definiremos una entidad llamada Customer con un identificador, nombre y teléfono. 

Hay varias formas de iniciar un proyecto con Spring boot. En este caso usaremos la interfaz de inicialización web publicada en [Spring Initializr](http://start.spring.io) con la siguiente información:

| Atributo | Valor |
|--|--|
| **GroupId** | uy.lstabile.paymentchain |
| **ArtifactId** | customer-api |

