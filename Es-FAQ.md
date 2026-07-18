# Preguntas frecuentes

## La barra de estado muestra "Controlador ViGEmBus no instalado"

Rodenstick necesita el controlador ViGEmBus para crear el mando virtual.
Instálalo desde las [releases oficiales](https://github.com/nefarius/ViGEmBus/releases)
(o vuelve a ejecutar el instalador de Rodenstick y marca la opción del
controlador) y reinicia Rodenstick.

## La Xbox Game Bar aparece al arrancar Rodenstick

Windows abre la Game Bar cuando detecta la conexión de un mando de Xbox — que
es exactamente lo que parece el mando virtual de Rodenstick. Desactívalo en
Configuración de Windows > Juegos > Xbox Game Bar: apaga *Permitir que el
mando abra Xbox Game Bar*.

## El stick no llega al tope en el borde de la pantalla

El rango máximo (por defecto 1000 píxeles desde el centro) puede ser mayor que
tu pantalla. En una pantalla 1080p solo hay 540 píxeles del centro al borde
superior, así que la deflexión vertical se queda corta. Baja el *Rango máximo*
en los ajustes hasta que el recorrido te resulte cómodo (500 es un buen punto
de partida para 1080p).

## Los overlays desaparecen en mi juego

Los overlays no pueden dibujarse sobre juegos en pantalla completa exclusiva.
Cambia el juego a pantalla completa sin bordes (ventana) — para el juego la
conversión funciona igual; solo afecta a la visualización del overlay.

## Los menús del juego siguen reaccionando al ratón

Rodenstick no bloquea la entrada normal del ratón. Usa el clic central para
activar la conversión solo mientras conduces y desactívala al navegar menús.

## Los botones parecen atascados en el diálogo de prueba de mandos de Windows

El viejo diálogo de propiedades de `joy.cpl` repinta con pereza y puede
mostrar estado desactualizado mientras interactúas con él. El estado del
dispositivo es correcto — fíate de los overlays de Rodenstick o del propio
juego.
