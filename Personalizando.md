Spring Boot nos permite sobreescribir la autoconfiguración que trae por defecto simplemente definiendo de forma explícita la configuración deseada. 

# Sobreescribiendo autoconfiguración de Spring Boot

Si la autoconfiguración nos brinda lo que necesitamos, es la mejor opción dado que no tenemos que perder tiempo manteniendo código que en definitiva terminará haciendo lo mismo que hace por defecto. Esto no siempre sucede y un claro ejemplo es cuando hablamos de seguridad. Si bien Spring Boot proveé alguna configuración por defecto de seguridad, lo más probable es que quiéranos sobreescribirla para ajustarla a nuestras necesidades. Para ver como sobreescribir la autoconfiguración arrancaremos agregando Spring Security a nuestro proyecto. Luego de ver lo que obtenemos por defecto con la autoconfiguración sobreescribiremos la configuración se seguridad básica para ajustarla a nuestras necesidades. 


