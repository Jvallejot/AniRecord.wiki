# Patrones de Arquitectura

## Android "Clean Architecture"

Consiste en desglosar en tres capas la aplicación:
 * Capa de datos: Capa más interna compuesta por las distintas fuentes de datos, y sus repositorios.
 * Capa de dominio: Capa intermedia en la que cabe destacar los Casos de Uso. Clases en las que se desglosan cada una de las acciones específicas que se pueden realizar en la aplicación (realizar una búsqueda por nombre, alternar el estado de favorito de una serie, crear una lista, etc). También cabe destacar los modelos, que son clases de datos intermedias que contienen la información específica que los caso de uso debe retornar, desacoplando así la vista de la representación interna de los datos
 * Capa de UI: En esta capa se definen los componentes clásicos de las aplicaciones android, cómo Activity, Fragment y ViewModel

## MVVM

La intención del patrón Model-View-ViewModel es proporcionar una clara separación de preocupaciones entre los controles de la interfaz de usuario y la lógica de presentación. Esto se realiza dividiendo la capa de UI en 3 capas :
 * Vista: Responsable de definir la estructura, el diseño y la apariencia de lo que el usuario ve en la pantalla..
 * Modelo Vista: aísla la vista de las clases del modelo y permite que el modelo evolucione independientemente de la vista. El modelo de vista actúa como intermediario entre la Vista y el Modelo, y es responsable de manejar la lógica de la vista.
 * Modelo: implementación del modelo de dominio de la aplicación que incluye un modelo de datos junto con la lógica de negocio.

Las principales ventajas que obtenemos al utilizar este patrón de diseño son: el trabajo en
los componentes de forma simultánea e independiente, una IU fácil de rediseñar y la
posibilidad de realizar pruebas unitarias de forma aislada de los diferentes componentes.

## Repository

El patrón repositorio define un mediador entre la capa de dominio y el mapeo de datos
usando un interfaz de tipo colección para acceder a objetos del dominio.

## Observer

Este patrón de diseño de software define una dependencia del tipo uno a muchos entre objetos, de manera que cuando uno de los objetos cambia su estado, notifica este cambio a todos los dependientes. Se trata de un patrón de comportamiento (existen de tres tipos: creación, estructurales y de comportamiento), por lo que está relacionado con algoritmos de
funcionamiento y asignación de responsabilidades a clases y objetos.

Los patrones de comportamiento describen no solamente estructuras de relación entre objetos o clases sino también esquemas de comunicación entre ellos.
En definitiva, normalmente, se usará el patrón observador cuando un elemento quiere estar
pendiente de otro, sin tener que estar comprobando de forma continua si ha cambiado o no.
El patrón Observer ha sido utilizado para observar el comportamiento y los cambios de estado de los LiveData que se encuentran en el ViewModel para actualizar los datos que se están mostrando en el Controller: la lista de productos asignados como favoritos, las estanterías creadas por un usuario y los libros que estas contienen, los libros que añade un usuario a cada colección…

## Inyección de dependencias

Se ha utilizado inyección de dependencias mediante DaggerHilt para controlar las instancias de las diferentes clases de la aplicación. Esta librería permite de forma sencilla definir componentes con distintos ciclos de vida: de aplicación, como podrían ser las instancias de base de datos o cliente de api; actividad; o viewmodel. También permite de forma sencilla especificar la implementación concreta que se utilizará cuando las clases dependientes no lo especifican, usando una interfaz en su lugar.
