# Entrega 1

## Nuevos casos de uso:

### Casos de uso

![casos de uso entrega 1](https://cloud.githubusercontent.com/assets/3923762/25784050/4ba25504-333d-11e7-8a78-b2c178701ad2.png)

### Login/Logout

El usuario podrá presionar el botón login y se abrirá un formulario.
En éste debe completar Nombre de usuario y Contraseña. Si el usuario existe con esos datos
se obtendrá un User junto con un Player asociado.
Este Player representa el estado del jugador a lo largo de su historia dentro del juego.

### Registración

Cada nueva persona que quiera jugar necesitará tener un usuario. Esto ya se puede lograr tocando el botón de registración y llenando una ventana emergente. La ventana se debe llenar con Nombre de usuario, Contraseña, Contraseña Repetida e Email. Si las contraseñas coinciden y el nombre de usuario ya no fué ocupado por alguien mas, se generará un nuevo User.

### Misiones

Se agregó en la vista un selector de misiones que contiene una descripción y una imagen. Al seleccionar una misión automáticamente se asigna la misma al juego. Únicamente después de seleccionar una misión y estar logueado se podrá entrar al juego ( ya que ahora está ligado a la misión).
Una vez dentro del juego, se verificará constantemente cuando la misión se ha completado y así ganar el juego.
Esta misión, por ahora, puede poseer dos condiciones:
1. Matar cierta cantidad de monstruos.
2. Sobrevivir determinada cantidad de tiempo.

También pueden estar los dos requisitos al mismo tiempo.
La idea es que al terminar las misiones se gane algo que ayude al Player a progresar, cosa que todavía no está implementada.

Una vez se completa la misión, el juego te indica que ganaste y puedes volver a la página principal para seleccionar otra misión y seguir jugando.
En caso de morir, el juego te indica que perdiste y puedes volver a seleccionar misiones.




 