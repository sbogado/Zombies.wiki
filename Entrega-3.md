# Entrega 3

## Casos de Uso

![casos de uso entrega 3](https://cloud.githubusercontent.com/assets/3923762/26747485/744f8064-47cc-11e7-8b7d-7188841d1a19.png)

## Cosmética: Editor de Habilidades de Jugador

Se ha cambiado levemente la manera en que se muestra el panel de distribución de puntos de habilidad del jugador

## Juego con escenario cambiado

El jugador verá reflejado nuestros cambios desde el editor de escenario en su juego.

## Edición de escenario

Se agregó un botón al lado del botón de "Jugar" llamado "Editor de Mapa".
Al presionar este botón se abrirá una ventana muy parecida a la del juego donde se podrá a comenzar
a generar un escenario.
Por el momento este escenario será único, o sea que cada vez que ingresemos al editor se editará el escenario
que venimos generando y se guardarán los cambios sobre él. Esto es porque todavía no existe una selección de escenario a editar.

Se usará al mismo personaje del juego para movernos sobre todo el terreno que se desee.
Este personaje ahora tiene diferentes opciones de "juego" relacionados a interacciones de usuario. En un principio tendrá las siguientes:

* W,A,S,D - Son las teclas de movimientos como en el juego mismo (arriba, izq, abajo, derecha).
* CTRL + S - Se guarda el escenario generado hasta el momento.
* CTRL + Z - Se deshace el último componente generado.
* Click Derecho del Mouse - Con éste se abre un pequeño menú el cual nos indicará que teclas presionar para realizar diferentes acciones. Estas acciones son las que generan diferentes componentes dentro del escenario.
Al seleccionar una opción, el jugador cambiará automáticamente de posibles acciones a realizar como un Strategy.
Las estrategias son clases que extienden de "KeyController", entonces el jugador va cambiando de "KeyController" según se desee. 
Las acciones disponibles son: 

* H - Da la posibilidad de generar una habitación.
* P - Da la posibilidad de generar puntos de habitación a otra habitación.
* B - Da la posibilidad de generar barricadas.
* M - Da la posibilidad de generar "Spot" de monstruos.

* ESC - se vuelve al estado del jugador como  cuando se inició el editor.

Dentro de estos "estados" del jugador también se puede guardar el escenario.

### Habitaciones

Al generar el editor de escenarios surgió la "casi obligación" de cambiar la manera en que el personaje tenía delimitado su territorio. Anteriormente el jugador podía moverse hasta que una pared se lo impida, la cual requería que se generen al menos cuatro paredes por habitación ( más si la habitación tenía salidas lo que hacía que se dividiera la pared de la salida en dos).
    A su vez, los monstruos que persiguen al personaje se basan en qué habitación están ubicados y en cual está el personaje. Una vez sabido esto, buscan el camino entre las dos habitaciones y lo recorren.
Si podemos hacer que el personaje no "se meta" dentro de una pared también podemos hacer que no salga.
Ahora los límites del personaje están atados a los de las habitaciones que lo contienen. Los monstruos usan estas mismas habitaciones para su búsqueda. Se redujeron detecciones de "colisiones" contra objetos.

Para crear una habitación solo se necesitarán dos "clicks" del botón Izquierdo sobre dos puntos del escenario.
Hay que tener en cuenta de "unir" las habitaciones ya que el personaje no podrá avanzar de una a otra.

**Al terminar se generará una instancia de la clase Room**.

### Puntos de Habitación

Cada habitación contendrá o no puntos hacia otra habitación, entendiendo como puntos a coordenadas X e Y del escenario.
Estos puntos se usarán por los monstruos para ir de una habitación a otra. Básicamente, es el algoritmo de búsqueda de jugador que poseen.

Para generar estos puntos primero se deberá seleccionar dos habitaciones usando "clicks" izquierdo del mouse. Luego usando el mismo botón se podrán seleccionar puntos en cualquier lugar del escenario. Cabe destacar que un monstruo usará los puntos en el orden en el que los seleccionamos.
Usando la tecla **BACKSPACE** podremos deshacer selecciones de puntos y habitaciones.  

**Al terminar se generará una instancia de la clase PointsToRoom dentro de la instancia de Room que seleccionamos.**

### Barricadas

Las barricadas siguen siendo las mismas de siempre. En este editor se podrá cambiar de "Barricada Frontal" a "Barricada Lateral" presionando "clicks" izquierdo del mouse siendo "Horizontal" y "Vertical" respectivamente.
Para ubicar definitivamente la barricada se presionara la tecla ENTER.

**Al terminar se generará una instancia de la clase FrontBarricada y SideBarricade.**

### Spot de Monstruo

Al comenzar cada juego se puede observar que los monstruos vienen desde diferentes direcciones. Estas ubicaciones están representadas ahora por Spots los  cuales indican el punto de "partida" de un monstruo y el puntos donde comenzará a atacar (si este punto no está contenido dentro de una habitación el monstruo no sabrá cómo encontrar al jugador).

Para generarlo solamente hacen faltan dos "clicks" izquierdo del Mouse sobre los puntos de inicio y ataque.

**Al terminar se generará una instancia de la clase MonsterSpot.**

### Escenario

Una vez tengamos todos nuestros componentes en escena y presionamos las teclas de guardado, se generará un escenario conteniendo a todos ellos. 

**Al terminar se generará una instancia de la clase Stage.**

![stage diagrama clase](https://cloud.githubusercontent.com/assets/3923762/26749087/2dcc8c40-47db-11e7-9ce0-f1aef6da7dca.png)