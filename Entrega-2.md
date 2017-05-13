# Entrega 2

## Casos de uso

![casos de uso entrega 2](https://cloud.githubusercontent.com/assets/3923762/26023738/65b52e52-3799-11e7-90d4-db90f704e67a.png)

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

* Ahora al terminar una registración, RegistrationCtrl es el encargado de asignar valores por defecto de las diferentes habilidades del personaje. Estos valores por defecto están contenidos dentro de la clase Player como valores státicos. Probablemente en un futuro eso se levante de un archivo de configuración o de la misma base de datos.

### Selección de Misión

Al seleccionar misiones ahora te muestra si ya has completado esa misión con ese usuario.
Para esto se implementó una nueva clase intermedia a Player y Mission llamada PlayerMission.
Esto se hizo para relacionar un jugador con una misión y, además, se aprovechó para guardar el estado
entre ellos.
La relación entre ellos está armada de la siguiente manera:
* Player conoce muchos PlayerMission
* PlayerMission conoce a una Mission.


![playermission](https://cloud.githubusercontent.com/assets/3923762/26025974/eff6b002-37c8-11e7-8471-da0a665ebe7f.png)


## Mejora de Habilidades del Personaje

Se agregó una nueva funcionalidad que permite al usuario usar los puntos ganados por subir de nivel de habilidad. Estos puntos se pueden distribuir en diferentes características como la puntería o la velocidad de movimiento. Estas características mejoradas se verán directamente reflejadas dentro del juego en su próxima misión.
Para lograr esto se extendió un poco mas la clase "Player" con características y un dato llamado "skillPoints" que representa la cantidad de puntos restantes de habilidad para distribuir.
Los puntos que consigue el personaje están ligados al nivel que alcanza y para llegar a un nuevo nivel necesita adquirir experiencia matando monstruos, la cual también está ligada a cada nivel en particular.
Que esté ligado significa que el propio nivel decidirá cuánta experiencia o cuántos puntos de habilidad de consiguen.
El nivel está representado por una clase llamada "PlayerLevel" la cual estará contenida dentro del Player.
La manera en que un Player sabe cuando cambiar de un PlayerLevel a su siguiente queda delegado en el servicio PlayerServiceImpl.

![custom update player service](https://cloud.githubusercontent.com/assets/3923762/26023927/55c225aa-379d-11e7-9f11-7e080f3db069.png)

* Relacion Player y PlayerLevel

![playerlevel](https://cloud.githubusercontent.com/assets/3923762/26024355/f2ed25f2-37a5-11e7-858b-da9432463787.png)

### Observador de Experiencia

Así como el contador de muerte, también se hizo el sumador de experiencia por muerte de monstruo.
A cada monstruo se le pasa un observador que espera el aviso de muerte. Por cada aviso de muerte el observador sumará cierta cantidad de experiencia dependiendo del monstruo que le avise. Esta experiencia se acumula en el observador y se atribuye al jugador una vez este último haya completado la misión. En caso de morir se desechará toda la experiencia acumulada. 

![expobserver](https://cloud.githubusercontent.com/assets/3923762/26024322/8225c9dc-37a5-11e7-9267-a64b04c528e8.png)


Como se puede ver surgió la necesidad de generar un Observer en común entre todos los que esperan el aviso de muerte de un monstruo. Estas clases son MonsterKilledObserver y MonsterKilledSubject.