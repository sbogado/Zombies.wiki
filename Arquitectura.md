# Arquitectura

## Resumen de arquitectura del juego

En el siguiente gráfico se podrá ver, a grandes rasgos, cómo se compone el juego con el que contamos para este trabajo.

![diagrama zombies](https://cloud.githubusercontent.com/assets/3923762/25067919/42195a30-2228-11e7-917e-77f298d1a6db.png)

Solamente se agregaron tres ejemplos de componentes pero existen muchos mas como Bala o Barricada.
El método actualizar de una escena es llamado por el juego en cada ciclo de un while que perdura hasta que el usuario decida dejar de jugar.

## Arquitectura de Persistencia

Se han agregado nuevas tecnologías para poder persistir datos de nuestro juego. Estas tecnologías son Spring y Hibernate. Usando Spring podemos inyectar cómodamente un EntityManager en nuestro nuevo DaoGenericImpl, que es el que contiene lógica de persistencia genérica como "update","remove","create","genericSearchAll".
Extendiendo esto tenemos nuevos "Daos" para manejar las recientemente agregadas clases Player,Mission y User.
Estos "Daos" son DaoPlayer y DaoPlayerImpl, lo mismo para las demás clases.
    A su vez se agregaron Servicios para mantener la lógica externa a la persistencia, y que sirva de comunicación entre nuestra aplicación Web y nuestra capa de persitencia.
    Las clases del modelo recien mencionadas como "Player" se interpretan por Hibernate mediante anotaciones como @Entity y las propias que mapean cada campo de una entidad como @Column.
    Los "Daos" se marcan con @Repository y los "Services" se marcan con @Service. Esto hace que Spring genere "Beans" de ellos para poder inyectarlos donde se deseen. Junto a esto, está la lógica de manejo de "Beans" de Primefaces.
    Para generar un "Bean" desde Primefaces se usa la anotación @ManagedBean; esto hace que un controlador forme parte del contexto de primefaces y así poder comunicarse con la vista.
    Una vez el controlador esté dentro del contexto puede llamar beans propios del contexto de Spring asignando a una propiedad la anotación @ManagedProperty. Esto se puede lograr usando un intermediario propio de Spring llamado SpringBeanFacesELResolver, que logra comunicar "Beans" generados entre ambas partes.


![arquitectura completa](https://cloud.githubusercontent.com/assets/3923762/25548770/783f7c04-2c44-11e7-9025-89b139696e02.png)

### Arquitectura Contador de Monstruos Muertos

Esta parte se tuvo que desarrollar usando un patron de diseño llamado Observer que trata de dos partes:
* El observador, el cual es el que estará a la espera de alguna clase de señal para realizar una accion.
* y el sujeto, que es el que dará la señal.

En este caso particular nuestro sujeto sería una clase llamada Monstruo que representa a los monstruos en general; y el observador es un componente visual que al recibir una señal de muerte de un Monstruo mostrará el contador actualizado después de incrementarse en uno.
Luego el trabajo de reflejar el cambio visual en el juego ya venía resuelto desde antes. Lo que se agregó
fue al observador como componente del juego para que lo tenga en cuenta; a este componente se le llama Label.

![Observer monstruos muertos](https://www.gliffy.com/go/share/image/sr6gk1ho285vj1o4fdm9.png?utm_medium=live-embed&utm_source=custom)


### Arquitectura Misiones

Las misiones fueron pensadas como el contador de muertes de monstruos de la prueba de concepto, usando Observer. Se crearon nuevas interfaces representado Observers y Subjects: TimeObserver, TimeSubject, MonsterObserver, MonsterSubject.
La idea de estos es hacer implementar estas interfaces a los sujetos que queremos inspeccionar en caso de los "Subject" y a las misiones en caso de los "Observers". Para que nuestra mision pueda llevar la cuenta de cada muerte necesitamos asignarle a los "Monstruo" un MonsterSubject. Y para llevar la cuenta del tiempo transcurrido en el juego necesitamos asignarle a nuestra "ZombieScene" un TimeSubject, que es la que lleva la cuenta del tiempo dentro del juego. En cada ciclo estos "Subject" reportarán su estado a la misión y ésta calculará si la misión ha sido completada.

![arquitectura missions](https://cloud.githubusercontent.com/assets/3923762/25549342/a714da62-2c47-11e7-8027-26df5427bdb3.png)

### Mission como Composite

Las misiones están implementadas usando el patron de diseño Composite de la siguiente manera:

![composite mission](https://cloud.githubusercontent.com/assets/3923762/25934206/dc49fece-35f2-11e7-87a1-cf7dc656ec6d.png)

### Pantalla Principal Web

La parte web está implementada usando un framework llamado Primefaces. Este requiere que definamos archivos con extensión .xhtml para definir dentro lo que se mostrará al usuario.
La primer pantalla que se ve cuando se ingresa a la dirección web del juego está contenida en un archivo llamado index.xhtml.
    En index está contenido el botón para iniciar el Juego. El botón llama a un controlador llamado "GameStarterCtrl" el cual contiene la lógica para iniciar el juego mas o menos con el siguiente código:

"new DesktopGameLauncher(new Zombies()).launch();"

"new Zombies()" genera una instancia de nuestro juego al cual le asignamos los "Observers" que se mencionaron anteriormente y el "Player" que tiene asociado el usuario.
Este botón solo se podrá ver si se ha seleccionado una "Misión", y solo responderá exitosamente si el usuario está logueado; ya que el usuario tiene asociado a su jugador el cual necesita para ir guardando su progreso.

 Además en el index.xhtml se llaman a inclusiones de otros archivos .xhtml, mediante un tag <ui:include>,  que contienen la visualización para cada caso de uso extra que se agrega.

* missions-selector.xhtml: esta vista contiene el "carousel" de misiones que puede seleccionar el usuario.
Es manejado por "MissionsCtrl" el cual contendrá la misión seleccionada hasta que la inicialización del juego lo requiera.

* skill-points-manager.xhtml: contiene los sumadores de puntos de habilidad para las diferentes características del jugador.

* login-header.xhtml: representa a la barra superior de la pantalla principal. Contiene los botones de "Login", "Logout" y "Registración"

Dentro de login-header.xhtml se incluyen dos "dialogs", que son las ventanitas que aparecen al querer loguearse o registrarse. Estos "dialogs" son: dialog-login.xhtml y dialog-registration.xhtml.  
Dentro de dialog-loging.xhtml se llama a un controlador llamado "AuthenticationCtrl" que contiene la lógica de autenticación en un método llamado "saveOperation()" que se dispara tras presionar el boton "Login".
Lo mismo para el caso de dialog-registration.xhtml solo que se llama al controlador propio para esta "vista"  llamado "RegistrationCtrl".

## Diagrama User Interface

![arquitectura web](https://cloud.githubusercontent.com/assets/3923762/26024060/cb8bb1be-379f-11e7-974b-c022ff7ee4a1.png)

