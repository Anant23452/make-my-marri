# Make My Marriage

An India-first collaborative wedding-planning application for couples and families, built as a TypeScript modular monolith.

## Current implementation

The repository now contains more than the initial homepage scaffold:

- Responsive homepage and a browser-only planning draft.
- Better Auth registration, email verification, sign-in, sign-out, and password recovery.
- Verified-account wedding creation, an Owner membership, and a membership-filtered wedding list.
- Family invitations, invitation acceptance, Editor/Viewer roles, and Owner-controlled finance permission.
- A permission-aware wedding dashboard with real wedding metadata and Owner-only family summaries.
- A development-only email preview inbox at `/dev/mailbox`.

The [progress record](docs/progress.md) remains authoritative: **2 of 12 complete milestones (17%)**, counting full milestone scope rather than individual implemented slices. Events, tasks, budgets, expenses, RSVP, vendor records, and media workflows are not complete. Email-service setup, abuse protection, full browser workflow checks, and pilot readiness still need verification.

## Stack and structure

Next.js App Router, React, TypeScript, Tailwind CSS, MongoDB's native driver, Better Auth, Zod, and Resend. Cloudflare R2 helpers are present for future private-storage workflows.

| Path | Responsibility |
| --- | --- |
| [src/app](src/app) | Pages and thin HTTP routes |
| [src/modules](src/modules) | Domain validation, services, and repositories |
| [src/lib/auth](src/lib/auth) | Better Auth configuration and browser client |
| [src/lib/permissions](src/lib/permissions) | Role and capability rules |
| [src/lib/email](src/lib/email) | Provider delivery and local preview |
| [tests](tests) / [scripts](scripts) | Unit and local integration checks |

Each wedding is an isolated tenant. Server-side membership checks control access; a client-visible role is not itself authorization.

## Local setup

Use Node.js 24 and a MongoDB database that supports transactions, such as a development Atlas cluster or a local replica set.

~~~sh
git clone https://github.com/Anant23452/make-my-marri.git
cd make-my-marri
npm ci
cp .env.example .env.local
~~~

Configure:

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI`, `MONGODB_DB_NAME` | Development database connection |
| `BETTER_AUTH_SECRET` | Random server-side secret, at least 32 characters |
| `BETTER_AUTH_URL` | Local origin, for example `http://localhost:3000` |
| `EMAIL_DELIVERY_MODE=preview` | Local verification/recovery/invitation testing |
| `RESEND_API_KEY`, `EMAIL_FROM` | Real email delivery when deliberately configured |
| `R2_*` variables | Storage integration; not required to claim unbuilt upload flows work |

Use the local preview mode during development. It is restricted to development and a loopback HTTP auth URL; production does not enable the testing inbox. Never commit populated environment files or use real recipients for automated tests.

~~~sh
npm run dev
~~~

Open http://localhost:3000. In preview mode, follow local verification and recovery links from http://localhost:3000/dev/mailbox.

## Validation

~~~sh
npm run typecheck
npm run lint
npm run build
node tests/dashboard-calendar.test.mjs
~~~

The existing local integration harness is `node scripts/run-local-tests.mjs`. It starts an isolated preview server on port 3002 and exercises authentication, onboarding, invitations, and email-preview guards. **Use a disposable development database:** these tests create and clean up fabricated records. Do not run them against production data.

Historical checks and their limitations are recorded in [docs/progress.md](docs/progress.md). A documented prior pass is not evidence that every deployment or browser workflow has been verified.

## Design documents

Start with the [documentation index](docs/README.md):

- [Product requirements](docs/01_Make_My_Marriage_PRD_v1.md)
- [System design](docs/02_Make_My_Marriage_System_Design_v1.md)
- [Database design](docs/03_Make_My_Marriage_Database_Design_v1.md)
- [HTTP API contracts](docs/04_Make_My_Marriage_API_Documentation_v1.md)

Consult [AGENTS.md](AGENTS.md) before implementation changes. Keep business logic in the domain layer and update the progress record when behavior changes.
