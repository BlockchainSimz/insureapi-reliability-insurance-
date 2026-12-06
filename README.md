# InsureAPI Reliability Insurance

InsureAPI is a reliability monitoring and insurance operations console.

## Phase 1 — production foundation

Phase 1 establishes persistent Cloud Firestore storage, Firebase Authentication integration, server-side validation, security middleware, readiness endpoints and CI.

### Firebase setup

Use a dedicated Firebase project for InsureAPI. Do not reuse another application's database.

Configure the Firebase web and Admin SDK variables in `.env.example`. This application stores operational data in Cloud Firestore; the checked-in `supabase/migrations` files are legacy PostgreSQL schemas and are not used by the Firebase application.

Production requires:
- `NODE_ENV=production`
- `AUTH_REQUIRED=true`
- `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, and `FIREBASE_PRIVATE_KEY` for server/worker access
- `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, and `VITE_FIREBASE_APP_ID` for the web client
- `APP_URL`

Never put Firebase Admin credentials, especially `FIREBASE_PRIVATE_KEY`, in a `VITE_*` variable.

The API verifies Firebase ID tokens on every protected request. Firestore access is performed by the trusted Admin SDK, while ownership is enforced in the API by the authenticated Firebase UID.

### Local development

1. Use Node.js 22 and npm.
2. Copy `.env.example` to `.env.local`.
3. Configure Firebase values for authenticated testing.
4. Run `npm install`.
5. Run `npm run dev`.
6. Run `npm run lint`.
7. Run `npm run build`.

### Current capabilities

1. Foundation — completed.
2. Monitoring engine — scheduled checks, retries/timeouts and durable check history.
3. Reliability and alerting — completed: rolling reliability scoring, durable alert outbox, SMTP dispatch, incident escalation and fallback verification. Failover events are recorded; actual traffic/DNS routing remains deployment-specific.
4. Security and quality — shared SSRF hardening with DNS pinning, automated unit tests, and CI verification gates.
5. Deployment — Vercel web/API functions with an externally scheduled worker request.


### Phase 3 configuration

The worker calculates a 24-hour reliability score from durable checks and stores it in `monitors.reliability_score`. Incident alerts are placed in a durable outbox and dispatched through SMTP when `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`, and `SMTP_FROM` are configured. Alert cooldowns prevent repeated notifications.

Fallback endpoints can be health-verified and recorded as failover events. This does not change customer traffic routing; production routing must be implemented through the application's gateway, DNS, load balancer, or service-mesh layer.


### Phase 4 verification

Phase 4 adds reusable monitoring security/classification modules, automated tests, durable alert retry/backoff, bounded check-history cleanup, and separates the monitor worker from the HTTP API lifecycle. Private and reserved IPv4/IPv6 ranges are blocked, DNS results are pinned, redirects are disabled, and HTTP status and latency are classified consistently.

The repository also exposes `npm test`, `npm run verify`, and `npm run security:audit`. CI now runs linting, tests, and the production build on pushes and pull requests. Dependency audit results still depend on the current npm advisory database.


### Vercel deployment and worker schedule

The production API does not start a persistent worker. The repository's GitHub Actions schedule calls `/api/cron/monitor-worker` every five minutes. Configure the same non-empty `CRON_SECRET` in Vercel and GitHub Actions, along with Firebase Admin credentials in Vercel. Configure SMTP credentials to enable email delivery.

## Deploy on Vercel

Vercel serves the Vite frontend and Express API through the serverless function in `api/[...path].ts`. Keep the API and frontend on the same origin so Firebase ID tokens are sent to the protected API routes.

- Build: `npm run build`
- Local development: `npm run dev`
- Set all Firebase web and Admin SDK values from `.env.example` in the Vercel environment.
- Enable Email/Password sign-in in Firebase Authentication and provision Cloud Firestore in the same Firebase project.
- Set `AUTH_REQUIRED=true`, `NODE_ENV=production`, `APP_URL`, and `CRON_SECRET` in Vercel.
- Add the matching `CRON_SECRET` to GitHub repository Actions secrets for the scheduled monitoring workflow.
- The `supabase/migrations` directory is legacy and must not be applied to Firestore.

