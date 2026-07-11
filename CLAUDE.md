# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start           # Dev server (ng serve)
npm run build       # Production build (runs config --environment=prod, then ng build --configuration=production)
npm run config      # Generate src/environments/environment.*.ts from env vars via set-env.js
npm run lint        # Format code with Prettier (--write, not just check)
npm test            # Run unit tests with Karma/Jasmine (no .spec.ts files exist yet — see #82)
```

To run a single test file, use:
```bash
npx ng test --include='**/auth.service.spec.ts'
```

There is no `build-themes` script and no `e2e`/Protractor target in this codebase — both were removed in the Angular 6 → 20 upgrade. Don't reference them.

### Environment Setup

Create a `.env` file at the repo root with the six `FIREBASE_*` vars (see `src/environments/firebase.example.ts` for the key names). Then run:

```bash
npm run config -- --environment=prod
```

**Known bug (tracked in #77/#78):** `npm run config` with no flags writes `environment.undefined.ts`, not `environment.ts` — it does nothing useful for local dev. Only `--environment=prod` currently populates the tracked `src/environments/environment.ts` that `ng serve` actually compiles (despite the flag name, the generated `environment.ts` still has `production: false`; `set-env.js` writes it unconditionally alongside `environment.prod.ts` whenever the prod path runs). Use the command above until those issues land.

## Architecture

**RetroMatic** is an Angular 20 + Firebase real-time retrospective tool. The stack is Angular Material for UI, `@angular/fire`'s modular API for Firebase bindings, and RxJS for reactive data streams.

### Data Model (Firebase Realtime Database)

```
retroboards/$id      → { creator, creatorId, name, dateCreated, timeZone, noteCount }
buckets/$id          → { retroboardId, creator, creatorId, name }
notes/$id            → { retroboardId, bucketId, creator, creatorId, message, voteCount, votes: {uid: bool} }
users/$uid           → { displayName, md5hash, favorites: {retroboardId: bool} }
bucketTemplates/$id  → { name, bucketNames: string[], creatorId }
```

### Key Services

- **`auth.service.ts`** — Firebase Auth wrapper. Exposes `user$` Observable and `userDetails` cache. Handles email/password, Google OAuth, and anonymous ("guest") login. Guest users get a random Star Wars character name via `unique-names-generator`.
- **`retroboard.service.ts`** — All CRUD for retroboards/buckets/notes/bucketTemplates via AngularFire. Also fires Google Analytics (`gtag`) events for key user actions — this is dead instrumentation pointing at a sunset Universal Analytics property (see #75); don't treat it as a working analytics integration.
- **`retro-state.service.ts`** — Small `BehaviorSubject`-backed store that shares the currently-open retroboard and its export data between `RetroBoardComponent` and `SidebarComponent`.
- **`export.service.ts`** — Converts retroboard data to Confluence-ready HTML table format. Pure function, no DI dependencies — the easiest service to unit test first.
- **`theme.service.ts`** — Simple light/dark toggle, persisted to `localStorage` under `rm-color-scheme`. Not the four-theme system described in older docs — see below.

### Routing

Routes are defined in `app.module.ts`. Canonical routes live under `/app` (shell, guarded by `AuthGuard`): `/app` (welcome) and `/app/retro/:id` (a board). `/login`, `/register`, `/resetpassword` are unguarded. `/home` and `/retroboard/:id` are **legacy redirects** to the `/app` equivalents, kept only for old bookmarks/links — don't add new navigation to them (see #64 epic; #65/#66 are open issues about leftover internal uses). Unauthenticated users hitting a guarded route are redirected to `/login` with a `returnUrl` query param.

### Theme System

There is no multi-theme `StyleManager`/`src/themes/` setup — that was removed. Theming today is a single light/dark toggle: `ThemeService` (`src/app/services/theme.service.ts`) flips a `light` class on `document.documentElement` and persists the choice to `localStorage`. Triggered from `TheHeaderComponent`.

### Component Communication

Components interact primarily through services (injected) and the Firebase real-time streams — there is minimal `@Input`/`@Output` between sibling components (the sidebar/app-shell pair is the main exception, using `@Input`/`@Output` plus `RetroStateService` for the currently-open board). The `RetroBoardComponent` is the largest component and manages all note/bucket/voting interactions for a live session.

### Known rough edges

This codebase has an open GitHub issue backlog from a recent audit (issues #50–#90 on `MassiveNerds/RetroMatic`), organized as epics: export correctness (#50), voting race conditions (#55), favorites (#58), legacy routing (#64), auth UX (#68), dev setup (#76), CI/testing (#81), security rules (#85), and bucket management (#88). Check there before assuming a rough edge you find is undiscovered.
