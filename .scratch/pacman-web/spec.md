# SPEC — Prototipo web fiel de Pac-Man (Namco, 1980)

**Estado:** ready-for-agent · **Origen:** informe de investigación `docs/research/pacman.md` (commit `d42e3b3`) · **Tracker:** este repo (issues + `.scratch/pacman-web/issues/`)

## Problem Statement

Quien quiera jugar a Pac-Man hoy tiene dos opciones malas: el arcade original, que exige hardware o un emulador, o los clones web que circulan, que casi todos se parecen entre sí pero ninguno reproduce el juego de 1980. Los clones se quedan cortan en lo que hace que Pac-Man sea Pac-Man: el laberinto exacto de 28x31, las curvas que Pac-Man toma antes de llegar al centro de la casilla, los cuatro fantasmas con sus cuatro personalidades de objetivo, el modo asustado con sus parpadeos, el «Cruise Elroy» de Blinky, la pausa al comer y las tablas de velocidad por nivel.

El jugador no sabe lo que se está perdiendo: cree que «Pac-Man» es «cuatro fantasmas que te persiguen en un pasillo». Y quien quiera aprender cómo funcionaba el juego real no tiene una referencia legible: el Dossier de Jamey Pittman es la fuente, pero es un texto, no algo que se pueda abrir y jugar.

## Solution

Una página web autónoma —un único `index.html` con HTML5 Canvas, sin paso de compilación, sin bundler, sin dependencias y sin recursos externos— que reproduce el Pac-Man de 1980 con la mayor fidelidad posible: el laberinto escrito en ASCII exacto, los cuatro fantasmas con su lógica de objetivo documentada, los modos scatter/chase/frightened/eyes con sus temporizadores por nivel, las pausas al comer, las frutas por umbral de puntos comidos, las tres vidas y la vida extra a los 10.000 puntos.

Se abre en el navegador y se juega con las flechas y WASD. Todo el dibujo se hace por código (nada de sprites descargados) y todos los sonidos se generan con Web Audio, de modo que el juego funciona abriendo el fichero o sirviéndolo estáticamente bajo una CSP estricta: sin `eval`, sin scripts en línea y sin recursos de terceros.

## User Stories

1. Como jugador, quiero abrir una sola página web y jugar, para no instalar ni configurar nada.
2. Como jugador, quiero que el laberinto sea el de 28x31 casillas del original, para reconocer el escenario de memoria.
3. Como jugador, quiero ver los 240 puntos y las 4 pastillas grandes en sus posiciones originales, para que el reparto del tablero sea el correcto.
4. Como jugador, quiero que los puntos desaparezcan al comerlos y no vuelvan hasta empezar otra partida, para que el tablero se vacíe como debe.
5. Como jugador, quiero que Pac-Man se mueva por los túneles de los laterales y salga por el lado opuesto, para poder usar el atajo que usa el original.
6. Como jugador, quiero que Pac-Man tome la curva antes de llegar al centro de la casilla, para que el giro se sienta igual que en el arcade.
7. Como jugador, quiero mantener pulsada una dirección y que Pac-Man la guarde para girar en la próxima casilla abierta, para poder encadenar giros sin pulsar en el milisegundo exacto.
8. Como jugador, quiero que Pac-Man se congele si le ordeno ir hacia un muro, para que la colisión se comporte como en el original.
9. Como jugador, quiero que la pausa de 1 frame al comer un punto y la de 3 al comer una pastilla grande se noten, para que el «chomp» tenga el ritmo correcto.
10. Como jugador, quiero que Pac-Man vaya más rápido o más lento según el nivel, para que la dificultad escale como en el arcade.
11. Como jugador, quiero que Blinky persiga directamente la casilla de Pac-Man, para sentir la presión del fantasma rojo.
12. Como jugador, quiero que Pinky apunte cuatro casillas por delante de Pac-Man, para que intente cerrarme el paso.
13. Como jugador, quiero que Inky use la posición de Blinky y la de Pac-Man para su objetivo, para que corte la diagonal de forma distinta a Pinky.
14. Como jugador, quiero que Clyde persiga pero huya hacia su esquina cuando está demasiado cerca de Pac-Man, para que el comportamiento «tímido» sea reconocible.
15. Como jugador, quiero que los fantasmas elijan su giro por la distancia euclídea más corta, sin dar media vuelta, y que el empate se resuelva arriba, izquierda, abajo, derecha, para que sus rutas sean las del original.
16. Como jugador, quiero que los fantasmas no puedan girar hacia arriba en las cuatro casillas prohibidas del laberinto, para que no se cuele por donde el original no lo permite.
17. Como jugador, quiero que los fantasmas vuelvan a sus esquinas en modo dispersión, para que el tablero respire periódicamente.
18. Como jugador, quiero que al comer una pastilla grande los fantasmas se pongan azules y huyan, para poder girar la situación.
19. Como jugador, quiero que los fantasmas asustados parpadeen al acercarse a acabar el modo, para saber que van a volver.
20. Como jugador, quiero que al comer un fantasma asustado vea sus ojos volviendo a la casa, para entender que ha vuelto a por él.
21. Como jugador, quiero que los fantasmas den media vuelta al cambiar de modo, para que el cambio sea visible y justificado.
22. Como jugador, quiero que el objetivo de Pinky e Inky sufra el desplazamiento hacia arriba del bug original, para reproducir el juego con su defecto incluido.
23. Como jugador, quiero que Blinky acelere («Cruise Elroy») cuando queden pocos puntos, para que los últimos segundos de nivel se pongan feos como toca.
24. Como jugador, quiero que los fantasmas salgan de la casa por orden de contador, no todos a la vez, para que la presión crezca progresivamente.
25. Como jugador, quiero que la puerta de la casa sólo la atraviesen los ojos y los fantasmas al salir o entrar, para que Pac-Man no se cuele.
26. Como jugador, quiero ver la puntuación, las vidas y el nivel en la pantalla, para saber cómo voy.
27. Como jugador, quiero que aparezca la fruta a los 70 y a los 170 puntos comidos, para arriesgarme por un bonus.
28. Como jugador, quiero que la fruta desaparezca sola al cabo de un tiempo, para que no se quede ahí para siempre.
29. Como jugador, quiero que la cadena de fantasmas coma 200, 400, 800 y 1600 dentro de un mismo modo asustado, para que merezca la pena esperar.
30. Como jugador, quiero empezar con 3 vidas, para tener margen.
31. Como jugador, quiero ganar una vida extra a los 10.000 puntos, para que la partida recompense la buena gestión.
32. Como jugador, quiero perder una vida al tocar un fantasma que no está asustado, y que la animación de muerte se vea, para entender qué me ha matado.
33. Como jugador, quiero que al perder la última vida aparezca GAME OVER y pueda empezar de nuevo, para reiniciar sin recargar.
34. Como jugador, quiero que al comer los 240 puntos el laberinto parpadee y el nivel suba, para saber que he superado el escenario.
35. Como jugador, quiero que tras el nivel completado los personajes vuelvan a sus posiciones de salida, para que el nivel nuevo empiece limpio.
36. Como jugador, quiero ver READY! al empezar, para tener un instante de respiración antes de que empiece la presión.
37. Como jugador, quiero que el sonido del «waka» acompañe a cada punto, para oír el juego.
38. Como jugador, quiero oír el sonido de comer fantasma y el de vida extra, para tener反馈 sonora de los eventos importantes.
39. Como jugador, quiero que el sonido sólo empiece tras mi primer interacción, para que el navegador no me bloquee el audio.
40. Como jugador, quiero que el juego mantenga 60 Hz aunque la pestaña vaya lenta, para que la velocidad del juego no dependa de mi máquina.
41. Como jugador, quiero que la imagen escale al tamaño de la ventana manteniendo la proporción 224x288, para jugar en pantalla grande sin deformación.
42. Como jugador, quiero que el juego no se congele nunca ante un error inesperado, para no perder la partida por un fallo interno.
43. Como jugador, quiero que todo funcione bajo una CSP estricta, para poder servirlo en cualquier entorno cerrado.
44. Como desarrollador, quiero que la simulación sea una función pura y determinista `Sim.tick(state, input)`, para poder reproducir partidas y probar el comportamiento sin navegador.
45. Como desarrollador, quiero que el estado del juego sea clonable de forma profunda, para poder comparar estados y hacer backward reasoning en los tests.
46. Como desarrollador, quiero que el render sea una función que lee el estado y dibuja, sin modificarlo, para poder sustituir el dibujo sin tocar las reglas.
47. Como desarrollador, quiero que la configuración de niveles (temporizadores, velocidades, duraciones) esté en una sola tabla, para ajustar la fidelidad sin rebuscar en la lógica.
48. Como mantenedor, quiero que el laberinto esté escrito como ASCII y no como código de dibujo, para poder corregir una casilla leyendo el fichero.
49. Como mantenedor, quiero un glosario de dominio (casilla, punto, pastilla grande, casa, puerta, túnel, modo, objetivo, Elroy), para que el código y la spec hablen el mismo idioma.
50. Como mantenedor, quiero que cada decisión tomada sobre un hueco no verificado quede anotada, para no repetir la investigación.

## Implementation Decisions

- **Un único documento navegable.** El juego se sirve como `index.html` más un puñado de módulos JavaScript clásicos cargados con `<script>` (sin módulos ES, sin CommonJS, sin bundler). Un solo cargador: no puede haber dos rutas de carga del mismo fichero, porque eso es lo que provocó el aviso de CSP en el prototipo anterior.
- **CSP estricta como restricción de diseño.** Sin `eval`, sin `new Function`, sin scripts en línea, sin recursos externos (ni fuentes, ni imágenes, ni audio). Todo el arte se dibuja con primitivas de Canvas y todo el audio se sintetiza con Web Audio.
- **Módulos por responsabilidad**, siguiendo el vocabulario ya usado en este dominio: `maze` (laberinto ASCII, derivado de casillas y paredes), `sim` (reglas puras del juego y la costura de test), `ghost-ai` (elección de dirección y modos de los fantasmas), `input` (intenciones del jugador), `render` (dibujo desde el estado), `config` (tablas por nivel y paleta), `main` (bucle y arranque).
- **Costura única de simulación:** `Sim.tick(state, input)` es pura y determinista. No lee el reloj, no lee el DOM, no genera aleatoriedad oculta: todo lo que necesita viene en el estado o en el input, y todo lo que produce sale en el estado. Cualquier prueba de comportamiento pasa por aquí.
- **Estado clonable.** El estado del mundo se clona de forma profunda, incluido el punto de aparición de Pac-Man; un clon que pierda ese campo es la causa conocida del congelado al perder una vida.
- **Bucle fijo a 60 Hz con acumulador**, y el callback del `requestAnimationFrame` envuelto en `try/catch` de modo que un fallo se registre y el bucle continúe en vez de congelar la partida.
- **El laberinto es un dato.** Se escribe como ASCII (28x31 casillas de 8 px) y de él se derivan: paredes, puntos (240), pastillas grandes (4), túneles, la puerta de la casa, las posiciones de salida y las cuatro casillas donde no se puede girar hacia arriba: (12,11), (15,11), (12,23) y (15,23).
- **Elección de dirección de los fantasmas:** distancia euclídea al objetivo entre las salidas válidas, sin reversión, empate resuelto en el orden arriba → izquierda → abajo → derecha. El modo determina el objetivo (Blinky: casilla de Pac-Man; Pinky: 4 casillas adelante, con el desplazamiento hacia arriba del bug; Inky: vector desde Blinky; Clyde: persigue salvo distancia corta, entonces su esquina).
- **Modos y temporizadores por nivel** en una tabla única de configuración: alternancia scatter/chase, duración del modo asustado con su parpadeo final, y los contadores de salida de la casa. Cambio de modo implica media vuelta obligatoria.
- **Pausas al comer:** 1 frame por punto, 3 frames por pastilla grande. Se modelan como frames de espera dentro del tick, no como retardos externos.
- **Puntuación y frutas:** 10 y 50 por punto/pastilla, 200/400/800/1600 por fantasma en cadena dentro del mismo modo, fruta por umbral de puntos comidos a los 70 y 170, 3 vidas iniciales y vida extra a los 10.000.
- **Decisiones sobre huecos sin verificar** (el informe los marca como tales): se toman valores plausibles y se anotan en `docs/decisions.md`. Duraciones de READY!, muerte, parpadeo de laberinto y parpadeo asustado; velocidad de los ojos volviendo a casa y de los fantasmas dentro de la casa; fila de aparición de la fruta; si las pastillas grandes cuentan para los umbrales 70/170; si un segundo power pellet reinicia la cadena 200/400/800/1600; nivel a partir del cual aparecen los intermedios; y todos los parámetros de sonido. Regla: valor razonable + comentario en la tabla de configuración, nunca una constante mágica sin anotar.
- **Resolución nativa 224x288**, escalada al contenedor con proporción fija y `image-rendering` pixelado.

## Testing Decisions

- **Un test de comportamiento, no uno por clase.** Las pruebas verifican lo que el juego hace desde fuera, no cómo está internamente: nada de probar métodos privados ni de comprobar la estructura del estado salvo donde el contrato la define.
- **Costura única: `Sim.tick(state, input)`.** Se prueba alimentando estados iniciales construidos a mano y una secuencia de inputs, y comprobando el estado resultante. No se mockea nada interno: la simulación es pura, así que no hay dependencias que simular.
- **Qué hace un buen test aquí:** «un punto se come y la puntuación子e 10», «al comer una pastilla grande los fantasmas pasan a modo asustado», «Pinky no puede girar arriba en la casilla (12,11)», «tras N frames de modo asustado los fantasmas vuelven a persecución». Los valores esperados salen del informe (Dossier, MAME, la réplica de Lebron), no del código: si un test recalcula su esperado como lo hace la implementación, es tautológico y se rechaza.
- **Módulos cubiertos:** `sim` (movimiento, túneles, comer, pausas, vidas, frutas, puntuación, cambio de nivel), `ghost-ai` (objetivos, giros, prohibición de giro hacia arriba, modos, salida de la casa, Elroy, ojos), y las reglas de estado (READY!, muerte, nivel completado, game over).
- **Fuera de test automatizado:** `render`, `input` y el sonido. Se verifican a mano en navegador; son presentación y no llevan reglas que se puedan romper sin que se note en el estado.
- **Sin framework de test pesado:** un runner mínimo propio que ejecute los escenarios sobre `Sim.tick` y compare estados, o `node --test` si el entorno lo permite. Lo importante es que los escenarios sean legibles como especificación.
- **Prior art:** la decisión previa de este proyecto ya fijó «reconducir los tests a la costura pública y congelar el comportamiento observable»; esta spec hereda ese criterio.

## Out of Scope

- Multijugador, rankings, cuentas, persistencia de puntuaciones ni telemetría.
- Sprites, imágenes, fuentes o audio grabados: todo por código.
- Paso de compilación, bundler, framework de UI o cualquier dependencias de npm.
- Movilidad y táctil (swipe), mandos de gamepad, accesibilidad avanzada más allá del contraste básico y del texto del HUD.
- Modo dos jugadores, laberintos alternativos, ni niveles más allá de los que alcanza la tabla de configuración.
- Pantalla partida del nivel 256 y otros fallos extremos del arcade: no se reproducen.
- Publicación en el flujo de prototipos (paso aparte, no cubierto por estos tickets).

## Further Notes

- El informe de investigación es la fuente de verdad de los números. Cualquier discrepancia entre esta spec y el informe se resuelve a favor del informe, salvo los huecos marcados como «sin verificar», donde esta spec delega en `docs/decisions.md`.
- Los huecos no verificados son riesgo conocido, no bloqueador: el informe ya los lista y acepta simplificaciones. Lo que sí se exige es que cada valor elegido quede anotado con su justificación.
- El bug de Pinky/Inky (desplazamiento hacia arriba) se reproduce **a propósito**: es parte del juego de 1980.
- Vocabulario del dominio para código y tests: *casilla*, *punto*, *pastilla grande*, *casa*, *puerta*, *túnel*, *modo*, *objetivo*, *Elroy*, * READY!*, *GAME OVER*.
- Los tickets viven en `.scratch/pacman-web/issues/` y son sub-issues de este mismo repo, con la etiqueta `ready-for-agent`.