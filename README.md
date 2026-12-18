# Marvel vs. Capcom Droid

Versión: **Beta 1**

Marvel vs. Capcom: Clash of Super Heroes nació en los arcades el 23 de enero de 1998 y llegó a PlayStation en 1999, a Estados Unidos el 27 de enero de 2000, que es la versión de este port. Hoy ya está porteado para Android por recompilación.

Está hecho por **recompilación**: el programa del juego se traduce una vez a código nativo de Android y después corre nativo en el dispositivo Android. No es una descompilación; descompilar sería sacar el código fuente del juego, y eso no se hizo.

Cada persona juega con su propio disco: la app no trae el juego.

## Cómo se usa

**Requiere el disco de la versión USA (SLUS-01059).** Otras regiones (PAL, Japón) no funcionan.

1. Descarga el APK desde "Releases" e instálalo (permite instalar apps de fuentes desconocidas).
2. Ábrela. Elige el archivo de tu disco (carpeta con .cue y .bin, o un archivo .iso o .chd). Necesitas tener el disco original. Usa BIN/CUE o CHD: un ISO de 2048 bytes pierde el audio del disco y puede quedar sin música ni voces.
3. Pulsa Jugar. El disco se copia a la app y se recuerda.

Necesita Android 5 o superior con GPU compatible con OpenGL ES 3.0 (dispositivos de 64 bits).

## Capturas

Primera pantalla, sin juego cargado.

![Primera pantalla de Marvel vs. Capcom Droid](capturas/primera-pantalla.png)

La misma pantalla con el juego ya cargado. El apartado Ajustes aparece cuando ya hay un disco.

![Primera pantalla con el juego cargado](capturas/juego-cargado.png)

## Qué incluye

- Se juega en horizontal.
- Detección automática del mando: con un mando conectado se ocultan los botones táctiles; sin mando, solo táctil.
- Menús en español, inglés y portugués. Se manejan con mando: el botón Guía, o Select + Start mantenidos, abre el menú; A acepta, B cierra.
- Calidad Bajo, Medio o Alto.
- Guardado y carga rápidos (Select + L1 guarda), y guardado en ranuras.
- Botones táctiles editables.

## Combos con el compañero

Variable Counter (contraataque): mientras bloqueas, haz abajo, abajo-adelante, adelante con la cruceta o la palanca izquierda y, al terminar, aprieta R1 y R2 juntos. Tu compañero entra y contraataca. Necesita nivel 1 de barra.

Variable Combination (los dos lanzan un superataque juntos): haz abajo, abajo-adelante, adelante con la cruceta o la palanca izquierda y, al terminar, aprieta R1 y R2 juntos. Tu compañero aparece y hacen un poder entre los dos. Necesita nivel 2.

Variable Cross (entran los dos y los manejas un rato): haz abajo, abajo-atrás, atrás con la cruceta o la palanca izquierda y, al terminar, aprieta R1 y R2 juntos. Atacan los dos al mismo tiempo, con superpoderes sin gastar barra mientras dura. Necesita nivel 2.

En la pantalla táctil, aprieta R1 y R2 con dos dedos a la vez.

También está en un archivo aparte para descargar: [Combos con el compañero.txt](<Combos con el compañero.txt>).

## Cómo reportar un problema

Usa los Issues de este repositorio: abre la pestaña **Issues** y pulsa **New issue**.

Cuenta qué pasó y en qué momento del juego. Si puedes, agrega:

- El modelo del dispositivo Android y su versión.
- La calidad que tenías puesta en Ajustes (Bajo, Medio o Alto).
- Si jugabas con mando o con los botones táctiles, y qué mando.
- El formato de tu disco (BIN/CUE, ISO o CHD).

Con eso alcanza para reproducirlo. Antes de abrir uno, revisa si ya hay un issue abierto con lo mismo.

## Cómo está hecho

Es un port por recompilación para Android. El programa del juego (el que viene en el disco) se traduce una sola vez a código nativo de Android, y después corre nativo en el dispositivo Android, con una capa propia que imita la consola. Eso es recompilación.

No es una descompilación: descompilar sería sacar el código fuente del juego a partir del programa compilado, y eso no se hizo aquí. Lo que hay es el programa traducido a código nativo de Android.

Necesitas tu propio disco de la versión USA (SLUS-01059), en BIN/CUE, ISO o CHD; aquí no se incluye el juego. Los menús y los controles son una capa propia de Android. El código fuente de este port no se publica.

## Uso

Solo para uso personal y no comercial. No lo vendas ni lo uses para obtener dinero.

## Avisos de licencia

- Motor y capa Android base: PolyForm Noncommercial License 1.0.0, Copyright (c) 2026 Matthew Stanley. Solo uso no comercial. Texto completo en el repositorio: `LICENSE-PolyForm-Noncommercial.txt`
- BIOS incluida: OpenBIOS del proyecto PCSX-Redux, MIT License, Copyright (c) 2019 PCSX-Redux authors. Incluye código de uC-sdk (licencias permisivas). Texto completo en el repositorio: `LICENSE-OpenBIOS-MIT.txt`
