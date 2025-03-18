### Autores: Sergio Gamundí Barrientos y Ramiro Martins

## Introducción
Este documento describe la arquitectura y funcionalidad de la aplicación desarrollada para la práctica, incluyendo los cambios implementados en este entregable.

## Descripción de la Aplicación
La aplicación es una plataforma interactiva que permite visualizar estadísticas y contenido multimedia sobre eventos deportivos. Está desarrollada utilizando Web Components, con integración de RxJS para la gestión de eventos asincrónicos.

## Estructura y Componentes
La aplicación se compone de varios Web Components, cada uno con una función específica:

header-component: Encabezado de la aplicación, que proporciona la navegación principal.
video-carrousel-component: Un carrusel de videos que muestra momentos destacados del evento.
goals-component: Un marcador en tiempo real que muestra los goles de cada equipo.
corner-component: Presenta estadísticas sobre los tiros de esquina.
poll-component: Encuestas interactivas que permiten a los usuarios votar sobre aspectos del evento.
stats-component: Un módulo que muestra diversas estadísticas del partido.
footer-component: Pie de página con información adicional.

## Flujo de Datos y Eventos
La aplicación utiliza RxJS para la comunicación entre componentes. Un Subject central gestiona los eventos de la aplicación:

Eventos de cambio de video: Cuando se selecciona un nuevo video en el video-carrousel-component, se actualizan las imágenes de los equipos en los componentes goals-component, stats-component y poll-component.
Eventos de gol: Capturados por goals-component, que actualiza el marcador en tiempo real.

## Generación de Subtítulos con Whisper de OpenAI
Para mejorar la accesibilidad y la experiencia del usuario, los subtítulos de los videos han sido generados utilizando Whisper de OpenAI, un modelo avanzado de reconocimiento automático de voz (ASR).



## Diseño y Estilos
El diseño de la aplicación está definido en styles.css, con un enfoque en flexibilidad y adaptabilidad:

Diseño responsivo: Se utilizan grid-template-columns y grid-template-rows para organizar los componentes en diferentes tamaños de pantalla.
Colores y temas: Predomina un fondo oscuro (#181c14) con acentos en blanco y tonos neutros para mejorar la legibilidad.
Efectos visuales: Se emplean sombras y bordes redondeados (border-radius) para un diseño moderno.

## Servidor
La parte de servidor está desarrollada con Node 22 y ExpressJS para facilidad y rapidez de despliegue. En esta primera práctica el servidor solo sirve al cliente de todos los archivos necesarios para ejecutar el contenido y no cumple ninguna función extra, por lo que sirve de manera estática todo lo que se encuentra en la carpeta public.