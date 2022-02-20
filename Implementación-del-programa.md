# Descripción de las clases


Clase Pokémon: Clase principal que se llama a sí misma contando con todos sus atributos como lo es el nombre, tipo, hp, ataque, defensa, nivel y xp; llevando acabo con sus métodos locales.

Clase Excepciones: Clase iniciada en caso de que el usuario introduzca valores no admitidos que generen errores.
***



# Descripción de sus funciones


Almacenar oponentes: Sirve para almacenar a todos los nombres de los oponentes contenidos en un json a una lista para así elegir uno de manera aleatoria llamando sus características de dicho oponente.

Barra Vida: Sirve para que durante los duelos, el usuario pueda visualizar la vida de cada pokémon en pantalla que se actualiza por cada ataque realizado.

Pelar: Una vez definido el oponente aleatorio, se imprimirá su nombre en pantalla, esperando a que el usuario decida hacer alguno de los tres ataques posibles (Fuerte, Medio y bajo), cada ataque cuenta con su debido riesgo en batalla, si se desea utilizar un ataque fuerte, la suerte es quien decidirá que tanto daño hará al oponente, pudiendo realizar un ataque que quite bastante vida al oponente o por el contrario, haber realizado un ataque bastante débil quitando muy poca vida al oponente; con el ataque medio, existirá riesgo al igual que el ataque fuerte, pero este será menos, y por último, el ataque débil, es el que menos riesgo tiene al estar en batalla, pero también el que menos daño realice. 

Modificar stats:

Guardar pokémon:

Atrapar pokémon:

Estadísticas:

Duelo:

Verificar carpeta:

Cargar pokedex:

Guardar Json:

Cargar Json:

Guardar Json todos:

Cargar Json todos:



***
# Descripción de las bibliotecas de Python utilizadas


Pandas: Biblioteca derivada de Numpy que sirve para la obtención, manipulación y análisis de datos.

Json: Biblioteca basada en texto estándar para una representación de datos estructurados.

Os: Permite acceder a funcionalidades que son dependientes del sistema operativo.

Ssl: Sirve para la verificación de certificados de URL.

Io: Permite abrir y cerrar archivos.

Random: Contiene funciones que están relacionadas para obtener valores aleatorios.

Numpy: Biblioteca que da soporte a la creación de vectores y matrices.

Time: Contiene funciones relacionadas a la medición y manejo de tiempo para una mayor legibilidad.

Matplotlib: Permite la generación de gráficos a partir de datos obtenidos en listas.