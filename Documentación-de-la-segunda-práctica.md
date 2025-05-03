## Mejoras con respecto a la práctica 1

### En este primer apartado se detallan los aspectos que se desarrollaron durante la primera parte pero que, en esta segunda práctica, se han mejorado o cambiado.

- **Revisión de manejo de VTT's**. 

Los VTT's y el manejo que hacíamos de estos se ha mejorado, arreglando los bugs que teníamos al adelantar o retroceder un vídeo, ya que los goles / estadísticas no se actualizaban correctamente.
- **El aspecto visual se ha rehecho con el objetivo de mejorar la experiencia del usuario**. 

Aunque ahora no todos los componentes son visibles a la vez, tanto el video como los datos de partido se ven más grande, favoreciendo su clara comprensión.
- **Manejo de datos globales utilizando servicios**. 

Ahora el estado de la aplicación y las funcionalidades básicas se maneja mediante servicios ( Standalones ) por lo que se ha podido simplificar mucho el manejo de variables compartidas.
- **Añadidos videos de diferentes calidades**. 

Se han añadido diferentes calidades para los videos, aunque en la presentación de la práctica no estaba el selector visible ya que todavía no se creaban los videos cuando se cambiaba la calidad y aparecían errores. Ahora en la web aparece el selector de video y la funcionalidad correcta, permitiendo cambiar la calidad de ambos videos en 720p, 1080p y 4k, siendo por defecto 1080p.

- **Videos sincronizados**

Ahora los videos de cada usuario se sincronizan mediante un reloj interno del servidor. Cuando un cliente inicia la aplicación o cambia de video hace una llamada HTTP al servidor para que este le devuelva el momento exacto en el que tiene que poner el video para sincronizarse, lo que activa todas las cues de los VTT's. Esta forma es una manera sencilla de resolver problemas de sincronización aunque nos obliga a no dejar que un usuario modifique el video ( excepto el volumen )

- **Pantalla de carga**

Esta es una incorporación posterior a la presentación. Se ha añadido una pantalla de carga cada vez que el usuario modifica un video ya sea cambiando la calidad o cambiando el partido para mejorar la experiencia de usuario ya que nos dimos cuenta de que cuando el video tarda en cargar ( cosa que en local no suele pasar pero en el servidor es más común ) aparece un pequeño desplazamiento en el contenido ( la métrica CLS de Google ).

## Nuevas funcionalidades añadidas con respecto a la práctica 2

### En este apartado se van a detallar los resultados de esta segunda práctica junto con la forma en que se han conseguido.

- **Información de jugadores en tiempo real**. 

Para implementar la IA Online, se ha recurrido a implementar el componente de lineup ( alineaciones ). La funcionalidad de este es mostrar las equipaciones de cada equipo en base al video que se está mostrando. El usuario, entonces, podrá seleccionar el número de cualquier jugador y le aparecerá la información del mismo como un modal que se sobrepone al componente. 

El modelo de IA utilizada ha sido el gpt-4o-mini-2024-07-18 que en peticiones sencillas funciona bastante bien y es sencillo de utilizar gracias a la librería "openai". Se ha utilizado esta por su buena velocidad y porque nos permitía pasarle la estructura del objeto que queremos de vuelta ( todos los modelos de openAI a partir del 4 permiten esto, similar a ollama pero no queríamos cargar al cliente con todo el trabajo ).

- **Uso de WebSockets para ver los datos en el móvil**. 

A partir de ahora, en la cabecera de la web, aparecerá la opción de crear una sala, lo que dará al usuario un código de habitación. Desde otro navegador móvil se podrá usar este código para unir a ambos usuarios a una sala de visualización conjunta. Cuando ambos sean avisados de que la habitación esta llena, al que creó la sala se le redirigirá al desktop.html, que mostrará solo la cabecera y el video mientras que al usuario que se unió se le muestran los datos del partido. Para poder gestionar estos eventos se utiliza la librería de "socket.io" y el servicio de event.service.js que redirige los eventos en función de si se está en una sala de visualización o no, con lo que conseguimos evitar el sobrecoste de usar sockets cuando el usuario no está en una sala.

Por otro lado, el componente de votaciones se ha rehecho para que funcione entre navegadores. Ahora el servidor gestiona los votos según el video y cada vez que se actualiza envía a todos los sockets una notificación para que se actualicen y muestren el total de votos, por lo que todos los clientes acaban viendo las mismas votaciones. Para esta segunda entrega no existe mayor funcionalidad en las votaciones, pero se pretende sincronizar las votaciones con el video por lo que los usuarios recibirán una alerta de si el equipo por el que han votado ha ganado o no. No se incluye para esta parte pues hay que refactorizar el modo en el que se trata con el componente de votaciones y el servidor.