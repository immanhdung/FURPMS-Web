# FURPMS Web: the React SPA for the research management system

![React 19](https://img.shields.io/badge/React-19-087EA4?logo=react&logoColor=white)
![TypeScript 6](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind 4](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![TanStack Query 5](https://img.shields.io/badge/TanStack_Query-5-FF4154?logo=reactquery&logoColor=white)

FURPMS runs a university research grant cycle end to end: a call for proposals, submission, council review, contracts, disbursement, progress reports, acceptance and settlement. This repository is the client: one React 19 single-page app that serves four role portals in Vietnamese and English.

The SPA does not reimplement the rules of the process. Every guard, budget cap and status badge you see here mirrors a rule the API already enforces, and the API still rejects the request if the UI is bypassed. That split is deliberate: the browser owns presentation and navigation, the server owns authority.

| | |
|---|---|
| **Demo** | Not hosted. Runs locally against the API, or with no backend at all, see [Getting started](#getting-started) |
| **API repo** | [trunghq54/FURPMS_BEv2](https://github.com/trunghq54/FURPMS_BEv2) (.NET 8, PostgreSQL 16) |
| **Size** | 47 page components · 56 data hooks · 58 API modules · 54 type files · ~41k lines in `src` |
| **Languages** | Vietnamese (default) and English, roughly 2,000 keys each |
| **Roles** | `Admin` · `Staff` (research office) · `Faculty` (principal investigator) · `ReviewCommittee` |

## Table of contents

- [What this is](#what-this-is)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Engineering notes](#engineering-notes)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Scripts](#scripts)
- [Routes and permissions](#routes-and-permissions)
- [Conventions](#conventions)
- [Known limitations](#known-limitations)
- [Deployment](#deployment)
- [License and contact](#license-and-contact)

## What this is

Four portals, one bundle, one login:

| Portal | Role | What it covers |
|---|---|---|
| **Administration** | `Admin` | Users, research types, cycles and deadlines, organizational units, rubric criteria, analytics, system settings |
| **Research office** | `Staff` | Proposal screening and review rounds, council formation, meetings and minutes, contracts, disbursement, deliverables, final reports, settlement |
| **Principal investigator** | `Faculty` | Proposal wizard, change requests, progress reports, deliverables, meetings, contract amendments, project timeline, final report |
| **Reviewer** | `ReviewCommittee` | Invitations, assigned councils, rubric scoring per criterion, acceptance dossier, minutes |

A person who holds several roles switches portal from the header without logging out, and the app remembers that choice per account.

## Screenshots

Captured from the running SPA against the seeded demo database. The screenshots show the Vietnamese interface; the switch in the header renders the same screens, labels and error messages in English.

| | |
|---|---|
| **PI dashboard**: proposals by status, deadlines and open cycles | **Proposal budget**: per-category caps of Article 15, the conference line flagged at 41% of a 30% cap |
| ![PI dashboard](docs/screenshots/01-pi-dashboard.png) | ![Proposal budget](docs/screenshots/02-budget-cap.png) |
| **Project timeline**: one row per contract, milestones (reports, disbursements, closing) expand in place | **Council creation**: candidates annotated with field match and current council load |
| ![Project timeline](docs/screenshots/03-project-timeline.png) | ![Council creation](docs/screenshots/04-council-management.png) |
| **Reviewer workspace**: document preview, AI strengths and weaknesses, rubric scoring with per-criterion comments | **Contract detail**: value, 30/30/30/10 rounds, evidence per disbursement |
| ![Reviewer workspace](docs/screenshots/05-reviewer-scoring.png) | ![Contract detail](docs/screenshots/06-contracts.png) |
| **Progress reports**: rounds opened against the signed contract, with due dates and draft state | **Admin dashboard**: cycle, proposal, council and contract counters, submission trend, review progress |
| ![Progress reports](docs/screenshots/07-progress-reports.png) | ![Admin dashboard](docs/screenshots/08-admin-dashboard.png) |

## Architecture

```mermaid
flowchart TB
    subgraph Client["Browser: one React bundle"]
        Router["AppRouter<br/>ProtectedRoute, RoleGuard"]
        Pages["Feature pages<br/>src/features/*"]
        Hooks["Data hooks<br/>TanStack Query"]
        Stores["Zustand stores<br/>session, active role, theme"]
        I18n["i18next<br/>vi / en"]
        Services["API modules<br/>src/services/api"]
        Axios["axiosClient<br/>Bearer token, error mapping"]
    end
    Api["FURPMS API<br/>.NET 8, JWT"]
    Db[("PostgreSQL 16")]

    Router --> Pages
    Pages --> Hooks
    Pages --> Stores
    Pages --> I18n
    Hooks --> Services
    Services --> Axios
    Axios -->|"JSON, multipart, blob"| Api
    Api --- Db
```

One direction per layer, and nothing skips a step:

1. **A page never calls `fetch` or `axios`.** It calls a hook such as `useContracts()` or `useReviewScoring()`.
2. **A hook owns the query key, the cache and the mutation.** All keys live in `src/services/queryKeys.ts`, so an invalidation is a single string, never a hand-written array.
3. **A service module mirrors the API surface.** `contract.service.ts` maps one-to-one onto the contract endpoints of the backend, so a contract change is traceable on both sides.
4. **`axiosClient` is the only place that knows about tokens, base URLs, timeouts and error shapes.** Everything above it sees an `ApiError` with a ready to display message.

State is split by lifetime: session and active role in `auth.store.ts`, unread notifications in `notification.store.ts`, theme and the command palette in `ui.store.ts` (persisted), everything from the server in TanStack Query. No server data is copied into a store.

## Engineering notes

Ten problems where the obvious implementation is wrong, and what the code does instead.

### 1. The route table is generated from the sidebar config

`src/constants/nav.ts` declares every screen once, with the label key, icon, path and the roles allowed to open it. `src/app/router/routes.ts` folds that list into `APP_ROUTE_GROUPS`, and `AppRouter` renders one guarded route per group. Adding a screen means adding one array entry, not three edits in three files.

The trade-off is sharp and worth stating: removing an entry from `NAV_ITEMS` does not hide a page, it deletes the page's route. The config has a comment saying so, because it has already bitten us: when Settings and Notifications were moved to a separate bottom array and the merge back into `NAV_ITEMS` was forgotten, every role lost the Settings page, not just its menu entry. Hiding an item while keeping its URL alive is done with the `hidden` flag instead: `/assignments` still resolves for old bookmarks after the feature was merged into the council screens.

### 2. Guards follow the active role, not the roles array

A user can hold `Staff` and `Faculty` at once. Checking `user.roles.includes("Staff")` to decide whether to show a button is true even while that person is working in the lecturer portal, so the contract screen kept offering "schedule disbursement" and "confirm payment" to someone who had switched away from the research office.

`RoleGuard`, `useActiveRole()`, `useIsAdmin()` and `useIsManaging()` all read the single `activeRole`, and the sidebar is filtered from the same value. The rule is simple to state and easy to test: what you can see is what the portal you are standing in can do.

This is a presentation boundary, not a security one. The token carries the real roles and the API authorises on those, so a multi-role user who calls the endpoint directly is still allowed. Hiding is the UI's job; refusing is the server's.

The chosen role is stored per user id (`furpms-active-role:<userId>`). A shared key meant that if user A picked the lecturer portal and logged out, user B on the same machine could be dropped straight into a portal they never selected, and then hit "you do not have access" on their own dashboard. The legacy shared key is deleted on every login so old browsers clean themselves up.

### 3. Role switching and React Router 7 transitions

Switching portal does two things back to back: write `activeRole` to the store, then `navigate("/dashboard")`. That looked atomic and was not.

React Router 7 wraps every location change in `React.startTransition`, while a zustand store read through `useSyncExternalStore` cannot be deferred, it always renders synchronously. React therefore committed one frame with the new role and the old URL. The guard of the page you were leaving saw a role that is not allowed there and rendered `<Navigate to="/unauthorized" replace>`, overwriting the navigation to the dashboard that was still in flight. Result: choosing "Lecturer" while standing in `/contracts` produced "You do not have access to this page" instead of a dashboard.

The fix is one prop, `<BrowserRouter useTransitions={false}>`, applied at the only place where the assumption lives. Every route is lazy, so the cost is that a first visit shows `PageLoader` instead of holding the previous screen while the chunk downloads. Being dropped on the wrong page is worse than seeing a spinner for 200 ms.

### 4. Server errors keep the sentence the server wrote

The API returns `{ message, errorCode, errors, details }`. The client resolves text in this order:

1. `errors.<errorCode>` in the current language, but **only for specific codes** (`PERM_CHAIR_ONLY`, `AUTH_PASSWORD_INCORRECT`, `BUDGET_EXCEEDED` and so on), with `details` fed in as interpolation values.
2. The server's own `message`, when the code is not translated or when it is a container code.
3. A generic sentence derived from the HTTP status, when the server is unreachable and sent no body.

The middle of that list used to be missing. Four codes are containers produced by the global exception mapping: every `InvalidOperationException` in the whole backend becomes `CONFLICT`, every `ArgumentException` becomes `VALIDATION_FAILED`. Because the first rule accepted any known code, every 409 and every 400 in the product rendered one meaningless sentence, including cases where the server had written a genuinely useful explanation such as "this round already has 2 projects, it cannot be deleted" or "an extension is limited to half the project duration under Decision 543, article 10.4". Those four codes now yield to the server's message.

Two smaller decisions follow from the same principle. Messages are translated in the client, not baked into API responses, so an English user gets English errors. And `401` means one thing only, "not signed in": the interceptor clears the token and notifies the app. Changing your password with the wrong current password returns 400 on purpose, because logging a signed-in user out for a typo is absurd, and had happened.

### 5. AI calls get their own timeout

The default request timeout is 15 seconds, which is right for a list endpoint and wrong for a language model. Generating a proposal summary from the uploaded document measured 36 seconds, and the reviewer feedback measured 54: the model has to read the file before it writes anything.

The 15 second default cut every one of those calls. The server finished and saved the result anyway, but the browser had already given up and shown an error, which is what "the AI feature is broken" looked like during a demo. `AI_TIMEOUT_MS = 180_000` is now applied only to the handful of paths that really call a model, through `ai.service.ts`. The global default stays short, because a normal screen hanging for a minute is worse than failing fast, and `useAiCooldown` stops double submissions while one is in flight.

### 6. Files carry the token, so they are fetched as blobs

The obvious way to open an uploaded document is `<a href={document.storageUrl}>`. Every download endpoint is `[Authorize]`, the JWT lives in storage rather than a cookie, and an anchor tag sends no `Authorization` header, so the link always answered 401. Under `npm run dev` it broke earlier and louder: a relative `/api/...` resolved against the Vite origin and returned 404 from the dev server.

`src/services/api/fileDownload.ts` fetches the file as a blob through `axiosClient`, rewrites the `/api` prefix the backend includes (the base URL already has it) and opens an object URL, so the browser decides between preview and download. Links a PI typed in by hand are a different case: they are validated to be `http` or `https` with a real hostname and opened with `noopener,noreferrer`, never resolved against our origin.

Uploads carry the mirror image of the same lesson. `axiosClient` deliberately sets no default `Content-Type`: axios adds `application/json` for object bodies and the correct multipart boundary for `FormData`, but a hardcoded default header overrode both, and every file upload failed with `415 Unsupported Media Type` while the request body was perfectly fine.

### 7. A session has two lifetimes, not one

"Remember me" is not a checkbox that does nothing. `tokenStorage` writes the JWT to `localStorage` when it is ticked and to `sessionStorage` when it is not, and reads both, so a shared machine can be used in a way that closes with the tab.

Bootstrapping is equally explicit. On load, while the shell waits, `useBootstrapAuth` asks `/auth/me` for the current user (when a token exists) before the first protected route renders, which both validates a stored token and refreshes the user's role list. Without that step a stale token renders a full shell and then 401s on the first query.

The last piece is the redirect after login. `ProtectedRoute` saves the page you asked for, but that page may belong to the account that was signed in before, on the same tab: a staff member leaves `/contracts` open, a reviewer signs in, and honouring the saved path would land the reviewer on `/unauthorized` one second after a successful login. `canRoleAccessPath()` checks the prefix against the route groups of the role that was just resolved, and falls back to the dashboard.

### 8. The interface language is a stored choice, not a guess

`i18next` is configured with the browser language detector but with exactly one source: `localStorage["furpms-lang"]`. Detecting `navigator.language` looks like a courtesy and is a small disaster here, because many Vietnamese lecturers run an English or en-US browser and would get an English interface on first visit while the process, the forms and the templates around them are Vietnamese. The default is Vietnamese; the choice persists; the header switch is the only thing that changes it.

Error messages are translated through the same bundle, keyed by `errorCode` (`errors.PERM_CHAIR_ONLY`). Every string in the product, including statuses, table headers, empty states and toasts, lives in `src/i18n/locales/vi.ts` and `en.ts`, about 2,000 keys each. The two files are kept in step by hand, which is a stated limitation rather than a hidden one.

### 9. Environment files are committed on purpose

Three modes, three committed files:

| Command | File | API |
|---|---|---|
| `npm run dev` | `.env.development` | `http://localhost:5068/api`, the backend on your machine |
| `npm run dev:remote` | `.env.remote` | an API running elsewhere; the committed URL is a placeholder you replace |
| `npm run build` | `.env.production` | the API the build talks to, `http://localhost:5068/api` until you host one |

They are in git so that a fresh clone works without asking anyone for a URL, and `.env.example` spells out the precedence order for per-machine overrides. The file also carries the warning that matters: do not point `.env.development` at a shared API, because then everyone's `npm run dev` writes experiments, deletes and seeds straight into that database, and one person's mistake becomes everyone's.

Vite inlines these at build time, so changing production configuration means rebuilding and redeploying. A host level variable with the same name overrides the file, which is how a Vercel deployment is configured without touching the repository.

Mock mode is a separate switch: `VITE_USE_MOCK_API=true` starts MSW in the browser (`src/mock` plus `public/mockServiceWorker.js`) and the app runs with no backend at all, which is enough to open every screen and check layout.

### 10. Query defaults are opinionated

The shared `QueryClient` decides four things once, so no screen has to remember them:

- **No retry on 401, 403 or 404.** A rejected request will not become a success by asking again, and retrying a 404 three times only makes a broken link slower.
- **Two retries otherwise**, which absorbs a flaky network without hiding an outage.
- **60 second `staleTime`, no refetch on window focus.** This is an administrative workflow, not a live dashboard: data changes when a colleague submits something, not every few seconds, and a refetch on every alt-tab is noise.
- **No retry on mutations.** A retried `POST /disbursements` is a second disbursement.

Query keys are centralised in `src/services/queryKeys.ts`, so a mutation invalidates a named key instead of a copy of an array, and the compiler catches the typo when someone renames a domain.

## Tech stack

| Layer | Choice | Notes |
|---|---|---|
| UI runtime | React 19.2 | Concurrent rendering, used knowingly in the router discussion in note 3 |
| Language | TypeScript 6 | `strict`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`, `verbatimModuleSyntax`; `npm run build` refuses to bundle until the typecheck passes |
| Build | Vite 8 | `@` alias to `src`, dev server on `5173`, static output in `dist/` |
| Styling | Tailwind 4 + `@tailwindcss/vite` | CSS-first configuration in `index.css`, no `tailwind.config.js` |
| Components | shadcn/ui on `radix-ui` primitives | Source in `src/components/ui`, variants with `class-variance-authority`, merged with `tailwind-merge` |
| Server state | TanStack Query 5 | Defaults in note 10, keys centralised in one file |
| Client state | Zustand 5 | Three small stores, `persist` only for UI preferences |
| Routing | react-router-dom 7 | Lazy routes, nested guards, `useTransitions={false}` |
| Forms | react-hook-form 7 + Zod 4 | One schema file per form, colocated with it, typed with `z.infer` |
| Tables | TanStack Table 8 | Wrapped once in `DataTable` with toolbar, pagination and row actions |
| Charts | Recharts 3 | Shared theme and a `ChartEmpty` fallback so an empty cycle does not render a blank box |
| i18n | i18next 26 + react-i18next 17 | Two bundles, ~2,000 keys each, errors keyed by `errorCode` |
| HTTP | axios | One client, interceptors for the token and for error normalisation |
| Files | `docx-preview` + Blob downloads | Preview .docx in place, fetch everything else with the token attached |
| Feedback | sonner, cmdk, motion | Toasts, the ⌘K palette, and small transitions |
| Dates | dayjs | Vietnamese locale formatting for deadlines and minutes |
| Mocking | MSW 2 + axios-mock-adapter | Lets the app run with no backend at all |
| Quality | ESLint 10 flat config | `typescript-eslint`, `react-hooks`, `react-refresh` |
| Hosting | Any static host (Vercel config included) | `vercel.json` rewrites every path to `/index.html`; nothing is hosted right now |

## Project structure

```
src/
├── app/
│   ├── router/      AppRouter, ProtectedRoute, PublicOnlyRoute, RoleGuard, route table
│   └── providers/   QueryClient, theme, app providers
├── components/
│   ├── ui/          shadcn primitives: button, dialog, sheet, table, select, command
│   ├── layout/      AppLayout, Sidebar, Header, theme and language toggles
│   ├── tables/      DataTable plus toolbar, pagination and row actions
│   ├── charts/      Recharts wrappers and the shared chart theme
│   ├── command/     the Ctrl/Cmd+K palette
│   └── shared/      KPI cards, dropzone, document viewer, status badges, dialogs
├── constants/       routes, nav (single source of truth), roles, statuses, env
├── features/
│   ├── admin/       users, cycles, research types and orders, units, rubric criteria
│   ├── staff/       proposal reviews, review board, councils, meetings, contracts
│   ├── pi/          proposals and the 5 step wizard, progress reports, deliverables, timeline
│   ├── reviewer/    invitations, assigned reviews, scoring, acceptance dossier, minutes
│   ├── dashboard/   one dashboard per role
│   ├── analytics/   six reporting tabs
│   ├── auth/        login, forgot and reset password, profile, change password
│   └── settings/    system settings and upload limits
├── hooks/           56 data hooks, one per domain
├── i18n/            vi.ts and en.ts
├── mock/            MSW handlers and fixtures for mock mode
├── services/        api modules, one per backend controller, plus queryKeys.ts
├── store/           auth, notification and UI stores
├── types/           one file per API payload family
└── utils/           formatting, CSV export, storage, sorting
```

## Getting started

Requirements: Node 20.19 or newer (Vite 8), and the backend from [FURPMS_BEv2](https://github.com/trunghq54/FURPMS_BEv2) unless you use mock mode below.

```bash
npm install
npm run dev        # http://localhost:5173
```

Three ways to run it. Pick one:

**1. Against the API on your machine (default).** In the backend repo, `docker compose up -d` starts PostgreSQL 16 on port 5433 and `dotnet run --project FURPMS.API` starts the API on `http://localhost:5068`. Then `npm run dev` here. This is the only mode where backend changes are visible immediately.

**2. Against an API that is already running elsewhere.** `npm run dev:remote` reads `.env.remote`, whose committed value is the placeholder `https://your-api-host.example.com/api`. Put your own API URL there first, otherwise this mode can only fail to connect. The script itself does nothing else: it swaps the env file.

**3. With no network at all.** Create `.env.development.local` containing `VITE_USE_MOCK_API=true` and run `npm run dev`; MSW answers the requests from `src/mock`. Fixtures are hand-written, so this mode is for layout and navigation checks, not for verifying behaviour.

A `.env` file is not needed for any of the three. Only create one (preferably `.env.development.local`, which is gitignored) when you need to override a value for your machine alone.

### Demo accounts

Two sets, both with the password `password`, both for local runs only.

| Role | Mode 1, API on your machine | Mode 3, mock mode |
|---|---|---|
| Administrator | `admin@furpms.edu.vn` | `admin@fpt.edu.vn` |
| Research affairs staff | `staff.demo@furpms.edu.vn` | `staff@fpt.edu.vn` |
| Principal investigator | `pi.demo@furpms.edu.vn`, `pi2.demo@furpms.edu.vn` | `faculty@fpt.edu.vn` |
| Council member | `reviewer1.demo@furpms.edu.vn` to `reviewer5.demo@furpms.edu.vn` | `reviewer@fpt.edu.vn` |

The seeded accounts arrive with the API, not with this repository: `DatabaseSeeder` creates them when the API starts in Development and resets their password to `password` on every start, while `DemoScenarioSeeder` (switched by `DEMO_DATA_ENABLED`) fills in sample proposals parked at each stage of the process, so every screen has something to open. Mock mode accepts exactly the four addresses declared in `src/mock/data/users.ts`, so a seeded address fails there and a mock address fails against the API.

## Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:5068/api` | Base URL for every request; set per mode in the committed env files |
| `VITE_USE_MOCK_API` | `false` | `true` starts MSW and serves the app from fixtures |

Values are read once, in `src/constants/env.ts`, so nothing else in the codebase touches `import.meta.env`. They are inlined by Vite at build time, which means changing one requires a rebuild, not a restart.

Browser storage keys, for reference when debugging a session: `furpms_auth_token` (session), `furpms-active-role:<userId>` (chosen portal), `furpms-lang` (language), `furpms-ui-store` (theme, sidebar, demo toggles).

## Scripts

| Script | What it does |
|---|---|
| `npm run dev` | Vite dev server with HMR on `5173`, backend on your machine |
| `npm run dev:remote` | Same server, API pointed at whatever `.env.remote` names |
| `npm run typecheck` | `tsc -p tsconfig.app.json --noEmit`, the same check the build runs |
| `npm run lint` | ESLint over the whole repo, flat config with the hooks and refresh plugins |
| `npm run build` | Typecheck first, then `vite build` into `dist/` |
| `npm run preview` | Serves the built `dist/` locally, useful for checking the SPA rewrite |

## Routes and permissions

Role rules come from `src/constants/nav.ts`: the menu, the route table and the guard allow lists are all derived from that one array.

<details>
<summary>Full route table</summary>

| Path | Portal | Screen |
|---|---|---|
| `/` | public | Landing page, links to sign in |
| `/login` | public | Sign in, with remember me |
| `/forgot-password`, `/reset-password` | public | Password recovery by email token |
| `/dashboard` | all four | Dashboard of the active role |
| `/profile`, `/change-password` | all four | Account details, password change |
| `/notifications` | all four | Notification centre |
| `/settings` | all four | System settings, upload limits, demo aids |
| `/research-cycles` | Admin, Staff | Cycles, fields and deadlines |
| `/research-types` | Admin | Research type catalogue |
| `/research-orders` | Admin, Staff | Research orders and their budgets |
| `/users` | Admin | Accounts and role assignment |
| `/organizational-units` | Admin | Faculties and departments |
| `/rubric-criteria` | Admin | Rubric sets and criteria |
| `/analytics` | Admin, Staff | Six reporting tabs |
| `/proposal-reviews` | Staff | Screening, rounds, council assignment |
| `/proposal-reviews/:proposalId` | Staff | Review workspace for one proposal |
| `/review-board` | Admin, Staff | Rounds, councils, rubric picker |
| `/councils` | Staff | Council members and candidates |
| `/meetings` | Staff, ReviewCommittee | Meetings, agenda, minutes |
| `/contracts` | Staff | Contracts, disbursement, deliverables, settlement |
| `/change-requests` | Staff | Pending proposal change requests |
| `/assignments` | Staff | Legacy assignment screen, kept out of the menu but still routable |
| `/my-proposals` | Faculty | Own proposals and their state |
| `/my-proposals/:proposalId` | Faculty | Proposal detail, AI cards, timeline |
| `/proposals/submit` | Faculty | 5 step proposal wizard |
| `/proposals/submit/:proposalId` | Faculty | Edit or resubmit an existing proposal |
| `/progress-reports` | Faculty | Progress reports and review results |
| `/deliverables` | Faculty | Deliverables and evidence |
| `/my-meetings` | Faculty | Invitations and meeting schedule |
| `/final-reports` | Faculty | Final report submission |
| `/my-amendments` | Faculty | Contract amendment requests |
| `/my-timeline` | Faculty | Project timeline for own projects |
| `/invitations` | ReviewCommittee | Council invitations, accept or decline |
| `/assigned-reviews` | ReviewCommittee | Councils assigned to the reviewer |
| `/assigned-reviews/:councilId` | ReviewCommittee | Scoring workspace, dossier, minutes |
| `/unauthorized`, `*` | any | Access denied and not found |

A few screens are deliberately not registered: budget categories, financial configuration, the document repository, AI search, the scoring shortcut and the reviewer membership list. Their code is still in the tree with the nav entry commented out, so switching one on is a one line change, and no stale menu item points at a route that no longer exists.

</details>

## Conventions

<details>
<summary>House rules the codebase actually follows</summary>

- **One folder per feature.** `src/features/<portal>/<domain>/` holds the page, its sheets and dialogs, its table columns and its Zod schema. A screen never reaches into another feature's folder; shared pieces move to `src/components/shared`.
- **Pages do not talk to the network.** A page calls a hook, a hook calls a service, a service calls `axiosClient`. The only file importing `axios` is the client itself.
- **A form is a schema plus a sheet.** `*.schema.ts` next to the form, typed with `z.infer`, wired through `react-hook-form` and `zodResolver`, rendered inside `FormSheet` so every modal has the same header, footer and validation summary.
- **Lists are `DataTable`.** Sorting, filtering, pagination, empty state and row actions are configured, not reimplemented. CSV export goes through `utils/exportCsv.ts`.
- **Statuses are data.** `src/constants/statuses.ts` maps each API status to its translation key and badge tone, and `StatusBadge` renders it, so a new state is one line rather than a colour choice on each screen.
- **Imports use the `@/` alias.** No `../../..` chains.
- **Text goes through `t()`.** The translation key is part of the review, because a hardcoded sentence is a bug in a bilingual product. A couple of loading labels are still literals, which is a known gap.
- **Comments explain why.** The unusual lines in this codebase carry a comment with the failure that produced them, often with the date it was found. They are partly in Vietnamese, matching how the team works.

</details>

## Known limitations

<details>
<summary>What this client does not do yet</summary>

- **No test suite in this repository.** Verification was script assisted and manual: over sixty Playwright scripts in `.e2e/` drive the real app through login, guards, the wizard, scoring and disbursement, and dump screenshots and reports, but `.e2e/` is gitignored, Playwright is not a dependency, and the scripts assume a seeded local database. A reviewer cloning this repo cannot run them.
- **No CI.** `npm run lint` and `npm run typecheck` are run by hand. The only automatic gate is that `npm run build` typechecks before bundling.
- **No hosted demo.** The deployment was retired after the defence, so the only way to see the product running is to start it locally, as the Deployment section describes.
- **The two translation bundles are maintained by hand.** Nothing fails the build when `en.ts` is missing a key that `vi.ts` has; the runtime falls back to the key name.
- **No cross-tab synchronisation.** Signing out in one tab leaves the other tabs holding a token until their next request returns 401, and the theme is read on mount with no `storage` listener.
- **Hiding a screen means commenting out its nav entry**, which also removes its route. That is documented and deliberate, and it is still a blunt instrument.
- **Mock mode covers a subset of endpoints.** It is enough to check layout and navigation, not to walk a full review cycle.
- **Accessibility is partial.** Radix provides focus trapping and keyboard support for dialogs, sheets and menus, but the data tables and the five step wizard have not been tested with a screen reader.
- **No server side rendering.** The public landing page has no meaningful SEO. Acceptable for an internal tool, a limitation if it ever becomes a public site.
- **Bundle splitting stops at the route level.** The analytics tab pulls Recharts into the admin and staff bundles.
- **Comments are a mix of Vietnamese and English**, matching how the team actually works.

</details>

## Deployment

Nothing is hosted right now. The SPA on Vercel and the API beside it were taken down after the defence, because two hosts left running for a project nobody could log into any more is a bill with no reader. What is left in the repository is everything needed to put it back.

1. **Build**: `npm run build`, output directory `dist`. The build refuses to run if the typecheck fails.
2. **Routing**: `vercel.json` rewrites every path to `/index.html`. Without that rewrite, refreshing `/contracts` on a deployed site returns a 404 from the host, because the server never sees that path. Any static host with an equivalent rewrite works; the file is the only host-specific piece.
3. **API**: set `VITE_API_BASE_URL` to a reachable API, either in the host settings (which override `.env.production`) or in the file itself. Vite inlines the value, so a change means a new build, not a restart.
4. **CORS**: the API must allow the SPA origin (`Cors__AllowedOrigins__0` on the backend). The JWT travels in the `Authorization` header rather than a cookie, so there is no cookie domain or SameSite setting to get wrong.
5. **Seed data**: if you want the demo accounts and the sample projects in a new environment, it has to start in Development with `DEMO_DATA_ENABLED` on. Never leave that setting on for an instance reachable from the internet.

Until then there are two ways to see the product: the API and the SPA locally with seeded data (mode 1 above), or the SPA with no backend at all (`VITE_USE_MOCK_API=true`) and fixtures behind every screen.

## License and contact

This is an academic capstone project for FPT University. The source is public so the work can be reviewed and referenced. It is not licensed for commercial reuse, and it should not be submitted as coursework by anyone else. Ask before reusing substantial parts of it.

Questions about this client: **trunghq0504@gmail.com** · [github.com/trunghq54](https://github.com/trunghq54)

The backend, the business rules and the database this SPA talks to live in [trunghq54/FURPMS_BEv2](https://github.com/trunghq54/FURPMS_BEv2).






