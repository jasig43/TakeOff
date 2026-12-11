# Hosted demo: deployment guide

## The current deployment

| | |
|---|---|
| **Website** (Vercel project `take-off`) | https://take-off-seven.vercel.app (also https://take-off-jasig43s-projects.vercel.app) |
| **API** (Render web service `takeoff-backend`, Singapore, free) | https://takeoff-backend-8lkt.onrender.com, health check `GET /api/v1/health` |
| **Database** (Render Postgres `takeoff-db`, free) | internal only; the allow-list for outside connections is empty |
| **Queue** (Render Key Value `TakeOFF`, free) | internal only |
| **First administrator** | `admin@takeoff.co.zw`; the password is set in the Render service's environment and is not in this repository |

**Completing the OTP step as a reviewer:** register a driver with the evaluator test number `+15550199` and enter `123456`,
or register with any other number and read the one-time code from the API's log (Render dashboard > `takeoff-backend` >
Logs, look for `[DEV ONLY] Verification code`). The test number can be used by one account.

**Deploying a new commit:** the API was added to Render from the public repository URL, so Render does not receive push
notifications. After pushing, use *Manual Deploy* on the service (or the Render API), or connect the GitHub app to make it
automatic. Vercel is connected to the repository and deploys every push to `main` by itself.

TakeOFF runs locally on **MySQL + RabbitMQ** (see the main README). The free hosted demo instead runs on services that
have a free tier:

| Part | Where | Why this |
|---|---|---|
| Website (React) | **Vercel** | free static hosting, deploys from GitHub |
| API (Spring Boot) | **Render**, Docker web service | free, runs the `demo` profile |
| Database | **Render Postgres** | Render has no MySQL, so the app also ships PostgreSQL migrations |
| Message queue | **Render Key Value** (Redis) | Render has no RabbitMQ, so the app can use a Redis list instead |
| Uploaded documents | the database (`stored_files` table) | a free web server has no persistent disk |

The application code is the same. Two switches change what it uses:

* `SPRING_PROFILES_ACTIVE=demo` selects PostgreSQL migrations (`db/migration-postgresql`), the Redis queue
  (`takeoff.messaging.provider=redis`, RabbitMQ auto-configuration excluded) and database document storage
  (`takeoff.storage.type=database`). See `takeoff-backend/src/main/resources/application-demo.yml`.
* Locally nothing changes: no profile switch means MySQL, RabbitMQ and files on disk exactly as before.

## What the `demo` profile is, and is not

It is meant for showing the product to reviewers, with test data. It keeps the development conveniences, so:

* the one-time code is **printed in the backend log** (`[DEV ONLY] Verification code for user ...`), which is how a
  reviewer without an SMS gateway completes the OTP step;
* the evaluator test number **`+15550199` always receives the code `123456`**, and nothing is texted to it;
* OTPs are not hashed at rest.

It is **not** the development profile: there are **no built-in secrets**. The JWT secret, database and queue all come
from environment variables, and the app refuses to start without them (the built-in dev JWT secret is rejected).
Do not use it for real drivers' data.

## Environment variables (backend)

| Variable | Required | Meaning |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | yes | `demo` (the Dockerfile sets it) |
| `DATABASE_URL` | yes | `jdbc:postgresql://HOST:5432/DATABASE` (a JDBC URL, not Render's `postgres://` form) |
| `DATABASE_USER`, `DATABASE_PASSWORD` | yes | database login |
| `REDIS_URL` | yes | Render Key Value internal URL, e.g. `redis://red-xxxx:6379` (reachable only from a Render service in the same region) |
| `JWT_SECRET` | yes | at least 32 random characters |
| `FRONTEND_ORIGIN` | yes | the website's origin(s), comma-separated, for CORS, e.g. `https://take-off-seven.vercel.app` |
| `ADMIN_SEED_ENABLED`, `ADMIN_SEED_EMAIL`, `ADMIN_SEED_PASSWORD`, `ADMIN_SEED_PHONE` | for the first login | creates the first administrator (created once, never overwritten) |
| `ADMIN_SEED_RESET_PASSWORD` | no | recovery only, default `false`: `true` puts `ADMIN_SEED_PASSWORD` on the existing administrator at the next start (see below) |
| `TAKEOFF_ACCOUNTS_TEMPORARY_PASSWORD_HOURS` | no | lifetime of temporary passwords (default 72) |
| `PORT` | set by Render | the port to listen on |

## Environment variable (website)

| Variable | Meaning |
|---|---|
| `VITE_API_BASE_URL` | the API's base URL, for example `https://takeoff-api.onrender.com/api/v1`. It is baked in at build time, so change it and redeploy. |

## Steps

1. **Push the repository to GitHub.** Render and Vercel both build from it.
2. **Render, database.** Create a free *PostgreSQL* database. Note its internal host, port, database name, user and
   password (they become `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD`).
3. **Render, queue.** Create a free *Key Value* instance in the **same region**. Use its *internal* URL as `REDIS_URL`.
4. **Render, API.** Create a *Web Service* from the repository: runtime **Docker**, root directory `takeoff-backend`,
   instance type *Free*, health check path `/api/v1/health`, and the environment variables above.
   The first build takes several minutes (Maven); the first start takes a minute or two.
5. **Vercel, website.** In the project settings set *Root Directory* to `takeoff-frontend` (Vercel detects Vite; the
   folder's `vercel.json` adds the single-page-app rewrite), add `VITE_API_BASE_URL`, and deploy.
6. Put the website's URL into the API's `FRONTEND_ORIGIN` and redeploy the API if it changed.

## No sleep, still free: Supabase database + a pinger

Render's free Postgres is deleted after 30 days, and the free web service sleeps after 15 idle minutes. The fix keeps
everything free: the database moves to **Supabase** (free Postgres that does not expire, paused only after a week with
no requests, which the pinger prevents) and an outside **pinger** calls the API every 10 minutes so it never sleeps.
One always-on free service uses about 744 of Render's 750 free hours a month, so keep **only this one** free web
service on the Render account.

1. **Supabase project.** At supabase.com create a project (region: closest to Render's Singapore, e.g. *Southeast
   Asia (Singapore)*), with a strong database password.
2. **Connection details.** Project > *Connect* > **Session pooler** (not "Direct connection": that one is IPv6 only
   and Render cannot reach it). From it take the host, port and user, which looks like `postgres.<project-ref>`.
3. **Render > `takeoff-backend` > Environment**, then *Save, rebuild and deploy*:

   | Variable | Value |
   |---|---|
   | `DATABASE_URL` | `jdbc:postgresql://aws-0-<region>.pooler.supabase.com:5432/postgres?sslmode=require` |
   | `DATABASE_USER` | `postgres.<project-ref>` |
   | `DATABASE_PASSWORD` | the Supabase database password |
   | `ADMIN_SEED_ENABLED` | `true` (the new database is empty, so the administrator is created again) |

   Flyway creates the tables on the first start. The log shows `Successfully applied N migrations`, then the app starts.
   Old demo data is not moved; re-register test drivers.
4. **Pinger.** At cron-job.org (free) create a job: URL `https://takeoff-backend-8lkt.onrender.com/api/v1/health`,
   every **10 minutes**, all day, with failure notifications on. UptimeRobot (5-minute HTTP monitor) works the same way.
5. **Check.** Wait 30 minutes, then open the site: the "Waking up" notice should not appear.
6. Delete the old Render Postgres `takeoff-db` if it is still listed.

## When the administrator cannot sign in

`ADMIN_SEED_PASSWORD` is only used **once**, to create the administrator the first time the API starts against an empty
database. After that the password lives in the database, so **changing the variable does not change the login**. (This is
deliberate: a restart must never undo a password the administrator chose in Settings.)

If the password was changed in the dashboard afterwards, or is lost, and nobody can reach the database:

1. Set `ADMIN_SEED_PASSWORD` to the password you want (15+ characters, with upper case, lower case, a digit and a symbol).
2. Set `ADMIN_SEED_RESET_PASSWORD=true` and let the service restart.
3. Sign in with `ADMIN_SEED_EMAIL` and that password. The log says `ADMIN_SEED_RESET_PASSWORD is on: the password of ...
   was set`.
4. **Set `ADMIN_SEED_RESET_PASSWORD` back to `false`** (or delete it). While it is on, every start puts the configured
   password back and so undoes any password chosen since.

It only ever touches the existing account with the `ADMIN_SEED_EMAIL` address, and only if that account is an
administrator.

## Things to know

* **Cold starts.** A free Render web service sleeps after 15 minutes without traffic. The first request afterwards takes
  about a minute. The website copes with this: when it loads it asks the API's health check, which starts the wake-up
  while the visitor is still on the sign-in page, and it shows a "Waking up the TakeOFF server" notice until the API
  answers. Its requests wait up to 90 seconds, longer than a wake-up needs. Opening the site shortly before a demo
  still makes it faster. Opening the API's own address (`GET /`) returns a short "running" message.
* **Free Render Postgres expires after 30 days** (with a grace period); use Supabase instead (section above). The Key Value store is in-memory: if it restarts, any
  queued but unprocessed events are lost. That costs at most one OTP request, which the user recovers with "Resend code".
* **Queue delivery is at-most-once.** A Redis list cannot redeliver a message after a crash the way RabbitMQ can. The
  OTP flow tolerates this (Resend code); the driver's in-app notification is written to the database before its event is
  queued, so only the SMS about a decision could be missed.
* **Logs.** On Render the backend log (where the one-time codes are printed) is under the service's *Logs* tab.
* **Nothing here is a secret** except the environment variable values. Keep them in the hosts' dashboards, never in the
  repository. Rotate any token that has been pasted into a chat or a ticket.
