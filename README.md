# Lumina LMS

A learning management system. Students take structured courses, track their progress and earn verifiable certificates. Instructors build courses. Administrators manage users, roles and the platform.

- **Backend:** ASP.NET Core 10 Web API, Clean Architecture, EF Core 10, PostgreSQL ([Neon](https://neon.com) in the cloud)
- **Frontend:** React 19, TypeScript, Vite, TanStack Query, Tailwind CSS v4, shadcn/ui-style components on Radix

Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the design: layers, patterns, database schema, API, auth flow, UI and roadmap.

## Status

| Phase | Scope | |
|---|---|---|
| 1 | Foundation: auth (HttpOnly cookies, rotating refresh tokens, lockout), RBAC with admin-editable roles, profile, user management, design system, Docker, CI | ✅ |
| 2 | Categories, courses, sections & lessons (text, video, PDF, slides, links, downloads), uploads, public catalogue, course builder | ✅ |
| 3 | Enrollment, learning page for every lesson type, progress and resume position, My learning, student progress for instructors, role dashboards with charts | ✅ |
| 4 | Certificates: PDF, QR code, public verification, templates | next |
| 5–6 | Quizzes, assignments, reviews, notifications, discussions, learning paths, audit logs | |

## Run it locally

Requirements: **.NET SDK 10**, **Node.js 24+**, **Docker** (for PostgreSQL and the integration tests).

```bash
# 1. Database: PostgreSQL 17 on localhost:5432
docker compose -f docker-compose.dev.yml up -d

# 2. API: http://localhost:5100, Swagger at http://localhost:5100/swagger
cd backend/src/Lms.Api
dotnet run

# 3. Web app (in a second terminal): http://localhost:3100
cd frontend
npm install
npm run dev
```

On first start the API creates the schema and seeds the system roles. In Development it also creates 5 categories, 3 published demo courses (the student is enrolled in the two free ones, part-way through one) and these accounts:

| Role | Email | Password |
|---|---|---|
| Admin | admin@lms.local | Admin@12345 |
| Instructor | instructor@lms.local | Teach@12345 |
| Student | student@lms.local | Learn@12345 |

The login page has buttons that fill these in during development. Nothing else needs setting up locally. The connection string for the Docker database is in `appsettings.Development.json`, and in Development a random JWT signing key is generated on each start.

### Use Neon instead of local PostgreSQL

1. Create a project at neon.com and copy its connection string.
2. Npgsql needs the `key=value` format rather than the `postgresql://` URL Neon shows. Convert it and store it in user-secrets, outside the repository:

   ```bash
   cd backend/src/Lms.Api
   # Pooled endpoint (host contains "-pooler") for the app
   dotnet user-secrets set ConnectionStrings:Default "Host=ep-xxx-pooler.REGION.aws.neon.tech;Database=neondb;Username=neondb_owner;Password=...;SSL Mode=Require"
   # Direct endpoint for migrations (they need a session lock, which PgBouncer can't hold)
   dotnet user-secrets set ConnectionStrings:Migrations "Host=ep-xxx.REGION.aws.neon.tech;Database=neondb;Username=neondb_owner;Password=...;SSL Mode=Require"
   ```

User-secrets take precedence over `appsettings.Development.json`. The API retries transient connection failures, which happen when a Neon compute wakes up from scale-to-zero.

## Tests

```bash
cd backend && dotnet test     # unit tests + integration tests against a throwaway PostgreSQL container
cd frontend && npm run lint && npm run build
```

The integration tests send requests through the real HTTP pipeline: cookies, authorization, validation and the database. They use `postgres:17-alpine` by default; set `LMS_TEST_PG_IMAGE` to use another image. CI runs both suites on every push ([.github/workflows/ci.yml](.github/workflows/ci.yml)).

## Docker (production-style)

```bash
cp .env.example .env          # Neon connection strings, JWT_SECRET, first admin account
docker compose up -d --build  # → http://localhost:3100
```

The `web` container (unprivileged nginx) serves the SPA and proxies `/api` to the `api` container (chiseled .NET image, non-root), so the browser sees a single origin. To run without Neon, add PostgreSQL in Docker with `--profile local-db` (see the comments in [docker-compose.yml](docker-compose.yml)).

## Configuration

Set these with user-secrets locally, or with environment variables on servers (`Section__Key`, e.g. `Auth__JwtSecret`). Secrets never go in `appsettings*.json`.

| Setting | Default | Purpose |
|---|---|---|
| `ConnectionStrings:Default` | — | **Required.** PostgreSQL connection string (Neon pooled endpoint) |
| `ConnectionStrings:Migrations` | Default | Connection used for migrations (Neon direct endpoint) |
| `Auth:JwtSecret` | random in Development | **Required in production.** At least 32 characters |
| `Auth:AccessTokenMinutes` / `Auth:RefreshTokenDays` | 15 / 7 | Session lifetimes |
| `Auth:CookieSecure` | `true` outside Development | `false` only for plain HTTP on a non-localhost host |
| `Seed:AdminEmail`, `Seed:AdminPassword` | — | Creates this administrator on startup if missing (first deploy) |
| `Seed:DemoUsers` | `true` in Development only | Creates the demo accounts above |
| `Database:MigrateOnStartup` | `true` | Applies pending migrations when the API starts |
| `RateLimiting:AuthPermitLimit` | 10 | Login/register/refresh requests per IP per minute |
| `ReverseProxy:Enabled` | `false` | Trust `X-Forwarded-*` headers (set when behind nginx or a load balancer) |
| `Swagger:Enabled` | `true` in Development only | Serves `/swagger` |
| `Storage:LocalRoot` | `storage` (Docker: `/data/storage`, a volume) | Folder for uploaded files |

## Common tasks

```bash
# New migration after changing entities
cd backend
dotnet tool restore
dotnet ef migrations add <Name> -p src/Lms.Infrastructure -s src/Lms.Api -o Persistence/Migrations
```

**Adding a permission:** add a constant to `Lms.Domain/Authorization/Permissions.cs` and to its `All` list, then protect the endpoint with `[HasPermission(...)]`. Mirror the constant in `frontend/src/lib/permissions.ts`. Administrators receive new permissions automatically on the next start. For other roles, an admin ticks the new permission in **Roles & permissions**.
