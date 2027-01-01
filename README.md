# Kiboeira jumping

Videojuego arcade de un solo botón ambientado en la playa. Kibo y Eira saltan entre palmeras, toboganes, sombrillas, helados y tablas de surf para conseguir la puntuación máxima.

## Jugar

Abre `index.html` en el navegador. No hay que instalar ni compilar nada. Las fuentes se cargan de Google Fonts; sin conexión se usa una alternativa del sistema.

| Acción | Control |
| --- | --- |
| Saltar | Toque, clic, espacio, flecha arriba o W |
| Pausa | P o Escape |
| Silenciar | M |

## Reglas

- Cada obstáculo superado suma 1 punto y cada sardina, 2.
- Hay un solo nivel sin final: aumenta la velocidad, se estrechan los huecos y, más adelante, algunos obstáculos se mueven.
- Cada partida cambia de escenario. Hay seis.
- El récord se guarda en el navegador de cada jugador.

## Código

Todo está en `index.html`: los escenarios en `SCENES`, los obstáculos en `BOT` y `TOP`, los gatos en `cat()` y la dificultad en `hard()`, `speed()` y `spawn()`.
