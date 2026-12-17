# Marvel vs. Capcom Droid

Versión: **Beta 1**

Port por recompilación para Android de Marvel vs. Capcom: Clash of Super Heroes. Se juega con tu propio disco: la app no trae el juego.

## Cómo se usa

**Requiere el disco de la versión USA (SLUS-01059).** Otras regiones (PAL, Japón) no funcionan.

1. Descarga el APK desde "Releases" e instálalo (permite instalar apps de fuentes desconocidas).
2. Ábrela. Elige el archivo de tu disco (carpeta con .cue y .bin, o un archivo .iso o .chd). Necesitas tener el disco original. Usa BIN/CUE o CHD: un ISO de 2048 bytes pierde el audio del disco y puede quedar sin música ni voces.
3. Pulsa Jugar. El disco se copia a la app y se recuerda.

Necesita Android 5 o superior con GPU compatible con OpenGL ES 3.0 (dispositivos de 64 bits).

## Qué incluye

- Se juega en horizontal.
- Detección automática del mando: con un mando conectado se ocultan los botones táctiles; sin mando, solo táctil.
- Menús en español, inglés y portugués. Se manejan con mando: el botón Guía, o Select + Start mantenidos, abre el menú; A acepta, B cierra.
- Configurar mando paso a paso.
- Calidad Bajo, Medio o Alto.
- Guardado y carga rápidos (Select + L1 guarda), y guardado en ranuras.
- Botones táctiles editables.

## Combos con el compañero

Variable Counter (contraataque): mientras bloqueas, haz abajo, abajo-adelante, adelante con la cruceta o la palanca izquierda y, al terminar, aprieta R1 y R2 juntos. Tu compañero entra y contraataca. Necesita nivel 1 de barra.

Variable Combination (los dos lanzan un superataque juntos): haz abajo, abajo-adelante, adelante con la cruceta o la palanca izquierda y, al terminar, aprieta R1 y R2 juntos. Tu compañero aparece y hacen un poder entre los dos. Necesita nivel 2.

Variable Cross (entran los dos y los manejas un rato): haz abajo, abajo-atrás, atrás con la cruceta o la palanca izquierda y, al terminar, aprieta R1 y R2 juntos. Atacan los dos al mismo tiempo, con superpoderes sin gastar barra mientras dura. Necesita nivel 2.

En la pantalla táctil, aprieta R1 y R2 con dos dedos a la vez.

## Cómo reportar un problema

Usa los Issues de este repositorio: abre la pestaña **Issues** y pulsa **New issue**.

Cuenta qué pasó y en qué momento del juego. Si puedes, agrega:

- El modelo del teléfono y la versión de Android.
- La calidad que tenías puesta en Ajustes (Bajo, Medio o Alto).
- Si jugabas con mando o con los botones táctiles, y qué mando.
- El formato de tu disco (BIN/CUE, ISO o CHD).

Con eso alcanza para reproducirlo. Antes de abrir uno, revisa si ya hay un issue abierto con lo mismo.

## Cómo está hecho

Es un port por recompilación para Android: el programa del disco se traduce una sola vez a código nativo (recompilación estática) y corre de forma nativa en Android, con una capa que imita la consola. Necesitas tu propio disco. Los menús y controles son una capa propia de Android. El código fuente no se publica aquí. Este proyecto no incluye el disco, ni imágenes, ni archivos del juego, ni una BIOS de Sony.

## Uso

Solo para uso personal y no comercial. No lo vendas ni lo uses para obtener dinero.

## Avisos de licencia

- Motor y capa Android base: PolyForm Noncommercial License 1.0.0, Copyright (c) 2026 Matthew Stanley. Solo uso no comercial. Texto: https://polyformproject.org/licenses/noncommercial/1.0.0
- BIOS incluida: OpenBIOS del proyecto PCSX-Redux, MIT License, Copyright (c) 2019 PCSX-Redux authors. Incluye código de uC-sdk (licencias permisivas).
