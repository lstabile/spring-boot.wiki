Spring Boot ofrece un nuevo paradigma para desarrollar aplicaciones. Con él podremos desarrollar aplicaciones de forma más ágil y seremos capaz de enfocarnos en las funcionalidades de la aplicación con mínima (o posiblemente ninguna) configuración. 

Sprint comenzó como una alternativa liviana de Java Enterprise Edition (JEE). Antes de desarrollar componentes como los pesados Enterprise Java Beas (EJB), Spring ofrece un enfoque más simple para el desarrollo Java empresarial, utilizando inyección de dependencias y programación orientada a aspectos para alcanzar las capacidades de EJB con POJOs (Plain Old Java Objects). 

Mientas que Spring era liviano en términos de código de componentes, era pesado en términos de configuración. Toda esta configuración representa fricciones para el desarrollo. Cualquier tiempo dedicado en escribir configuración (XML, anotaciones) es tiempo no dedicado a escribir la lógica de la aplicación. El cambio de contexto requerido para pensar en configurar cierta característica de Spring distrae en resolver el problema del negocio. Como cualquier framework, Spring hace mucho por nosotros pero también requiere mucho de nosotros. 

Como sabemos, la gestión de dependencias en los proyectos es una tarea muy ingrata. Decidir que librería necesitan formar parte del proyecto no una tarea un poco tediosa que se vuelve más aún cuando debemos considerar la compatibilidades entre versiones. 

Spring Boot ha cambiado todo esto. Spring Boot aporta mucha magia para el desarrollo de aplicaciones Spring. Hay cuatro puntos que lleva a cabo:

1. **Configuración automática**: Spring Boot puede automáticamente proveer configuración para aplicaciones con funcionalidades comunes 
2. **Dependencias de inicio**: Puedes indicarle a Spring Boot que tipo de funcionalidad necesitas y él te asegurará que las librerías necesarias serán incluidas.
3. **Interfaces de línea de comando**: Permite crear aplicaciones con únicamente le código, sin necesidad de compilar
4. **El Actuator**: Brinda información sobre que está sucediendo dentro de una aplicación Spring Boot ejecutándose.

