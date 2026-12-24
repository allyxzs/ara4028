# ARA 4028 · Chronicler — Example Scenarios

Worked examples for the June Festival **Chronicler**. Each scenario can be tried in `index.html` (local-first, EN/PT/ES) and mirrored with the Crystal core (`crystal run src/demo.cr`).

## 1. Neighborhood street party / Festa de rua / Fiesta barrial

- **Goal:** chronicle a small arraial for one street.
- **Inputs:** highlights, food stalls, quadrilha moments, quotes.
- **Chronicler output:** a dated chronicle ordered by arrival, food, music and thanks.
- **PT:** registre a festa de rua com barracas, quadrilha e memórias.
- **ES:** registra la fiesta barrial con puestos, baile y recuerdos.

## 2. School June Festival / Festa junina da escola / Fiesta escolar

- **Goal:** record classes, performances and family volunteers.
- **Inputs:** class list, performance notes, photos to caption.
- **Chronicler output:** a chronicle with captions and credits.
- **PT:** crônica da escola com legendas e créditos.
- **ES:** crónica escolar con pies de foto y créditos.

## 3. Family celebration / Celebração em família / Celebración familiar

- **Goal:** preserve a home celebration with traditional food and games.
- **Inputs:** menu (canjica, pamonha, milho), games, family stories.
- **Chronicler output:** a keepsake timeline for the family archive.
- **PT:** linha do tempo afetiva para o arquivo da família.
- **ES:** línea de tiempo afectiva para el archivo familiar.

## Verifying

```sh
crystal spec
node tests/run.mjs
```
