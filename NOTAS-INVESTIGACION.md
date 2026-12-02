# PaRappa the Rapper (NTSC-U, SCUS-94183): notas de investigación

Todo sale de leer el código MIPS del juego en la RAM (desensamblado) y de pruebas en el emulador. Se separa lo confirmado de lo no confirmado.

## Confirmado

- El estado del rapeo es una estructura que empieza en `0x801C3640`.
  - `+0x4E` (`0x801C368E`): medidor. 0 = Cool, 1 = Good, 2 = Bad, 3 = Awful.
  - `+0x30` (`0x801C3670`): puntaje que se muestra. **Se copia cada cuadro desde `0x80091816`**, por eso un código que solo escribe `801C3670` se revierte; la variable real es `0x80091816`.
  - `+0x18E`: número de animación que se usa al cambiar de nivel (por ejemplo 5 al subir a Cool).
- El medidor sube y baja con una pequeña máquina de estados en `0x80025674`-`0x80025738`. Cada línea da un resultado `s2`: 1 = acierto, otro valor = fallo. Con acierto sube un escalón (Awful → Bad → Good → Cool). Con fallo baja uno.
- Subir a Cool "de verdad" hace más cosas que poner el medidor en 0: cambia el estado interno del juego (`0x8008ED00 = 7`), activa banderas en la estructura (`+0x50`, `+0x8A`, `+0x72`, `+0x7A`) y pone la animación. **Por eso forzar solo `801C368E 0000` se ve mal: el juego no llega a hacer la animación de Cool.**
- La lógica de pulsaciones solo corre en el turno del jugador (el compás actual tiene que coincidir con el que espera el juego).

## Sin confirmar (leído en el código, no probado en partida)

- Puntos de una línea (`0x8001525c`-`0x80015284`): `3 × botones esperados − 2 × errores + bonos`. El "− 2 × errores" está en `0x80015264` (`subu`). Cambiarlo a suma (`addu`, código `80015264 1821`) haría que cada error sume puntos. En dos pruebas con pulsaciones al azar no se vio una diferencia clara.
- En modo Cool, `0x80014C80` cuenta como válidas las pulsaciones seguidas con menos de 66 cuadros entre sí: ahí es donde el juego premia pulsar rápido.

## Pendiente

- Hacer que spamear botones suba a Cool usando la propia lógica del juego (para que corra la animación).
- Probar el código de puntos en una partida real, con pulsaciones a tiempo.
