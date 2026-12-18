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

## Mando

El port no trae sus propios controladores de mando: lee el mando a través de Android. Android le avisa cuando se aprieta un botón y cuánto se mueve cada palanca, y el port traduce eso a los botones de la consola.

Por eso, casi siempre, el mando funciona apenas lo conectas, sin configurar nada: mientras Android lo reconozca como mando y mande los botones con los nombres de siempre, la app ya sabe qué es cada uno. Con un mando conectado se esconden los botones táctiles, y vuelven en cuanto tocas la pantalla.

A veces no funciona, y la razón es esa misma. Hay mandos que Android no ve como mando sino como teclado, y otros que mandan los botones con códigos que Android no reconoce como botones de mando. También pasa con algunos mandos por Bluetooth: según el modo en que quedaron emparejados mandan una cosa u otra, y en un modo pensado para otra cosa Android no los reconoce igual. En esos casos la app no tiene cómo adivinar qué botón es cuál.

Para eso está Ajustes > Configurar mando…: la app te va pidiendo las acciones una por una y tú aprietas el botón que quieras para cada una. Así queda guardado lo que manda tu mando, sea el código que sea.

Y lo que conviene saber: si el mando no manda nada que Android pueda ver, configurarlo tampoco lo arregla. No es que cualquier mando funcione.

Se pueden mapear todos los botones de la cara (Equis, Círculo, Cuadrado y Triángulo), L1, L2, R1 y R2, Start, Select, la cruceta y la palanca izquierda. La palanca derecha no se usa. Tampoco se usa hundir las palancas hacia adentro: eso que en otros mandos se llama L3 (hundir la palanca izquierda) y R3 (hundir la palanca derecha) no hace nada aquí.

## Ajustes

Se abren desde la primera pantalla cuando ya hay un disco cargado. Los interruptores que aparecen activados son los que vienen así por defecto. Qué hace cada opción, en dos palabras:

- **Calidad general** (Bajo, Medio, Alto): rapidez o detalle.
- **Configurar mando…**: mapear botón por botón, con cruceta y palanca izquierda.
- **Contador de FPS**: cuadros por segundo en pantalla.
- **Corregir perspectiva de texturas**: texturas en pisos y paredes.
- **Editar controles táctiles…**: mover y cambiar el tamaño de los botones.
- **Idioma**: español, inglés o portugués.
- **Mejorar imagen**: filtro de suavizado.
- **Proporción de pantalla**: 4:3 o 16:9.
- **Resolución interna**: nitidez o velocidad.
- **Restablecer mando**: vuelve al mapeo de fábrica.
- **Silenciar**: apaga el sonido.
- **Suavizar bordes**: menos escalones.
- **Suavizar texturas**: texturas menos pixeladas.
- **Tipo de dibujado**: por software o GPU.
- **Vibración de botones**: vibrar al tocar.

![Ajustes de Marvel vs. Capcom Droid](capturas/ajustes-1.png)

![Ajustes de Marvel vs. Capcom Droid](capturas/ajustes-2.png)

![Ajustes de Marvel vs. Capcom Droid](capturas/ajustes-3.png)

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
