# Instalación

## Requisitos

- Windows 10 u 11, de 64 bits
- El controlador [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases) —
  el instalador puede instalarlo por ti

## Instalar

1. Descarga `rodenstick_setup.exe` de la última release.
2. Ejecútalo y sigue el asistente.
3. Si ViGEmBus no está en tu sistema, deja marcada la opción *Install ViGEmBus
   driver* — sin él, Rodenstick no puede crear el mando virtual.

No hace falta ningún otro software. En particular, **vJoy ya no se usa**: si lo
instalaste para Rodenstick 0.1.0 puedes conservarlo (otro software podría
usarlo) o desinstalarlo desde el Panel de Control — Rodenstick 0.2.0 no lo
toca.

## Actualizar desde 0.1.0

Instala encima; el instalador actualiza la instalación existente. Tu
configuración se migra automáticamente a `%APPDATA%\Rodenstick` en el primer
arranque.

## Desinstalar

Desinstala Rodenstick desde Configuración de Windows > Aplicaciones. El
controlador ViGEmBus permanece instalado (otras aplicaciones pueden depender de
él); elimínalo aparte si lo deseas.
