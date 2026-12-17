# Decisiones sobre huecos sin verificar

El informe de investigación marca varios valores como «sin verificar contra fuente». Este fichero registra lo que decide el prototipo y por qué. Regla: todo valor que no venga del informe vive aquí y en la tabla de configuración, nunca como constante mágica sin comentario.

| Hueco | Decisión del prototipo | Justificación |
|---|---|---|
| Duración de READY! | 120 frames (2 s) | Suficiente para leer el tablero y situar las manos; valor redondo en frames. |
| Duración de la animación de muerte | 90 frames (1,5 s) | Lo bastante largo para reconocer la muerte, lo bastante corto para no frenar la partida. |
| Parpadeo del laberinto al terminar el nivel | 4 parpadeos de 15 frames | Legible sin alargarse; equivalente a ~2 s. |
| Parpadeo final del modo asustado | 8 parpadeos de 12 frames en el último segundo | Señal clara de «van a volver» sin volverse ruido. |
| Velocidad de los ojos volviendo a casa | 1,5x la velocidad base de Pac-Man | Los ojos deben llegar rápido para no alargar la penalización al jugador. |
| Velocidad de los fantasmas dentro de la casa | 0,5x la velocidad base | Salida perezosa y visible, coherente con los contadores de salida. |
| Fila de aparición de la fruta | Casilla central del pasillo inferior, sobre la puerta de la casa | Es la zona que el informe cita como más probable y la más visible. |
| ¿Las pastillas grandes cuentan para los umbrales 70/170? | Sí cuentan | Simplifica el contador a «elementos comidos» y es indistinguible en juego. |
| ¿Un segundo power pellet reinicia la cadena 200/400/800/1600? | No la reinicia; la cadena sigue dentro del mismo modo asustado | Evita que encadenar pastillas regale puntos y mantiene la recompensa por esperar. |
| Nivel a partir del cual aparecen los intermedios | No se implementan intermedios | Fuera de alcance explícito de la spec. |
| Parámetros de sonido Web Audio | Todos propuestos: oscilador cuadrado para el «waka» (barrido breve entre 400 y 250 Hz), tono descendente al comer fantasma, arpegio corto para la vida extra | El informe no da fuentes; el objetivo es que suene a 1980, no clonar el chip. |

## Actualizar este fichero

Cada vez que se cambie un valor de la tabla de configuración sin fuente, se añade o actualiza una fila aquí en el mismo commit.