# Descripción de las clases


* Clase Pokémon: Clase principal que se llama a sí misma contando con todos sus atributos como lo es el nombre, tipo, hp, ataque, defensa, nivel y xp; llevando acabo con sus métodos locales.

* Clase Excepciones: Clase iniciada en caso de que el usuario introduzca valores no admitidos que generen errores.
***


# Descripción de sus funciones


* Almacenar oponentes: Sirve para almacenar a todos los nombres de los oponentes contenidos en un json a una lista para así elegir uno de manera aleatoria llamando sus características de dicho oponente.

* Barra vida: Sirve para que durante los duelos, el usuario pueda visualizar la vida de cada pokémon en pantalla que se actualiza por cada ataque realizado.

* Pelear: Una vez definido el oponente aleatorio, se imprimirá su nombre en pantalla, esperando a que el usuario decida hacer alguno de los tres ataques posibles (Fuerte, Medio y bajo), cada ataque cuenta con su debido riesgo en batalla, si se desea utilizar un ataque fuerte, la suerte es quien decidirá que tanto daño hará al oponente, pudiendo realizar un ataque que quite bastante vida al oponente o por el contrario, haber realizado un ataque bastante débil quitando muy poca vida al oponente; con el ataque medio, existirá riesgo al igual que el ataque fuerte, pero este será menos, y por último, el ataque débil, es el que menos riesgo tiene al estar en batalla, pero también el que menos daño realice. 

* Guardar historial: Crea un nuevo archivo Json en el cual se guardarán las características numéricas de cada pokémon que tras cada batalla se actualizará automáticamente.

* Modificar stats: Una vez realizada una batalla, esta función abrirá el archivo Json y realizará cambios acorde al resultado final de dicha batalla, si el usuario ha podido vencer al oponente, sumara 30 de experiencia al pokémon, si por el contrario el usuario pierde la batalla, tan solo sumará 10 de experiencia; Una vez el usuario haya tenido varias batallas y logre conseguir 60 de experiencia con cualquier pokémon, este subirá de nivel, mejorando sus estadísticas que son la vida, su defensa y su ataque; se guardará el Json y se cerrará automáticamente. 

* Guardar pokémon: Una vez el pokémon sea atrapado, se guardarán todas sus estadísticas en el archivo Json.

* Imprimir gráfica: Acorde a las estadísticas obtenidas en el Json, se muestra en pantalla la gráfica de la información deseada.

* Menú principal: Es la impresión en pantalla cada que inicie el programa para que el usuario pueda acceder a la opción que deseé.

* Atrapar pokémon: Función que sirve para que el usuario pueda interactuar con los pokémones que se encuentren en la base de datos pudiendo atraparlos; con tan solo introduciendo el nombre de el pokémon elegido puede obtenerlo, el programa verificará que el pokémon no haya sido atrapado con anterioridad, de ser así se imprimirá en pantalla una alerta de que ya lo había atrapado con anterioridad; En caso de el pokémon que sea nuevo, se tomaran todos sus datos del pokémon elegido e inicializandolo en el nivel 1, imprimiendo en pantalla que pudo capturarlo.

* Limpiar pantalla: Mediante esta función, se verificará que sistema operativo tiene el usuario, acorde al sistema operativo se limpiará la pantalla para una mayor legibilidad.

* Pausar: Sirve para que el programa sea detenido y el usuario pueda leer los datos con su debido tiempo, introduciendo la tecla "Enter" podrá continuar.

* Estadísticas: Pide al usuario que ingrese el nombre de del pokémon, y una vez seleccionado este, se abre un archivo Json que cuenta con el historial de todas las batallas en las que ha participado el pokémon.

* Mostrar pokémones: Obtiene del archivo Json todos los pokémones junto a sus características, las itera de manera ordenada para que cuando el usuario ingrese a la opción 1 del menú, pueda visualizar a los pokémones con loas cuales puede interactuar.

* Duelo: Una vez sea elegido el duelo entre pokémones, se imprimirán en pantalla todos los ya capturados, el usuario podrá regresar al menú principal o iniciar la batalla, de ser iniciado el duelo, 

* Verificar carpeta: Sirve para verificar que la carpeta data exista (carpeta que contiene la base de datos completa de todos los pokémones, así como los archivos Json, en caso de que no exista, la crea.

* Cargar pokedex: Una vez se haya verificado que la carpeta existe, intentará leer la base de datos que contiene a todos los pokémones con los que se puede interactuar, en caso de que la base de datos no haya sido localizada de manera correcta, se descargará directamente del repositorio.

* Guardar Json: Sirve para la creación y modificación de todos los pokémones que se atrapan o ya hayan sido atrapados en el archivo Json, almacenándose de una manera legible junto a todas sus características.

* Cargar Json: Lee los datos del archivo Json guardándolos en una variable como diccionario para su debido uso posterior.

* Guardar Json todos: Genera un nuevo archivo Json que contiene a todos los pokémones de la base de datos, almacenándolos de forma ordenada. 

* Cargar Json todos: Lee el archivo Json generado con todos los pokémones para su uso posterior. 

* Crear historial: Crea un nuevo archivo Json ordenado en el cual se guarda toda la información del diccionario que se usará posteriormente.

* Cargar historial: Abre el Json que contiene todo el historial y lo lee.

***
# Descripción de las bibliotecas de Python utilizadas


* Pandas: Biblioteca derivada de Numpy que sirve para la obtención, manipulación y análisis de datos.

* Json: Biblioteca basada en texto estándar para una representación de datos estructurados.

* Os: Permite acceder a funcionalidades que son dependientes del sistema operativo.

* Ssl: Sirve para la verificación de certificados de URL.

* Io: Permite abrir y cerrar archivos.

* Random: Contiene funciones que están relacionadas para obtener valores aleatorios.

* Numpy: Biblioteca que da soporte a la creación de vectores y matrices.

* Time: Contiene funciones relacionadas a la medición y manejo de tiempo para una mayor legibilidad.

* Matplotlib: Permite la generación de gráficos a partir de datos obtenidos en listas.