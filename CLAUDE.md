# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Cómo ejecutar el juego

Sin proceso de build ni dependencias. Abrir directamente:

```bash
start index.html          # Windows
```

O con un servidor estático (recomendado para evitar restricciones CORS):

```bash
python3 -m http.server 8000
# después abrir http://localhost:8000
```

## Arquitectura

Proyecto de tres archivos sin dependencias externas:

- **`index.html`** — estructura del DOM: dos `<canvas>` (tablero `300×600` y vista previa `120×120`), panel lateral con HUD (score/lines/level) y overlay de pausa/game-over.
- **`style.css`** — tema _dark retro arcade_; el overlay usa `position: absolute` sobre `.wrapper` con `backdrop-filter: blur`.
- **`game.js`** — toda la lógica del juego en ~300 líneas con `'use strict'` y ES6+ vanilla.

### Modelo de datos en `game.js`

- **`board`**: matriz `ROWS × COLS` donde `0` = vacío, `1–7` = índice de color de la pieza fijada.
- **`current` / `next`**: objetos `{ type, shape, x, y }`. `shape` es una matriz cuadrada de enteros (0 o el índice de color).
- **Variables globales de estado**: `score`, `lines`, `level`, `paused`, `gameOver`, `dropAccum`, `dropInterval`, `lastTime`, `animId`.

### Funciones clave

| Función | Responsabilidad |
|---|---|
| `collide(shape, ox, oy)` | Detecta colisión con paredes y bloques fijados |
| `rotateCW(shape)` | Rotación 90° horaria vía transposición + reverso de filas |
| `tryRotate()` | Aplica `rotateCW` con wall kicks `[0, ±1, ±2]` |
| `lockPiece()` | Fusiona pieza en tablero → limpia líneas → genera siguiente |
| `clearLines()` | Recorre de abajo a arriba; elimina filas completas con `splice` |
| `ghostY()` | Proyecta la pieza actual hacia abajo para dibujar la ghost piece |
| `loop(ts)` | Game loop basado en `requestAnimationFrame`; acumula `dropAccum` |
| `init()` | Reinicia todo el estado y arranca el loop |

### Flujo principal

```
init() → spawn() → requestAnimationFrame(loop)
loop: acumula dt → baja pieza o lockPiece() → draw() → siguiente frame
keydown: mueve / rota / softDrop / hardDrop / togglePause
```

### Constantes tuneable

Si se cambia `COLS`, `ROWS` o `BLOCK`, hay que ajustar también `width`/`height` del `<canvas id="board">` en `index.html` (`COLS × BLOCK` y `ROWS × BLOCK`).

- `dropInterval` inicial: 1000 ms; se recalcula como `max(100, 1000 − (level − 1) × 90)`.
- `LINE_SCORES = [0, 100, 300, 500, 800]` multiplicado por el nivel actual.
- Hard drop: +2 puntos por celda caída; soft drop: +1 punto por fila.
