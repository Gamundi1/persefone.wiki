

# Introducción
Como parte de la tercera entrega,  hemos  llevado a cabo la integración del sistema de streaming adaptativo para los videos de nuestra pagina web. Esto implicó convertir los en múltiples resoluciones, asegurar su compatibilidad con los protocolos DASH y HLS, y generar los manifiestos necesarios para su correcta reproducción en entornos web.

Los comandos utilizados para todo el proceso fueron los proporcionados en clase y que aparecen en el aula digital. Aun así, se hicieron algunos ajustes tras identificar una configuración inicial incorrecta relacionada con los fps.

## Conversión del vídeo
Se partió de un archivo .mp4 a 50 fotogramas por segundo. El primer paso fue generar diferentes versiones del mismo vídeo en distintas calidades: 4K, 1080p, 720p y 360p. Además, se codificaron dos pistas de audio en 320 kbps y 128 kbps.

Durante esta etapa, se configuró el codificador de vídeo para insertar un keyframe cada segundo. Inicialmente se había utilizado -g 30, pero se corrigió a -g 50 y -keyint_min 50 al comprobar que el vídeo era de 50 fps. Este cambio fue necesario para garantizar la segmentación correcta y la compatibilidad con el empaquetado adaptativo.

## Empaquetado y generación de manifiestos
Con los vídeos y audios generados, se utilizó MP4Box para crear los manifiestos DASH (manifest.mpd) y HLS (manifest.m3u8). El empaquetado se realizó con segmentos de 4 segundos, ajustados a keyframes, siguiendo el perfil onDemand recomendado para vídeo bajo demanda.

El empaquetado se realizó en formato CMAF, que permite que todos los segmentos estén dentro de archivos .mp4 únicos con rangos de bytes. Esto reduce la fragmentación de archivos y mejora el rendimiento al reproducir desde el navegador.

## Cambios Adicionales
Como cambios adicionales , hemos llevado a cabo alguna mejoras estéticas como una pantalla de carga para amenizar los momentos de carga entre cambio de videos o carga inicial de la pagina , se eliminaron las flechas para cambiar entre videos y se introdujeron botones debajo del video , en los cuales se puede elegir que video (partido) ver , además de poder elegir el streaming por red blockchain

## Blockchain

Añadir un video por blockchain una vez teniamos toda la lógica de los videos adaptativos fue bastante sencillo. Para empezar utilizamos el servicio de live-peer ( https://livepeer.studio ). Usamos esta página ya que era muy sencilla de usar y no hacía falta añadir un wallet para ser usado. No ofrece tantas ventajas como Theta pero para cuando vimos las capacidades de este último ya teníamos el video publicado.

## Lógica dentro del código

Implementar los videos en código no supuso ningún problema ya que con el código publicado en Aula digital ya funcionaba bien y no tuvimos que cambiar nada. Ahora bien, cuando quisimos añadir que se pudiera cambiar la calidad de los videos y poder alternar entre automático o una calidad establecida, sí que tuvimos que modificar algunas cosas.
En el componente de **video** hemos eliminado cómo se generaba el video antes para añadir esta nueva forma:
![image](https://github.com/user-attachments/assets/f9143274-d4a8-4786-9843-0f4177e287c3)

Lo primero que verificamos es si el video es en diferido o no ya que seguimos usando el servidor para sincronizar los videos y simular que están en directo. En caso del video en blockchain quisimos que este fuese en diferido y que funcione como un video normal y no un directo. En este caso el video se carga mediante la librería de HLS usando la URL que nos devuelve live-peer ( la URL que se ha generado a partir del video es esta -- https://vod-cdn.lp-playback.studio/raw/jxf4iblf6wlsyor6526t4tcmtmqa/catalyst-vod-com/hls/76d75sdq2vzftaaz/index.m3u8 -- ) pero todo el resto se mantiene igual que el código dado en clase.

En cambio para las calidades si que tuvimos que hacer algunas modificaciones tanto en HLS como en DASH. Ambos las tratan de maneras diferentes. Con HLS por suerte fue sencillo porque el callbakc de la propia función de on te permite modificar los atributos y se puede cambiar el currentLevel ( -1 es automatico y de ahí en adelante son las diferentes calidades: 0 - 360p, 1 - 720p, ...). En cambio para dash hay que hacer más cambios. Lo primero es que si queires usar una calidad asignada teniamos que desactivar el autoSwitchBitRate para que no hiciera el típico blur cuando pierde calidad y luego teniamos que usar la función de setQualityFor que no te deja volver a la calidad automática una vez que has seleccionado una calidad como 720p. Por suerte esto no supone un problema ya que al cambiar de calidad volvemos a crear el componente.
 
