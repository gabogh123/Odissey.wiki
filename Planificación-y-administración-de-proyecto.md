### Lista de features e historias de usuario
Historias de usuario
* Como usuario quiero cargar la biblioteca para mostrar las canciones disponibles
* Como usuario quiero seleccionar cualquier canción para reproducirla
* Como usuario quiero pausar la canción para resumirla luego
* Como usuario quiero adelantar o atrasar la canción para búsqueda de parte especifica de la misma

Features
* Mostrar todas las canciones
* Mostrar información de las canciones
* Modo no paginación
* Mostrar uso de memoria


### Distribución de historias de usuario por criticalidad

![](https://github.com/gabogh123/Datos2/blob/master/User%20Stories.jpg)

* El primer user story, que implica cargar las librerías posee una criticalidad alta, ya que su uso es alto y es fundamental para el funcionamiento del programa

* El segundo, que implica la reproducción de las canciones también posee una criticalidad alta, debido a que es la parte principal del reproductor y si esto no es posible el usuario no puede hacer uso del programa.

* Como tercer user story, el conocer la informaci{on de las canciones tiene una criticalidad baja, porque a pesar de que su uso es alto y está en constante funcionamiento, el usuario podría seguir utilizando la aplicación sin conocer datos como el artista, el álbum y la fecha de creación de las canciones.

* Pausar y reanudar las reproducciones tiene una criticalidad media, ya que el programa seguiría funcionando de buena forma sin este, sin embargo es bastante utilizado y parte clave de los reproductores musicales.

* El quinto user story tiene como objetivo adelantar y atrasar las canciones a medida que el usuario lo desee; teniendo una criticalidad y un uso bajo, ya que no es tan importante y el usuario puede seguir utilizando el programa sin este.

* Como sexto user story, el conocer la memoria en tiempo real tiene una importancia baja, ya que sin esta el programa funciona de manera óptima, a pesar de esto este si tiene un uso alto porque se ejecuta durante todo el tiempo de funcionamiento de OdisseyRadio.

* Por último, el modo de pginación tiene una criticalidad baja, ya que no se utiliza de manera continua y el programa sigue cumpliendo sus funciones teniendo el infinite scrolling.

### Plan de iteraciones

![](https://github.com/gabogh123/Datos2/blob/master/plan%20iteraciones.jpg)

* Para la primera iteración del programa se procederá a realizar la posibilidad de cargar las librerías deseadas. Para esto será necesario realizar un lector de archivos .csv que ayude a parsear los valores y presentarlos en una tabla al usuario

* En la segunda iteración se realizará el reproductor. Este se realizará mediante la utilización de la clase QMedaiiaPlayer y  a partir de esta se procederán a crear funciones como reproducir, pausar, adelantar canción y definir el volumen. Además, para poder reproducir la canción deseada se deberá leer los elementos de las casillas que el usuario seleccione para escuchar

* Para la tercera y última iteración se realizará el manejo de la memoria, presentando el estado de uso de esta en todo momento de manera dinámica. Así mismo, se realizará el modo paginación que permitirá reducir la tabla de valores y pagina el programa para reducir la cantidad de memoria utilizada al momento. 

### Descomposición de cada user story
**Como usuario quiero cargar la biblioteca para mostrar las canciones disponibles**

* Crear ventana principal
* Diseño de la interfaz
* Implementación grafica de la biblioteca

**Como usuario quiero seleccionar cualquier canción para reproducirla**

* Administrar canciones por artista
* Funcionalidad reproducir media
* Selección de canción

**Como usuario quiero pausar la canción para resumirla luego**

* Manejo del tiempo de canción
* Implementación grafica del pausado

**Como usuario quiero adelantar o atrasar la canción para búsqueda de parte especifica de la misma**

* Funcionalidad adelantar o atrasar
* Implementación gráfica del slider
### Asignación de tareas a cada miembro del equipo
![](https://github.com/gabogh123/Datos2/blob/master/asignaci%C3%B3n%20user%20stories.jpg)