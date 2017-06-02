# Entrega 3

## Casos de Uso

![casos de uso entrega 3](https://cloud.githubusercontent.com/assets/3923762/26747485/744f8064-47cc-11e7-8b7d-7188841d1a19.png)

## Cosmética: Editor de Habilidades de Jugador

Se ha cambiado levemente la manera en que se muestra el panel de distribución de puntos de habilidad del jugador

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
Al seleccionar una opción, el jugador cambiará automáticamente de posibles acciones a realizar.
Las acciones disponibles son: 

* H - Da la posibilidad de generar una habitación.
* P - Da la posibilidad de generar puntos de habitación a otra habitación.
* B - Da la posibilidad de generar barricadas.
* M - Da la posibilidad de generar "Spot" de monstruos.
