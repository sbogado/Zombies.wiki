# Entrega 2

## Casos de uso

![casos de uso entrega 2](https://cloud.githubusercontent.com/assets/3923762/25931355/38aac740-35e2-11e7-90f6-253960796792.png)

### Login/Registración

* Se ha modificado la manera en que se muestran los mensajes de validación de campos vacíos.
Antes se mostraban los mensajes por defecto de Primefaces al validar un campo requerido "required=true".
La solución fue agregar lo siguiente en cada campo:

requiredMessage="Mensaje de validación" 

* Se ha agregado una validación de email ingresado a la hora de registrarse. La validación se lleva a cabo
antes de que se llame al método del controlador ligado al evento de click del botón.
Para eso se usa un "Validator" propio de Primefaces, el cual se debe llamar de la siguiente manera:

<f:validator validatorId="emailvalidator"></f:validator>

"emailvalidator" es el nombre de referencia del validador encargado de la tarea.

![email validator](https://cloud.githubusercontent.com/assets/3923762/25932047/2cef46c0-35e6-11e7-9c4d-3b0060e6f18b.png)


### Selección de Misión

Al seleccionar misiones ahora te muestra si ya has completado esa misión con ese usuario.

## Arquitectura de Misión

Hasta el momento las misiones se representaban con una clase llamada "Mission", ésta contenía la lógica de los diferentes tipos de misiones existentes. Ahora se ha migrado a una jerarquía con forma de "Composite".
La idea de esto es poder generar misiones compuestas por varios tipos de misiones particulares para poder jugar con los objetivos a lograr.

![composite mission](https://cloud.githubusercontent.com/assets/3923762/25934206/dc49fece-35f2-11e7-87a1-cf7dc656ec6d.png)

## Nivel de Jugador

Se ha agregado nivel al jugador. Al conseguir cierta cantidad de experiencia por matar monstruos el jugador consigue subir de nivel el cual le brindará cierta cantidad de puntos de habilidad. Estos puntos de habilidad se podrán distribuir en diferentes aspectos del jugador para mejorarlos.




