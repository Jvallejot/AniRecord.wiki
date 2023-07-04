# Análisis

## Requisitos estructurales

 * Añadir lista: el servicio permite clasificar los títulos en listas creadas por el usuario.
 * Añadir a favs: el servicio añade un título a la lista de favoritos.
 * Almacenar progreso de visionado de serie: el usuario puede indicar el progreso de una serie.

## Requisitos no estructurales

 * Eliminar lista: permite eliminar las listas creadas por el usuario para organizar sus series.
 * Editar lista: permite editar las características de una lista creada por el usuario.
 * Eliminar serie de lista: permite eliminar una serie de una lista del usuario.
 * Modificar visionado de serie: permite modificar el progreso de una serie.
 * Modificar banderas de serie: Añadir/Eliminar serie de favoritos y pendientes.
 * Buscar por título: permite buscar series por título.
 * Detalle de serie: el usuario podrá acceder a toda la información detallada de cada serie, autor, doblador, series relacionadas, género, personaje, etc a través de las pantallas de inicio, de una lista personalizada o del buscador.
 * Lista de actores de voz: Permite consultar la lista de actores de voz que participan en la serie.
 * Lista de personal: Permite consultar la lista de personal de voz que participan en la serie.
 * Detalle de actor de voz: permite al usuario consultar información del actor de voz, así como ver la lista de títulos en los que ha trabajado.
 * Detalle de personal: permite al usuario consultar información relacionada con el personal, así como ver la lista de títulos en los que ha trabajado.
 * Consultar lista: el usuario puede listar las series dentro de sus listas personalizadas.

## Modelo de datos

Se deja constancia en este apartado de la descripción de los modelos utilizados en el desarrollo de la actividad.

 * Conexión con personaje: utilizado para relacionar a los personajes con sus actores, guarda id y nombre del actor, nombre e imagen del personaje
 * Modelo de lista: guarda id y nombre de las listas creadas por el usuario.
 * Detalle de serie: guarda toda la información necesaria para pintar el detalle de una serie (id, titulo, cover, descripción, valoración, episodios, temporada, estado, año…)
 * Modelo de serie para lista: guarda los atributos de una serie que son necesarios para su mínima representación en una lista (id, nombre y cover)
 * Modelo para listas de Staff (persona que trabaja en el desarrollo de una serie): modelo que se usa para representar a personajes del Staff de la serie en una lista
 * Detalle de Staff: información completa del personaje del Staff que participa en una serie
 * Modelo de Staff para lista de series en las que participa: puede resultar un poco confuso con los anteriores, este modelo se utiliza para crear el histórico de series en las que esta persona participa
 * Detalle deActor de voz: información sobre el actor de voz de un personaje (id, nombre, foto, personaje que hace, imagen del personaje, detalles del rol)
 * Modelo de Actores de voz para lista: información de un actor de voz para visualizar el histórico de series en las que participa

Entidades para Room:

 * Serie: modelo para guardado en Room con id, nombre, cover, progreso y si es favorito, de forma que no haga falta recuperarlo de la api si está insertado en una lista (custom/favoritos/pendiente)
 * Lista de series: posee un nombre y un id para guardar en Room.


