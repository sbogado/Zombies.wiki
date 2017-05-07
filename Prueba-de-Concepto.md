# Prueba de Concepto

## Cosas para hacer

En esta ocasión se quiere poder visualizar una barra superior que contenga un boton de login y logout
las cuales mostrarán o no un nombre de usuario cualquiera simulando una fase de login.
También se busca agregar un contador de muertes de monstruos el cual cuenta 1 por cada muerte.
Esto mismo se puede usar en un futuro para contar puntos por muerte de monstruo.

### Casos de uso

![casos de uso concepto](https://cloud.githubusercontent.com/assets/3923762/25784027/d27513f6-333c-11e7-9ffd-b3b9dd55222c.png)


### Login simulado

Anteriormente se hizo un acondicionamiento del entorno de desarrollo donde se logró hacer funcionar una 
aplicación web básica, la cual será el punto de entrada a nuestro juego.

Para seguir un poco la línea de desarrollo del juego, también se usa Java para levantar el entorno web.
Como contenedor web se usa tomcat.
Para la parte de visualización web se usa Primefaces, que es un framework sobre JSF. Es bastante simple
y tiene buena documentación en https://www.primefaces.org/showcase/

Una vez levantado el entorno se desarrolló la parte de simulado de login y un boton que hace andar el juego,
el cual es una aplicación de escritorio desarrollada usando Swing de java.

### Resumen de arquitectura del juego

En el siguiente gráfico se podrá ver, a grandes rasgos, cómo se compone el juego con el que contamos para este trabajo.

![diagrama zombies](https://cloud.githubusercontent.com/assets/3923762/25067919/42195a30-2228-11e7-917e-77f298d1a6db.png)

Solamente se agregaron tres ejemplos de componentes pero existen muchos mas como Bala o Barricada.
El método actualizar de una escena es llamado por el juego en cada ciclo de un while que perdura hasta que el usuario decida dejar de jugar.
 

### Monstruos Muertos

Esta parte se tuvo que desarrollar usando un patron de diseño llamado Observer que trata de dos partes:
* El observador, el cual es el que estará a la espera de alguna clase de señal para realizar una accion.
* y el sujeto, que es el que dará la señal.

En este caso particular nuestro sujeto sería una clase llamada Monstruo que representa a los monstruos en general; y el observador es un componente visual que al recibir una señal de muerte de un Monstruo mostrará el contador actualizado después de incrementarse en uno.
Luego el trabajo de reflejar el cambio visual en el juego ya venía resuelto desde antes. Lo que se agregó
fue al observador como componente del juego para que lo tenga en cuenta; a este componente se le llama Label.

![Observer monstruos muertos](https://www.gliffy.com/go/share/image/sr6gk1ho285vj1o4fdm9.png?utm_medium=live-embed&utm_source=custom)

### Consideraciones

En el camino surgieron dos bajas que hicieron que el trabajo demorara un poco:
* El manejador de beans de Primefaces no encontraba las clases que se definían como beans con una anotación
"@ManagedBean". Resulta que la estructura del proyecto no estaba de la manera que el framework esperaba; o sea que no solo bastaba con agregarle la anotación a la clase.

* Como por primera vez se levantó una aplicación web usando el metodo mas básico que es ejecutando ./startup.sh ubicado en el tomcat/bin y no desde alguna herramienta integrada al IDE que uso para desarrollar (que en este caso es Eclipse), apareció la necesidad de investigar como funciona para poder trabajar con un Debug incluido.
Concluye en que editando el archivo "catalina.sh" se puede habilitar el uso de debug sobre lo que se levanta en el Tomcat.