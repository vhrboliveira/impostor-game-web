# Impostor Game Web

Mobile-first React PWA of an in-person party game. The Go API lives in the `impostor-game`
repository, which holds the game rules (`docs/specification.md`, pt-BR) and the REST and
WebSocket contract (`docs/protocol.md`). `README.md` covers the structure, the UI system and the
hosting headers.

## Commands

- `pnpm dev` (proxies `/api` and `/ws` to the API on `localhost:8080`), `pnpm build`.
- `pnpm typecheck`, `pnpm lint`, `pnpm test` (Vitest); one file: `pnpm test src/path/File.test.tsx`.
- `/dev/gallery?screen=<name>` (dev builds only) renders every screen from fixtures, without the
  API: use it to check layout changes at phone size (e.g. 390x844).

Before finishing a change, run `pnpm typecheck`, `pnpm lint` and `pnpm test`.

## Language

- Code, comments, commits, file names and protocol identifiers are English.
- Only text shown to players is pt-BR. Server error codes are English and translated in
  `src/features/room/errorMessages.ts` (REST) and `serverErrors.ts` (WebSocket).

## Rules for changes

- No game rule runs on the client: the screen is a function of the server snapshot
  (`useRoomStore`), and actions are commands sent over the socket.
- Messages are validated with Zod (`src/realtime/protocol.ts`) before touching the store. Keep it,
  `roomApi.ts` and the error translations in sync with the API's `docs/protocol.md`.
- Dependency direction: `app -> pages -> features -> shared`; `realtime` is infrastructure.
  `shared` never imports `features`, `pages` or `realtime`. A feature imports another only through
  its `index.ts`, never in a cycle.
- Use the design tokens (`src/styles/tokens.css`) instead of raw values, the `Screen` layout for
  every screen, and the `shared/ui` kit.
- Animate only `transform` and `opacity`, and turn motion off under `prefers-reduced-motion`.
- The impostor and the other players must look the same on screen (same markup and colors, only
  the text differs); `src/test/look.ts` checks it.
- Sound and vibration are a bonus: `play()` runs inside the tap handler and failures are ignored.

## Gotchas

- TypeScript 7 (`@typescript/native`) runs `tsc`; typescript-eslint needs the TypeScript 6 API,
  installed as the `typescript` alias. Do not remove either.
- The production build injects a Content Security Policy (`src/pwa/csp.ts`) that the dev server
  does not have: anything new the page loads (a media `blob:`, another origin) works in dev and
  fails in production until the policy allows it.
- Workbox copies the route matchers of `src/pwa/cacheRoutes.ts` into `sw.js`: they must not use
  anything outside their own body.
- Files under `src/assets/sounds/memes/` build into `assets/memes/`, which the service worker
  caches on first use instead of at install.
