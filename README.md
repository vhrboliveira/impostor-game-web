# Impostor Game Web (PWA)

Mobile-first PWA of an in-person party game: everyone plays on their own phone, in the same room.
Players see a secret word, except one (the impostor); questions are asked and answered out loud,
and the app shows who asks whom, keeps a per-round history, and runs the votes and the scoring.

- Game rules (Portuguese) and the REST/WebSocket contract: `docs/specification.md` and
  `docs/protocol.md` in the API repository (`impostor-game`).
- Rules for changing this code (for people and AI agents): [AGENTS.md](AGENTS.md).

## Getting started

Requires Node.js >= 20.19 and pnpm.

```bash
pnpm install
pnpm dev
```

The dev server proxies `/api` and `/ws` to the API at `http://localhost:8080` (in the API
repository: `make db-up`, `make migrate-up`, `make seed`, `make dev`). `.env.example` lists the
optional `VITE_API_BASE_URL` / `VITE_WS_BASE_URL`, needed only when the API is on another origin.

To play with three players on one computer, open three tabs (each tab can be a different player).
On phones in the same Wi-Fi: `pnpm dev --host`, open `http://<computer-ip>:5173` and add that
origin to the API's `ALLOWED_ORIGINS`.

In dev builds, `/dev/gallery` renders every screen from fixtures, without the API
(`/dev/gallery?screen=voting`; the index lists all names).

| Script           | What it does                                                        |
| ---------------- | ------------------------------------------------------------------- |
| `pnpm dev`       | Vite dev server                                                     |
| `pnpm build`     | Type-check and production build (also generates the service worker) |
| `pnpm preview`   | Serves the production build locally                                 |
| `pnpm typecheck` | TypeScript project check                                            |
| `pnpm lint`      | ESLint                                                              |
| `pnpm format`    | Prettier                                                            |
| `pnpm test`      | Vitest (single run)                                                 |

`tsc` is TypeScript 7 (`@typescript/native`), while typescript-eslint still needs the TypeScript 6
API, installed as the `typescript` alias. Drop the alias once typescript-eslint supports 7.1+.

## Stack and structure

React + TypeScript (strict) + Vite, React Router, Zustand, Zod, CSS Modules with design tokens,
`vite-plugin-pwa`, Vitest + Testing Library.

```
src/
  app/          providers, router, root layout
  pages/        Home, Room, NotFound (compose features, no business logic)
  features/
    room/       create/join forms, lobby, host controls, connection banner, error translations
    round/      one component per phase + the phase switch
    history/    per-player history cursor, turn card, history viewer
    scoreboard/ scoreboard / podium
  realtime/     protocol (types + Zod), socket client, room store, session
  shared/       ui kit, config, lib
  styles/       tokens, reset, globals
  pwa/          service worker registration, update prompt, cache routes, build CSP
  dev/          screen gallery with fixtures (dev builds only)
```

The room screen is a function of the server snapshot (`useRoomStore`): it picks a component from
`round.phase`, and actions are commands sent over the socket. Purely local state (history cursor,
confirmation steps) stays in components.

## UI system

One column, thumb-reachable actions, big type (base 17px).

- **Tokens** (`styles/tokens.css`): colors, gradients, spacing, radii, shadows, type scale, tap
  sizes, easing and durations, safe-area insets.
- **Layout**: every screen uses `shared/ui/Screen` (header with `kicker`, `title`, `subtitle` and
  an `aside` for the countdown and the sound button; body; sticky `footer` for the actions). In a
  match every phase sits under `MatchBar` (round, theme, "⋯" menu).
- **Kit** (`shared/ui`): `Button`, `Choice`, `Avatar` (photo, or initials on a color derived from
  the name), `PlayerRow`, `Panel`, `Badge`, `ProgressBar`, `Countdown`, `EmptyState`,
  `WaitingDots`, `Icon`, `Sheet`/`ConfirmSheet`.
- **Hold to see** (`useHoldToReveal`, used by the reveal card and `SecretPeek`): both faces are
  stacked in one grid cell, so nothing moves while held, and it hides on release, sliding off,
  blur or going to the background. The impostor's and the others' markup is identical.
- **Impostor reveal** (`ImpostorReveal.tsx`, `impostorSpin.ts`): the result opens with a spotlight
  over the round's photos that stops on the impostor (2.6 s), skippable, at the end at once under
  reduced motion.
- **Motion**: `.phase-enter`, `.stagger` (with `--i`), pop-in, flip card, pulse. Only `transform`
  and `opacity`, all off under `prefers-reduced-motion`.

## Client behavior

- **Session**: `playerId` and token per room under `party:session:<CODE>` in `sessionStorage`
  (what this tab plays as) and `localStorage` (survives closing the app; adopted by a tab that has
  none), so several tabs can be different players. Sessions older than 24 hours are dropped
  (`realtime/session.ts`). Actions that need the token take it from `SessionContext`, never from
  storage, which another tab may have changed.
- **Connection**: the socket client pings every 25 seconds, reconnects with backoff and checks the
  connection when the app returns to the foreground (iOS suspends sockets). `4401`, `4403` and
  `4404` are final: the session is cleared and `RoomUnavailable` shows; any other close
  reconnects.
- **Errors**: REST and WebSocket error codes are translated in `features/room/errorMessages.ts`
  and `serverErrors.ts` (own keys only, so `constructor` is not a message); an unknown code shows a
  generic message, a request with no response `network_error`.
- **Photos**: `AvatarPicker` (no `capture`, so phones offer camera and gallery) and
  `shared/lib/avatarImage.ts` crop to a centered 768x768 JPEG. It is uploaded right after entering
  (a failure never blocks entering) and changed in the lobby (`MyAvatar`).
- **Sounds** (`shared/lib/sound.ts`): a bonus. Each file is fetched once and played from a `blob:`
  URL (Safari does not play media a service worker answers without range support), so the CSP
  allows `blob:` in `media-src`. `vote.mp3` is precached; the sound button plays a random file of
  `src/assets/sounds/memes/` (about 5 seconds each), never the same twice in a row.
- **Vibration** does not exist on iOS: the on-screen alert is the real cue.
- **Service worker**: caches only the app shell (and the meme sounds on first use); `/api` and
  `/ws` always go to the network. Updates are offered with a prompt, never applied mid-match.

## Hosting

The production build carries a Content Security Policy as a `<meta>` tag (`pwa/csp.ts`, injected
by `vite.config.ts`; the dev server has none, since hot reload needs inline scripts). The static
host must send the headers a `<meta>` cannot carry:

| Header                                      | Value                                                                               |
| ------------------------------------------- | ----------------------------------------------------------------------------------- |
| `Content-Security-Policy`                   | `frame-ancestors 'none'` (plus the policy of the meta tag, if the host can send it) |
| `Strict-Transport-Security`                 | `max-age=31536000; includeSubDomains` (HTTPS only)                                  |
| `X-Content-Type-Options`                    | `nosniff`                                                                           |
| `Referrer-Policy`                           | `no-referrer`                                                                       |
| `Permissions-Policy`                        | `camera=(self), microphone=(), geolocation=()`                                      |
| `Cache-Control` on `sw.js` and `index.html` | `no-cache` (updates reach installed apps)                                           |

The `Dockerfile` builds with Node and serves `dist/` with unprivileged nginx on port 8080, sending
those headers (`nginx/`), caching the hashed `assets/` for good and answering unknown paths with
`index.html`. It is built and run by the API repository's `deploy/` stack, on the same origin as
the API.

## Open items

- Final game name, icons and a self-hosted display font.
- Countdowns use the device clock against the server's deadlines (no skew correction).
- Playwright end-to-end tests with several players.
- `pnpm-workspace.yaml` overrides `glob` to `^14.0.2` (a build-only advisory in `workbox-build`):
  drop it once `workbox-build` moves past it.
