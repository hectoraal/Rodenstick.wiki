# Uso

## Iniciar y detener

Haz clic en **Iniciar** en la ventana principal, o pulsa el **botón central del
ratón** (la rueda) en cualquier momento — incluso con un juego en primer plano.
Púlsalo de nuevo para detener. Al detener la captura, todos los ejes vuelven a
la posición neutra y todos los botones se sueltan.

El clic central es la forma recomendada de usar Rodenstick en juegos:
Rodenstick no desactiva el ratón, así que en juegos con menús navegables con
ratón, activa la conversión solo mientras conduces.

## Correspondencias

| Ratón | Mando |
|---|---|
| Movimiento horizontal | Stick izquierdo, horizontal |
| Movimiento vertical | Stick izquierdo, vertical (arriba es arriba) |
| Clic izquierdo | A |
| Clic derecho | B |
| Rueda arriba | X (pulso de 150 ms) |
| Rueda abajo | Tecla ESC, o Y si se configura |
| Clic central | Iniciar/detener la conversión |

La conversión es lineal y toma el centro de la pantalla como posición neutra
del stick. No hay efecto muelle — de eso se encargan los juegos.

Muchos juegos de conducción aceleran y frenan con los gatillos por defecto;
probablemente tengas que reasignar esas funciones a los botones A/B (clics del
ratón) en los ajustes del juego.

## Ajustes

Abre el panel con el botón **Configuración**. Los cambios se aplican al pulsar
**Guardar Ajustes**.

- **Zona muerta (píxeles)**: radio alrededor del centro de la pantalla donde el
  stick permanece neutro.
- **Rango máximo (píxeles)**: distancia al centro (zona muerta incluida) a la
  que el stick llega al tope. Si tu pantalla es más pequeña que este valor en
  alguna dirección, el stick no llegará al máximo por ahí — bájalo a tu gusto
  (para una pantalla 1080p, 500 va bien).
- **Rueda abajo como botón del mando**: envía Y en lugar de la tecla ESC.
- **Opciones de overlay**: visibilidad, opacidad, tamaño, posición y margen de
  cada uno de los dos overlays. Los cambios de tamaño se aplican al siguiente
  arranque de la captura (un aviso naranja en la barra de estado lo recuerda).
- **Idioma**: se aplica inmediatamente al guardar.
- **logLevel**: verbosidad del log; requiere reiniciar la aplicación (aviso
  rojo).

La configuración vive en `%APPDATA%\Rodenstick\rodenstick.config`, un TOML
comentado que puedes editar a mano — usa **Cargar Config** para aplicar
ediciones externas sin reiniciar.

## Overlays

Durante la captura, dos barras muestran la deflexión actual del stick por eje.
Los clics las atraviesan y permanecen encima de otras ventanas. Ten en cuenta
que ningún overlay sobrevive a juegos en pantalla completa exclusiva; usa
pantalla completa sin bordes o ventana si quieres verlos dentro del juego.
