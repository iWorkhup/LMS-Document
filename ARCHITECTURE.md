# LMS — Architecture & Design

This document records the design decisions for the Learning Management System. Read it before changing the structure of the code.

## 1. System overview

```
 Browser (React SPA)
   │  HTTPS, JSON, HttpOnly auth cookies
   ▼
 nginx (Docker) / Vite dev proxy  ──  /api/*  ──►  ASP.NET Core 10 Web API
                                                     │
                                                     ├─► PostgreSQL (Neon in the cloud, Docker locally)
                                                     └─► File storage (local disk in dev, S3-compatible in prod)
```

- **One API and one SPA.** They are deployed separately. The SPA calls the API only through `/api/v1`.
- **Same origin in every environment.** The SPA and API are served from one origin: Vite proxies `/api` in development, and nginx does it in Docker. This keeps auth in `SameSite=Lax` HttpOnly cookies and avoids CORS.
- **Stateless API.** It can be scaled horizontally. The only server-side state is in PostgreSQL and file storage.

## 2. Technology choices

### Backend
| Concern | Choice | Why |
|---|---|---|
| Runtime | .NET 10 (LTS) | Long-term support until Nov 2028 |
| Data access | EF Core 10 + Npgsql | First-class PostgreSQL provider. Works with Neon unchanged |
| Naming | `EFCore.NamingConventions` (snake_case) | Idiomatic PostgreSQL table and column names |
| Validation | FluentValidation | Validation rules live next to each request type |
| Passwords | ASP.NET Core Identity `PasswordHasher` (PBKDF2-SHA512, 100k iterations) | A vetted algorithm that is upgraded automatically on login. We don't need the rest of Identity |
| Tokens | JWT access token (15 min) + rotating refresh token (7 days) | Stateless requests. Refresh tokens can be revoked |
| Errors | RFC 7807 `ProblemDetails` from a single `IExceptionHandler` | A standard error shape that clients and tools understand |
| Logging | Serilog (structured JSON in production) + correlation ID | Searchable logs, with one ID per request |
| API docs | Swagger (Swashbuckle) | Interactive API docs in development |
| PDF / QR | QuestPDF + QRCoder | Generates certificates on the server |
| Tests | xUnit + Testcontainers PostgreSQL + `WebApplicationFactory` | Integration tests run against real PostgreSQL |

### Frontend — recommendation: **React 19 + Vite + TypeScript**
Next.js was considered. The public catalogue would benefit from server rendering, but most of the app is an authenticated dashboard. The backend is already a separate .NET API, so a Node server would add a second backend runtime for little gain. Vite builds a static SPA that nginx serves.

| Concern | Choice |
|---|---|
| Routing | React Router 7 (data routers, lazy routes) |
| Server state | TanStack Query (caching, retries, invalidation) |
| Client state | React context for auth and theme only; no Redux needed |
| Forms | react-hook-form + zod (the same rules as the backend validators) |
| UI | **Tailwind CSS v4 + shadcn/ui-style components** built on Radix primitives. These are accessible, unstyled primitives, and we own the component code |
| Icons / charts | lucide-react / Recharts |
| Notifications | sonner (toasts) |

## 3. Backend architecture (Clean Architecture)

```
backend/
  src/
    Lms.Domain          Entities, enums, value rules, domain exceptions. No dependencies.
    Lms.Application     Use cases (commands and queries), DTOs, validators, interfaces it needs
                        (IAppDbContext, ICurrentUser, ITokenService, IFileStorage, IPdfGenerator).
    Lms.Infrastructure  EF Core DbContext, configurations, migrations, interceptors, JWT, hashing,
                        file storage, PDF, seeding.
    Lms.Api             Controllers, auth setup, exception handler, Swagger, rate limiting, Program.cs.
  tests/
    Lms.UnitTests         Domain and application rules
    Lms.IntegrationTests  HTTP → API → PostgreSQL
```

Dependency rule: `Api → Infrastructure → Application → Domain`. `Api` references `Infrastructure` only to register services.

### Patterns, and where we deliberately stop
- **CQRS, lightweight.** Each use case is one handler class in `Features/<Area>/<UseCase>.cs`, holding its request, validator, response and handler together. Commands load entities, call domain methods and save. Queries use `AsNoTracking()` and project straight into DTOs with `Select`. We don't use a mediator library: controllers inject the handler they need (`[FromServices] RegisterHandler handler`). This keeps behaviour explicit and easy to debug.
- **Repository / Unit of Work.** EF Core's `DbContext` already *is* a unit of work, and `DbSet<T>` *is* a repository. Application code depends on the `IAppDbContext` interface (its `DbSet`s plus `SaveChangesAsync`). Wrapping EF in generic repositories would only hide LINQ and add code.
- **Domain logic** lives on entities when it protects an invariant, for example `Enrollment.SetLessonCompleted`, `Course.Publish` and `User.Suspend`. Cross-entity orchestration lives in handlers.
- **Audit fields.** A `SaveChanges` interceptor fills `CreatedAt/CreatedBy/UpdatedAt/UpdatedBy` on every `AuditableEntity`.
- **Primary keys** are UUID v7 (`Guid.CreateVersion7()`). They are ordered in time, so B-tree indexes stay compact, and they don't expose row counts.
- **Concurrency.** Database constraints catch duplicate writes (unique slugs, enrollments) and return 409. Optimistic locking on course edits (PostgreSQL `xmin`) is planned for when several instructors co-edit a course.
- **File storage.** Uploads go through `IFileStorage`. Locally (and in Docker, on a volume) that is `LocalFileStorage`. An S3-compatible implementation can replace it without code changes elsewhere. File types are checked by their first bytes, not the name, and SVG/HTML are never accepted.

### Request pipeline
`CorrelationId → Serilog request logging → ExceptionHandler → RateLimiter → Authentication → Authorization → Controller → ValidationFilter → Handler`

### Consistent API responses
- **Success:** the DTO itself. A list returns `PagedResult<T> { items, page, pageSize, totalCount, totalPages }`.
- **Error:** `ProblemDetails`, plus `errors: { field: [messages] }` for validation (400) and a `traceId`.
- **Status codes:** 400 validation, 401 not signed in, 403 forbidden, 404 not found, 409 conflict/duplicate, 429 rate limited.

## 4. Authentication & authorization

### Flow
1. `POST /api/v1/auth/login` verifies the password and the account status. It sets two HttpOnly cookies, `lms_access` (JWT, 15 min, `Path=/api`) and `lms_refresh` (random 256-bit, 7 days, `Path=/api/v1/auth`), and returns the user.
2. Each request is authenticated by the JWT in the cookie. A Bearer header is also accepted for API clients and Swagger.
3. When a request returns 401, the SPA calls `POST /auth/refresh` once. The refresh token is **rotated**: the old one is revoked and linked to its replacement. If a revoked token is presented again, **every** session of that user is revoked (token-theft detection).
4. `POST /auth/logout` revokes the refresh token and clears the cookies.

Only a SHA-256 hash of each refresh token is stored. After 5 failed logins an account is locked for 15 minutes, and the auth endpoints are rate limited per IP.

### RBAC with editable permissions
- **Permissions** are constants in code (`courses.manage`, `users.manage`, …), because code is what enforces them.
- **Roles** are rows in the database. Admins can create roles and choose their permissions. The system roles `Admin`, `Instructor` and `Student` are seeded and can't be deleted.
- Endpoints declare `[HasPermission(Permissions.Users.Manage)]`. A policy provider resolves the user's permissions from their roles. Each role's permissions are cached for 5 minutes, and the cache is cleared when the role changes.
- **Resource-level checks** run in handlers. For example, an instructor may edit only the courses they're assigned to, unless they have `courses.manage.all`. Learning content is served only to enrolled students, course staff and admins. Lessons marked as preview are open to everyone.

## 5. Database schema (PostgreSQL)

Every table uses a `uuid` primary key, `timestamptz` timestamps and snake_case names. ✅ marks Phase 1 tables; the rest arrive in later phases.

```
users ✅                  id, email (unique, lower-case), password_hash, first_name, last_name, avatar_url,
                          bio, status [active|suspended|deactivated], last_login_at, failed_login_count,
                          lockout_until, created_at, created_by, updated_at, updated_by
roles ✅                  id, name (unique), description, is_system, audit
role_permissions ✅       role_id → roles, permission   PK(role_id, permission)
user_roles ✅             user_id → users, role_id → roles   PK(user_id, role_id)
refresh_tokens ✅         id, user_id → users, token_hash (unique), expires_at, created_at, created_by_ip,
                          revoked_at, replaced_by_token_id

categories               id, name, slug (unique), description, position
courses                  id, title, slug (unique), subtitle, description, thumbnail_url, level [beginner|intermediate|advanced|allLevels],
                         language, price numeric(10,2) (0 = free), status [draft|published|archived],
                         category_id → categories, objectives text[], requirements text[], published_at, audit, xmin
tags / course_tags       tag (id, name, slug unique); course_tags PK(course_id, tag_id)
course_instructors       PK(course_id, user_id), is_primary
course_sections          id, course_id → courses (cascade), title, position
lessons                  id, section_id → course_sections (cascade), course_id (denormalised for queries), title,
                         type [video|pdf|slides|text|link|file], body (markdown), external_url, asset_id → media_assets,
                         duration_minutes, is_preview, position, audit, xmin
media_assets             id, storage_key (unique), file_name, content_type, size_bytes, kind, uploaded_by → users, created_at
lesson_attachments       PK(lesson_id, asset_id), position          — downloadable resources
                         ✅ Phase 2: categories, tags, course_tags, courses, course_instructors, course_sections,
                            lessons, media_assets, lesson_attachments

enrollments              id, user_id, course_id, status [active|completed|cancelled], source [selfEnrolled|addedByStaff],
                         enrolled_at, completed_at, last_lesson_id → lessons (set null), last_accessed_at, audit
                         UNIQUE(user_id, course_id); course FK is RESTRICT (courses with students are archived, not deleted)
lesson_progress          PK(enrollment_id, lesson_id), completed_at (null = not done), position_seconds, updated_at
                         ✅ Phase 3. The progress percentage is not stored: it is counted from lesson_progress when read,
                            so it stays right when instructors add or remove lessons. Completion is kept once reached.

certificate_templates    id, name, is_default (partial unique where true), title, body_text, accent_color,
                         signatory_name, signatory_title, audit
certificates             id, number (unique, e.g. LMS-2026-7F3K9Q), enrollment_id (unique), user_id, course_id,
                         template_id, student_name, course_title, instructor_name, issued_at, revoked_at
                         UNIQUE(user_id, course_id)   — names are snapshotted when issued

Phase 5+: quizzes, quiz_questions, quiz_attempts, assignments, submissions, lesson_comments,
          notifications, course_reviews (UNIQUE user+course), learning_paths, learning_path_courses,
          bookmarks, notes, audit_logs
```

Integrity rules are enforced by the database, not only in code: unique enrollments, one certificate per enrollment, one default template, unique slugs and emails. Every foreign key and every common filter (`courses(status, category_id)`, `lessons(section_id, position)`, `enrollments(course_id)`) has an index.

## 6. API endpoints (v1)

| Area | Endpoints |
|---|---|
| Auth | `POST auth/register`, `POST auth/login`, `POST auth/refresh`, `POST auth/logout`, `GET auth/me` |
| Profile | `GET/PUT me/profile`, `PUT me/password` |
| Users (admin) | `GET users?search&role&status&page&pageSize`, `GET users/{id}`, `POST users`, `PUT users/{id}`, `PUT users/{id}/status`, `PUT users/{id}/roles` |
| Roles (admin) | `GET permissions`, `GET roles`, `POST roles`, `PUT roles/{id}`, `DELETE roles/{id}` |
| Catalogue (public) | `GET categories`, `GET courses?search&category&level&price&sort&page`, `GET courses/{slug}` |
| Categories (admin) | `POST categories`, `PUT/DELETE categories/{id}` |
| Authoring | `GET/POST manage/courses`, `GET/PUT/DELETE manage/courses/{id}`, `POST manage/courses/{id}/publish·unpublish·archive`, `PUT manage/courses/{id}/instructors`, `GET manage/instructors`, `POST manage/courses/{id}/sections`, `PUT/DELETE …/sections/{sectionId}`, `PUT …/sections/order`, `POST …/sections/{sectionId}/lessons`, `PUT …/sections/{sectionId}/lessons/order` (reorder and move between sections), `PUT/DELETE …/lessons/{lessonId}` |
| Media | `POST media` (multipart upload), `GET media/{id}` (access-checked, supports range requests) |
| Learning | `POST courses/{id}/enroll` (free courses), `GET me/enrollments?status`, `GET/DELETE me/enrollments/{courseId}`, `GET learn/courses/{courseId}` (outline, progress, locked lessons), `GET learn/lessons/{id}`, `PUT learn/lessons/{id}/progress` (last lesson, video position), `PUT learn/lessons/{id}/completion` |
| Students (staff) | `GET manage/courses/{id}/students?search&status&page` (with summary figures), `POST manage/courses/{id}/students` (grant access by email, also for paid courses), `GET/DELETE manage/courses/{id}/students/{userId}` |
| Certificates | `GET me/certificates`, `GET certificates/{id}/pdf`, `GET verify/{number}` (public), `CRUD admin/certificate-templates` |
| Dashboards | `GET dashboard/student`, `GET dashboard/instructor`, `GET dashboard/admin` |

## 7. Frontend architecture

```
frontend/src/
  app/            router.tsx, providers.tsx, query-client.ts
  components/ui/  button, input, card, dialog, table, badge, dropdown, skeleton, pagination, empty-state …
  components/     layout (public-layout, dashboard-layout, sidebar), shared widgets
  features/
    auth/         api.ts, hooks.ts, auth-provider.tsx, guards.tsx, pages/ (login, register)
    users/        api.ts, hooks.ts, types.ts, pages/ (users-list), components/ (user-dialog)
    roles/        …
    profile/      …
    courses/ learning/ certificates/ dashboard/   (later phases)
  lib/            api-client.ts (fetch wrapper, refresh-on-401, ProblemDetails → ApiError), utils.ts
  types/          shared API types (PagedResult, ProblemDetails)
```

Rules: a page talks to the API only through its feature's `hooks.ts`, which uses TanStack Query over `api.ts`. Components never call `fetch` directly. Navigation and route guards are driven by **permissions**, not role names.

## 8. UI/UX

- **Design system:** a neutral slate palette with one indigo accent, the Inter font, a 4 px spacing scale, rounded-lg cards and dark mode. Every list has a loading skeleton, an empty state and an error state with a retry button.
- **Public site:** a hero section, featured courses, browsing by category, and a catalogue with search, filters and pagination. The course page shows the syllabus, instructor, objectives and an Enroll button.
- **Student:** continue-learning cards with progress rings, enrolled courses, certificates and a streak.
- **Learning page:** a collapsible syllabus sidebar on the left, the content player in the centre (video, PDF, slides, text or link), and previous/next and Mark complete buttons. It saves the last position and resumes there.
- **Instructor:** my courses with enrollment and completion figures, a course builder (drag to reorder sections and lessons) and a student progress table.
- **Admin:** platform statistics and charts, management of users, roles, categories and certificate templates.
- **Responsive:** the sidebar becomes a drawer below `lg`, and tables become stacked cards on mobile.

## 9. Roadmap

| Phase | Scope | Status |
|---|---|---|
| 1 | Solution, Docker, PostgreSQL/Neon, auth (cookies, JWT and refresh), RBAC with editable roles, profile, admin user management, frontend foundation and design system | **Done** |
| 2 | Categories, courses, tags, instructors, sections, lessons, media upload and storage, public catalogue | **Done** |
| 3 | Enrollment, learning page, progress tracking, resume position, student and instructor dashboards | **Done** |
| 4 | Certificates: templates, automatic issue on completion, PDF, QR code, public verification | Next |
| 5 | Quizzes, assignments, reviews, notifications | |
| 6 | Discussions, learning paths, bookmarks and notes, audit logs, analytics, scheduling | |

### Evaluation of the extra features in §6 of the brief
Highest value first: **Quizzes** (they are needed to verify completion credibly), **Notifications** and **Reviews** (both cheap, and they help course discovery), **Learning analytics** (most of it comes from progress data we already store), **Assignments**, **Audit logs** (important for admins and security), **Bookmarks/notes**, **Learning paths**, **Discussions** (these need moderation tools) and **Scheduling** (only useful for cohort-based courses).
