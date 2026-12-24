# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Tetris en JavaScript vanilla + HTML5 Canvas. Sin dependencias, `package.json`, build, linter ni tests. UI y README en español.

## Comandos

```bash
python3 -m http.server 8000   # servir en http://localhost:8000
open index.html               # o abrir directo (macOS)
node --check game.js          # solo sintaxis (requiere Node)
```

Verificar cambios: jugar en el navegador y revisar la consola.

## Arquitectura

Toda la lógica está en `game.js`, script clásico (no módulo) con estado global mutable; `init()` lo reinicia y arranca el juego, también desde el botón Reiniciar.

- **Índice de tipo (1–7)** es la clave común: indexa `PIECES` y `COLORS`, y es el valor de cada celda en las matrices de pieza y en `board` (`0` = vacía). `null` ocupa la posición 0 en ambos arrays. Añadir una pieza exige actualizar `PIECES`, `COLORS` y el rango en `randomPiece()`.
- **Colisiones:** `collide(shape, x, y)` es la única comprobación de validez; la usan movimiento, rotación (con wall kicks en `tryRotate`), ghost, caída y game over.
- **Fijado:** `lockPiece()` → `merge()` → `clearLines()` (puntos, nivel, `dropInterval`) → `spawn()` (si colisiona → `endGame()`).
- **Dos vías de avance:** `loop()` (rAF, acumula `dt` contra `dropInterval`) y el listener `keydown`. Solo `loop()` dibuja el tablero, así que la entrada se refleja en el siguiente frame.
- **HUD:** no es reactivo; tras cambiar `score`, `lines` o `level` hay que llamar `updateHUD()`.
- **Overlay:** `#overlay` sirve para pausa y game over; visibilidad vía clase `hidden`.

## Acoplamientos

- Cambiar `COLS`, `ROWS` o `BLOCK` exige ajustar `width`/`height` de `<canvas id="board">` en `index.html`.
- `drawNext()` asume canvas de 120×120 (rejilla 4×4 de 30 px), independiente de `BLOCK`.
- Controles documentados en dos sitios: panel de `index.html` y tabla del README.
