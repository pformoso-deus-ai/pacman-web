# Glosario de dominio — Pac-Man web

Vocabulario obligatorio en código, tests y docs. Si una palabra no está aquí, o se añade aquí, o no se usa.

| Término | Definición |
|---|---|
| **casilla** | Unidad de la cuadrícula del laberinto, de 8x8 px. El laberinto son 28 columnas por 31 filas. Las coordenadas se escriben `(x, y)`. |
| **muro** | Casilla infranqueable. Se deriva del ASCII del laberinto, nunca se codifica a mano. |
| **punto** | Los 240 ítems pequeños del laberinto. Comerlo da 10 puntos y 1 frame de pausa. |
| **pastilla grande** | Las 4 pastillas en las esquinas del área jugable. Dan 50 puntos, 3 frames de pausa y disparan el modo asustado. |
| **casa** | Recinto central de los fantasmas. Sus casillas no tienen puntos. |
| **puerta** | Apertura de la casa por la que sólo atraviesan los ojos y los fantasmas al salir o entrar. Pac-Man nunca la cruza. |
| **túnel** | Filas de paso lateral que conectan el borde izquierdo con el derecho. Cruzarlo teleporta al lado opuesto. |
| **modo** | Estado de comportamiento de los fantasmas: `scatter` (dispersión), `chase` (persecución), `frightened` (asustado) y `eyes` (volviendo a casa). |
| **objetivo** | Casilla hacia la que un fantasma minimiza la distancia euclídea al elegir giro. Lo define el modo y el fantasma. |
| **esquina** | Casilla de dispersión de cada fantasma en modo `scatter`. |
| **Elroy** | Aceleración de Blinky cuando quedan pocos puntos en el laberinto («Cruise Elroy»). |
| **intención** | Dirección que el jugador ha pedido. Se guarda hasta que el personaje puede aplicarla. |
| **estado** | Todo lo que la simulación necesita y produce: personajes, tablero, puntuación, vidas, modos y temporizadores. Debe ser clonable de forma profunda. |
| **tick** | Un paso de simulación a 60 Hz. `Sim.tick(state, input)` es la única costura de simulación: pura y determinista. |
| **READY!** | Estado de arranque de partida o de nivel, con su duración configurable. |
| **GAME OVER** | Estado terminal tras perder la última vida; permite reiniciar sin recargar. |

## Casillas con giro prohibido hacia arriba

`(12,11)`, `(15,11)`, `(12,23)` y `(15,23)`. Ningún fantasma puede girar hacia arriba desde estas casillas.