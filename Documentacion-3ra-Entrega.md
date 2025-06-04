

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