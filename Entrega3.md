### Modelo de datos de contenido
![Modelo de datos](https://github.com/MaxiTalenti/IngenieriaWeb/blob/master/Modelo%20de%20Datos.PNG?raw=true)
--

### Flujos de estados y páginas de contenido
**_Flujo de estados del contenido_**

![Flujo de estados del contenido](https://github.com/MaxiTalenti/IngenieriaWeb/blob/master/Flujo%20de%20estados%20de%20Eventos.PNG?raw=true)

Cuando se crea un evento éste se inicia en estado “Inhabilitado”, si la publicación se encuentra entre las x primeras creaciones del usuario el administrador debe de habilitar el evento, caso contrario pasará a estado “Habilitado” de forma automática.

Si un evento recibe más de x denuncias por parte de otros usuarios pasa a “Reportado”, el mismo puede volver a “Habilitado” por acción del Moderador. 

Un evento puede pasar a “Eliminado” por acción del mismo usuario o moderador. Y “Bloqueado” por el moderador en el caso de no ser una aplicación apropiada para el sitio.

**_Flujos de páginas para crear contenido_**

![Flujos de páginas para crear contenido](https://github.com/MaxiTalenti/IngenieriaWeb/blob/master/Crear%20Evento.PNG?raw=true)

**_Flujos de páginas para modificar contenido_**

![Flujos de páginas para modificar contenido](https://github.com/MaxiTalenti/IngenieriaWeb/blob/master/Editar%20Evento.PNG?raw=true)

**_Flujos de páginas para eliminar contenido_**

![Flujos de páginas para eliminar contenido](https://github.com/MaxiTalenti/IngenieriaWeb/blob/master/Eliminar%20Evento.PNG?raw=true)
