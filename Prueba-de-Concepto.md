# Prueba de Concepto

## Cosas para hacer

En esta ocasión se quiere poder visualizar una barra superior que contenga un boton de login y logout
las cuales mostrarán o no un nombre de usuario cualquiera simulando una fase de login.
También se busca agregar un contador de muertes de monstruos el cual cuenta 1 por cada muerte.
Esto mismo se puede usar en un futuro para contar puntos por muerte de monstruo.

### Login simulado

Anteriormente se hizo un acondicionamiento del entorno de desarrollo donde se logró hacer funcionar una 
aplicación web básica, la cual será el punto de entrada a nuestro juego.

Para seguir un poco la linea de desarrollo del juego, también se usa Java para levantar el entorno web.
Como contenedor web se usa tomcat.
Para la parte de visualización web se usa Primefaces, que es un framework sobre JSF. Es bastante simple
y tiene buena documentación en https://www.primefaces.org/showcase/

Una vez levantado el entorno se desarrolló la parte de simulado de login y un boton que hace andar el juego,
el cual es una aplicación de escritorio desarrollada usando Swing de java.


### Monstruos Muertos

Esta parte se tuvo que desarrollar usando un patron de diseño conocido llamado Observer que trata de dos partes:
* El observador, el cual es el que estará a la espera de alguna clase de señal para realizar una accion.
* y el sujeto, que es el que dará la señal.

En este caso particular nuestro sujeto sería una clase llamada Monstruo que representa a los monstruos en general; y el observador es un componente visual que al recibir una señal de muerte de un Monstruo mostrará el contador actualizado despues de incrementarse en uno.
