# Entrega 1

## Nuevos casos de uso:

### Casos de uso

![casos de uso entrega 1](https://cloud.githubusercontent.com/assets/3923762/25784050/4ba25504-333d-11e7-8a78-b2c178701ad2.png)

### Login/Logout

El usuario podrá presionar el botón login y se abrirá un formulario.
En este debe completar Nombre de usuario y Contraseña. Si el usuario existe con esos datos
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

## Arquitectura

Se han agregado nuevas tecnologías para poder persistir datos de nuestro juego. Estas tecnologías son Spring y Hibernate. Usando Spring podemos inyectar cómodamente un EntityManager en nuestro nuevo DaoGenericImpl, que es el que contiene lógica de persistencia genérica como "update","remove","create","genericSearchAll".
Extendiendo esto tenemos nuevos "Daos" para manejar las recientemente agregadas clases Player,Mission y User.
Estos "Daos" son DaoPlayer y DaoPlayerImpl, lo mismo para las demás clases.
    A su vez se agregaron Servicios para mantener la lógica externa a la persistencia, y que sirva de comunicación entre nuestra aplicación Web y nuestra capa de persitencia.
    Las clases del modelo recien mencionadas como "Player" se interpretan por Hibernate mediante anotaciones como @Entity y las propias que mapean cada campo de una entidad como @Column.
    Los "Daos" se marcan con @Repository y los "Services" se marcan con @Service. Esto hace que Spring genere "Beans" de ellos para poder inyectarlos donde se deseen. Junto a esto, está la lógica de manejo de "Beans" de Primefaces.
    Para generar un "Bean" desde Primefaces se usa la anotación @ManagedBean; esto hace que un controlador forme parte del contexto de primefaces y así poder comunicarse con la vista.
    Una vez el controlador esté dentro del contexto puede llamar beans propios del contexto de Spring asignando a una propiedad la anotación @ManagedProperty. Esto se puede lograr usando un intermediario propio de Spring llamado SpringBeanFacesELResolver, que logra comunicar "Beans" generados entre ambas partes.


![arquitectura completa](https://cloud.githubusercontent.com/assets/3923762/25548770/783f7c04-2c44-11e7-9025-89b139696e02.png)

### Arquitectura Misiones

Las misiones fueron pensadas como el contador de muertes de monstruos de la prueba de concepto, usando Observer. Se crearon nuevas interfaces representado Observers y Subjects: TimeObserver, TimeSubject, MonsterObserver, MonsterSubject.
La idea de estos es hacer implementar estas interfaces a los sujetos que queremos inspeccionar en caso de los "Subject" y a las misiones en caso de los "Observers". Para que nuestra mision pueda llevar la cuenta de cada muerte necesitamos asignarle a los "Monstruo" un MonsterSubject. Y para llevar la cuenta del tiempo transcurrido en el juego necesitamos asignarle a nuestra "ZombieScene" un TimeSubject, que es la que lleva la cuenta del tiempo dentro del juego. En cada ciclo estos "Subject" reportarán su estado a la misión y ésta calculará si la misión ha sido completada.

![arquitectura missions](https://cloud.githubusercontent.com/assets/3923762/25549342/a714da62-2c47-11e7-8027-26df5427bdb3.png)


 