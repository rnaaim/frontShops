# CLAUDE.md — AI Assistant Guide for frontShops

This document describes the codebase structure, development workflows, and conventions for AI assistants (and developers) working on this project.

---

## Project Overview

**frontShops** is an Angular 5 single-page application (SPA) for discovering and managing favorite shops. Users can register, log in, browse nearby shops sorted by geographic distance, and like/dislike shops. It consumes a Symfony-based REST API backend.

- **Companion backend:** https://github.com/rnaaim/myshops
- **Backend runs locally at:** `http://localhost:8000`
- **Frontend runs locally at:** `http://localhost:4200`

---

## Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Framework | Angular | 5.0.0 |
| Language | TypeScript | 2.4.2 |
| Reactive programming | RxJS | 5.5.2 |
| UI library | Angular Material | 5.0.4 |
| CSS framework | Bootstrap 3 (Bootswatch journal theme, CDN) | 3.x |
| Authentication | angular2-jwt | 0.2.3 |
| Unit tests | Jasmine + Karma | 2.6.2 / 1.7.0 |
| E2E tests | Protractor | 5.1.2 |
| Build tool | Angular CLI | 1.6.3 |
| Linter | TSLint + codelyzer | 4.0.1 |
| Package manager | npm | — |

---

## Repository Structure

```
frontShops/
├── src/
│   ├── app/
│   │   ├── login/                   # Login feature module
│   │   │   ├── login.component.ts
│   │   │   ├── login.component.html
│   │   │   └── login.component.spec.ts
│   │   ├── register/                # Registration feature module
│   │   │   ├── register.component.ts
│   │   │   ├── register.component.html
│   │   │   └── register.component.spec.ts
│   │   ├── shop/                    # Shop browsing feature module
│   │   │   ├── shop.component.ts
│   │   │   ├── shop.component.html
│   │   │   └── shop.component.spec.ts
│   │   ├── user/                    # User's liked shops feature module
│   │   │   ├── user.component.ts
│   │   │   ├── user.component.html
│   │   │   └── user.component.spec.ts
│   │   ├── app.component.ts         # Root component
│   │   ├── app.component.html
│   │   ├── app.component.spec.ts
│   │   ├── app.module.ts            # Root module with routing & DI config
│   │   ├── authGuard.ts             # CanActivate route guard
│   │   ├── login.service.ts         # Auth service (login, register, JWT)
│   │   ├── shop.service.ts          # Shop data service (CRUD, like/dislike)
│   │   ├── shop.model.ts            # Shop TypeScript interface/model
│   │   ├── sortByDistance.pipe.ts   # Custom pipe: sort shops by distance
│   │   ├── mypipe.module.ts         # Module that declares/exports the pipe
│   │   └── data.ts                  # Local/mock data (if needed)
│   ├── environments/
│   │   ├── environment.ts           # Development environment variables
│   │   └── environment.prod.ts      # Production environment variables
│   ├── assets/                      # Static assets (images, external CSS/JS)
│   ├── index.html                   # SPA root HTML
│   ├── main.ts                      # Bootstrap entry point
│   ├── test.ts                      # Karma/webpack test entry point
│   ├── styles.css                   # Global CSS styles
│   ├── polyfills.ts                 # Browser polyfills (ES5+)
│   ├── tsconfig.app.json            # TypeScript config for application
│   └── tsconfig.spec.json           # TypeScript config for tests
├── e2e/                             # End-to-end tests (Protractor)
│   ├── app.e2e-spec.ts
│   ├── app.po.ts                    # Page Object Model helper
│   └── tsconfig.e2e.json
├── .angular-cli.json                # Angular CLI project configuration
├── .editorconfig                    # Editor formatting rules
├── .gitignore
├── karma.conf.js                    # Karma test runner configuration
├── package.json                     # Dependencies and npm scripts
├── protractor.conf.js               # Protractor E2E configuration
├── tsconfig.json                    # Root TypeScript configuration
├── tslint.json                      # TSLint rules
└── README.md
```

---

## Development Workflow

### Setup

```bash
git clone https://github.com/rnaaim/frontShops.git
cd frontShops
npm install
```

### Daily Development Commands

```bash
# Start development server (http://localhost:4200, auto-reload on save)
npm start
# or
ng serve

# Run unit tests (watch mode by default)
npm test
# or
ng test

# Run TSLint
npm run lint
# or
ng lint

# Run E2E tests (requires dev server running)
npm run e2e
# or
ng e2e

# Production build (output to /dist)
npm run build
# or
ng build --prod
```

---

## Architecture & Patterns

### Module Structure

The app uses **feature modules** co-located with their components. All feature modules are declared in the root `AppModule` (`app.module.ts`), which also configures routing.

### Routing

Routes are defined in `app.module.ts` using `RouterModule.forRoot()`. Protected routes use `Myguard` (the `AuthGuard`).

| Route | Component | Protected |
|---|---|---|
| `/login` | LoginComponent | No |
| `/register` | RegisterComponent | No |
| `/shop` | ShopComponent | Yes |
| `/user` | UserComponent | Yes |

### Authentication

- JWT token stored in `localStorage` under the `loggedUser` key.
- `LoginService` wraps login/register HTTP calls and exposes `isLoggedIn()` using `angular2-jwt`'s `tokenNotExpired()`.
- `AuthGuard` (`authGuard.ts`) implements `CanActivate` — redirects to `/login` if no valid token.
- Bearer token injected manually in HTTP headers for protected API calls.

### Services

| Service | File | Responsibility |
|---|---|---|
| `LoginService` | `login.service.ts` | Login, register, logout, token management |
| `ShopService` | `shop.service.ts` | Fetch all shops, fetch user's shops, like/dislike |

Both services use Angular's `HttpClient` and return `Observable<T>`. Components call `.subscribe()` on the returned Observables.

### Custom Pipe

`SortingByDistancePipe` (`sortByDistance.pipe.ts`) sorts an array of objects by a given property key. Declared in `MypipeModule` and imported into `AppModule`.

### Geolocation & Distance

`ShopComponent` uses the browser `navigator.geolocation` API to get the user's position, then calculates distances to shops using the Haversine formula. Results are sorted via `SortingByDistancePipe`.

### Dislike Persistence

Disliked shops are tracked in `localStorage` with a 2-hour expiration window, preventing repeat dislikes within the same session.

---

## Backend API Endpoints

The backend base URL is `http://localhost:8000`. Change this in the relevant services if the backend runs elsewhere.

| Method | Endpoint | Purpose | Auth required |
|---|---|---|---|
| `POST` | `/login_check` | Get JWT token | No |
| `POST` | `/user/create` | Register new user | No |
| `GET` | `/api/shops` | List all shops | Yes |
| `GET` | `/api/user/shops` | List user's liked shops | Yes |
| `PUT` | `/api/shop/like/:id` | Like a shop | Yes |
| `PUT` | `/api/shop/dislike/:id` | Dislike a shop | Yes |

---

## Code Conventions

### Naming

| Entity | Convention | Example |
|---|---|---|
| Components (selector) | kebab-case with `app-` prefix | `app-shop`, `app-login` |
| Classes / Interfaces | PascalCase | `ShopComponent`, `LoginService`, `Shop` |
| Methods / Variables | camelCase | `getShops()`, `currentUser` |
| Files | kebab-case | `shop.component.ts`, `login.service.ts` |

### TypeScript

- **Target:** ES5; **Module system:** CommonJS (via Angular CLI bundling).
- Decorators (`@Component`, `@Injectable`, etc.) and decorator metadata are enabled.
- Strict typing is encouraged — avoid `any` unless necessary.
- Always provide return types for public service methods.

### Formatting (enforced by `.editorconfig` + TSLint)

- **Indentation:** 2 spaces (no tabs).
- **Quotes:** Single quotes for strings.
- **Semicolons:** Required.
- **Max line length:** 140 characters.
- **Trailing whitespace:** Must be trimmed.
- **Final newline:** Required at end of file.
- **Triple equals (`===`):** Always use strict equality.

### Angular-Specific Rules (TSLint / codelyzer)

- Component selectors must be **kebab-case** (e.g., `app-shop`).
- Directive selectors must be **camelCase attribute** style.
- Angular lifecycle interfaces must be explicitly declared (e.g., `implements OnInit`).
- No `console.debug`, `console.info`, `console.time`, or `console.trace` calls.
- No `debugger` statements in committed code.

---

## Testing

### Unit Tests (Jasmine + Karma)

- Spec files live alongside source files: `*.spec.ts`.
- Run on port **9876** in Chrome.
- Coverage output: `./coverage/` directory (HTML + LCOV formats).
- `TestBed` is used to configure Angular testing modules.

Spec files exist for:
- `app.component.spec.ts`
- `login.component.spec.ts`
- `register.component.spec.ts`
- `shop.component.spec.ts`
- `user.component.spec.ts`
- `login.service.spec.ts`
- `shop.service.spec.ts`

### E2E Tests (Protractor)

- Specs located in `e2e/`.
- Uses **Page Object Model** pattern (`app.po.ts`).
- Requires the dev server to be running on `http://localhost:4200`.
- Direct connect to ChromeDriver (no Selenium server needed).

---

## Environment Configuration

Edit `src/environments/environment.ts` for development settings and `src/environments/environment.prod.ts` for production. The Angular CLI swaps these automatically during `ng build --prod`.

Currently, API base URL is hardcoded in the services. If you need to make it environment-driven, add an `apiUrl` property to both environment files and reference `environment.apiUrl` in services.

---

## Key Files for AI Assistants

When modifying this codebase, pay attention to:

1. **`src/app/app.module.ts`** — All modules, providers, and routes are registered here. Adding a new feature requires updating this file.
2. **`src/app/login.service.ts`** — Central auth logic. Any auth change affects guarded routes.
3. **`src/app/shop.service.ts`** — All shop-related HTTP calls. API changes go here.
4. **`src/app/shop.model.ts`** — The `Shop` interface. Changing the model requires updating templates and services.
5. **`src/app/authGuard.ts`** — Route protection logic.
6. **`src/app/sortByDistance.pipe.ts`** — Custom sorting pipe used in shop template.
7. **`.angular-cli.json`** — Build configuration; adding new global styles/scripts goes here.
8. **`tslint.json`** — Linting rules; run `ng lint` to verify compliance after changes.

---

## Common Pitfalls

- **No SCSS:** The project uses plain CSS. Do not introduce SCSS/LESS without updating `.angular-cli.json`.
- **Angular 5, not 6+:** The API surface differs from modern Angular. Use `HttpClient` (not the deprecated `Http`), but be aware that `HttpClientModule` patterns differ slightly from Angular 6+.
- **angular2-jwt 0.2.x API:** This is an older version. Token checks use `tokenNotExpired()` (imported from `angular2-jwt`), not the newer `JwtHelperService` pattern.
- **RxJS 5.x operators:** Operators are imported from `rxjs/add/operator/*` (patching style), not the pipeable `pipe()` style introduced in RxJS 6.
- **Bootstrap via CDN:** Bootstrap is loaded from CDN in `index.html`, not via npm. Do not add Bootstrap to `package.json`.
- **Backend must be running:** The app has no mock data layer for the API — `ng serve` alone is not sufficient for full functionality; the backend at `http://localhost:8000` must also be running.
