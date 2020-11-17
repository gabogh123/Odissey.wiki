**Descripción detallada de los algoritmos desarrollados**

* Para la creación del tableView fue necesario crear un modelo para definir la tabla de canciones por mostrar. A partir de la creación del modelo, es posible definir ciertos parámetros como cambiar los headers, cambiar la edición de las casillas y ordenar las columnas entre otros.

* Una vez definido el modelo, se permite cargar la librería y se realizó un algoritmo que cuenta la cantidad de filas y columnas en el archivo seleccionado. A medida que lee el archivo, identifica cuando hay "," y realiza un split en las filas o columnas segùn el estado del contador en ese momento.

* Para la creaciòn del reproductor se creó un player con la librería QMediaPlayer, la cual posee funciones propias como play, pause, stop entre otras. Una vez creado este, se procedió a crear botones en la pantalla principal que realizaran las dichas funciones.

* Para realizar el adelanto o atraso de la canción a partir del slider del progreso se conectó el player con la duración del audio a reproducir, y guardar esta variable para así poder determinar la duración y guardar la posición de manera dinámica de la canción para atrasarla y adelantarla según guste el usuario.

* Para averiguar la memoria en uso, se creo un método el cual lee un archivo ubicado en "/proc/self/stat" el cual contiene varios stats del proceso incluido el que nos importa(la memoria). Entonces se procede a leer el stat de memoria y lo almacenamos en un string. Luego con la ayuda de QTimer hacemos que cada dos segundos se ejecute el proceso para obtener el uso de la memoria en tiempo real;

* Para la paginación se implemento un método llamado loadPage() , un contador de la pagina actual y un flag paginate. El método hace posible la carga de la pagina dependiendo del numero actual de la pagina y el flag permite saber si se quiere cargar mediante paginación o no paginación. Esta ultima opción es posible cambiarla dentro de la interfaz. 

