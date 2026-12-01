# Vue 3 + Vite Chessboard Demo

A Vue 3 + Vite project that renders an interactive chessboard using `vue3-chessboard`.

## Project Setup

### Install Dependencies
```bash
npm install
```

## Development

### Run Dev Server
```bash
npm run dev
```

This will start the development server with Hot Module Replacement (HMR) enabled. Open your browser and navigate to:
```
http://localhost:5173/
```

The application will automatically reload when you make changes to any Vue components.

To expose the app for mobile testing on local network:
```bash
npm run dev -- --host
```
Check ip-address of the wifi adapter with ipconfig.

## Build Timestamp

The start page shows when the app was built (UTC, e.g. `Build: 2026-10-27 21:30 UTC`). The timestamp is injected by Vite at build time via `define` in `vite.config.ts`; in dev mode it shows when the dev server was started.

## Example Games

The start page lists example games loaded from a Google Sheet (`src/utils/googleSheets.ts`). Each row uses these columns:

- `label`: the game's name
- `fen`: the starting position (rows without a FEN are skipped)
- `description`: an optional 1–2 sentence description, shown under the name on the start page only

Pressing a game's play button opens it on the chessboard page.

## Engine Level

The computer opponent is [Stockfish](https://stockfishchess.org/) running in a web worker. Its strength is set with a single **Level 1–10** slider in the engine settings dialog (gear button); the current level is shown above the board. The default is level 10.

Stockfish has no standard 1–10 scale. Like other chess apps (Lichess uses levels 1–8), this app pairs Stockfish's `Skill Level` option (0–20) with a search depth for each level. Stockfish picks its move at about depth Skill Level + 1, so the depth grows together with the skill:

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Skill Level | 0 | 2 | 4 | 7 | 9 | 11 | 13 | 16 | 18 | 20 |
| Search depth | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 18 | 22 |

The table is `ENGINE_LEVELS` in `src/utils/logic.ts`. Higher levels play stronger but take longer per move.

## Testing

Unit tests use [Vitest](https://vitest.dev/) and live next to the code (`*.test.ts`).
```bash
npm test            # run once
npm run test:watch  # re-run on file changes
```

## Type Checking

The project is written in TypeScript (`<script setup lang="ts">` in Vue components). Vite only strips types, so type errors are caught by `vue-tsc`:
```bash
npm run typecheck
```
`npm run build` runs the type check first and fails on type errors.

## Build

### Build for Production
```bash
npm run build
```

This creates an optimized production build in the `dist/` directory.

### Preview Production Build
```bash
npm run preview
```

This allows you to preview the production build locally before deployment.

## Project Structure

```
src/
├── main.ts           # App entry point
├── env.d.ts          # Global type declarations (Vite, __BUILD_TIME__)
├── App.vue           # Root Vue component (renders the current route)
├── router.ts         # Routes: / (start page), /play (chessboard)
├── pages/
│   └── HomePage.vue        # Start page
├── components/
│   ├── Main.vue            # Chessboard page
│   └── EngineSettings.vue  # Engine settings dialog
└── utils/            # Stockfish wrapper, Google Sheets loader, example games

index.html           # HTML template
vite.config.ts       # Vite configuration
tsconfig*.json       # TypeScript configuration (app + Node tooling)
package.json         # Dependencies and scripts
```

## Learn More

- [Vue 3 Documentation](https://vuejs.org/)
- [Vite Documentation](https://vitejs.dev/)
- [vue3-chessboard](https://github.com/qwerty084/vue3-chessboard)
