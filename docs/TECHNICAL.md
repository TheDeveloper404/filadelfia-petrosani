# Documentație tehnică — filadelfia-petrosani.ro

## Stack

| Tehnologie | Versiune (`package.json`) | Rol |
|---|---|---|
| React | 19 | UI framework |
| TypeScript | 5 | Type safety |
| Vite | 8 | Build tool |
| TailwindCSS | 3 | Styling |
| React Router | 7 | Routing |
| Hono + `@hono/node-server` | 4 / 2 | Server API (`server/index.ts`) |
| SQLite (`node:sqlite`) | Node 26 pe server | Conținut editabil din Admin |
| vite-plugin-pwa | 1 | PWA (service worker) |
| Playwright | 1 | Teste e2e |
| Vitest | 4 | Teste unitare |

Hosting: VPS (nginx static + reverse-proxy `/api/*` către serverul Node, pm2). Nu mai folosește
Firebase sau Vercel.

---

## Setup local

```bash
git clone <repo-url>
cd filadelfia-petrosani
npm install
npm run dev         # frontend, http://localhost:5173
npm run dev:server  # server API, http://localhost:3001 — necesar pentru /api/*
```

Variabilele de mediu ale serverului (citite doar server-side, fără prefix `VITE_`) sunt listate în
`README.md` §„Configurare".

---

## Structura proiectului

```
api/                 handlere server montate de server/index.ts
  live-status.ts, admin-login.ts, admin-logout.ts, db-read.ts, db-write.ts, contact.ts
  _auth.ts, _db.ts, _slack-alert.ts   (helpere)
server/index.ts      server Hono
src/
├── pages/           HomePage, LivePage, ReadingPlanPage, ContactPage, AdminPage, DespreNoi
├── components/      Nav, Footer, Layout, LivePlayer, EventCard, MiniCalendar, ... + ui/
├── data/            site-config, schedule, events, verses, reading-plan, holidays (.json)
├── lib/
│   ├── db.ts        dbRead / dbWrite — fetch către /api/db-read și /api/db-write
│   └── utils.ts
├── utils/           date.ts, schedule.ts, verse.ts, holidays.ts (logică pură)
├── styles/          global.css, admin.css
└── sw.ts            service worker
```

---

## Date (SQLite)

Stocare key-value în SQLite (`api/_db.ts`), fișierul `./data/app.db` (sau `DB_PATH`).

Chei permise (aceeași listă în `api/db-read.ts` și `api/db-write.ts`): `events`, `schedule`,
`maintenanceBanner`, `announcementBanner`.

- **Citire publică**: `GET /api/db-read`.
- **Scriere**: `/api/db-write`, doar cu sesiune de admin (cookie semnat emis de `/api/admin-login`).

```ts
import { dbRead, dbWrite } from '@/lib/db';

const events = await dbRead<Event[]>('events');
await dbWrite('events', updatedEvents);
```

---

## Deploy

Manual, pe VPS: build frontend + bundle server, copiate în `/var/www/filadelfia/`. Nu există
deploy automat la push. Procedura completă stă în documentația internă a proiectului (nu în repo).

```bash
npm run build      # generează dist/
npm run preview    # previzualizează build-ul local
```

---

## Teste

### E2E (Playwright — proiectele `Desktop Chrome` și `Mobile Chrome`)
```bash
npm run test:e2e                             # Desktop Chrome
npm run test:e2e:visual                      # doar testele vizuale
npx playwright test --project="Mobile Chrome" # doar mobile
npx playwright test --update-snapshots       # actualizează visual baselines
```

### Unit (Vitest)
```bash
npm test
```

CI (`.github/workflows/ci.yml`) rulează gitleaks, `npm audit` (producție: high; tot: critical), `npm test`,
`npm run check` și `npm run build`; nu rulează Playwright. Separat: `codeql.yml`, `semgrep.yml`, alerta
Dependabot pe Slack.

---

## Configurare site

Editează `src/data/site-config.json` pentru:
- Nume biserică, tagline, descriere
- Adresă și link hartă
- Link-uri YouTube și Facebook
- Ferestre de timp pentru detectarea live-ului

---

## Performanță

- Imagine hero preloaded (`/images/hero.webp`, `index.html`)
- Citirile de evenimente sunt aplicate în `startTransition` (`src/pages/HomePage.tsx`)
- Cache `localStorage` pentru events și schedule (fallback instant)
