# MIT Meeting Attendance System — Backend Documentation

Django 5.2 backend for recording attendance at weekly MIT meetings. Server-rendered templates, PostgreSQL,
no REST API. This document describes the backend: structure, data model, roles, business rules, URLs,
configuration and operations.

---

## 1. Overview

| Item | Detail |
|---|---|
| Framework | Django 5.2 (LTS), Python 3.11+ |
| Database | PostgreSQL (SQLite fallback for local development only) |
| Auth | Django auth with a custom user model keyed on student/matric ID |
| Static files | WhiteNoise |
| Process | gunicorn (`config.wsgi:application`) |
| Apps | `accounts` (users, roles, registration), `meetings` (sessions, attendance, audit, admin pages) |

### Design principles
1. **Rules live in the service layer** (`meetings/services.py`, `accounts/roles.py`), not in views or templates.
   Views are thin; hiding a button is never the only protection.
2. **The clock decides, not a stored flag.** Whether attendance is accepted is computed from `closes_at` inside the
   transaction that saves it. No scheduled job is needed for correctness.
3. **Attendance is insert-only.** Ushers have no code path that edits or deletes a record. Removals go through
   audited admin actions.
4. **Everything state-changing is transactional** and locks the session row (`select_for_update`).

### Project layout
```
config/            settings.py, urls.py, wsgi.py
accounts/          models.py (User), roles.py, forms.py, views.py, urls.py, admin.py
meetings/
  models.py        MeetingSession, AttendanceRecord, AttendanceAuditLog
  services.py      all state-changing logic
  stats.py         statistics (all computed from the database)
  views.py         dashboard, history, usher screens
  admin_views.py   application admin pages
  forms.py         SessionForm, CorrectionForm, DateRangeForm
  decorators.py    admin_required, usher_required
  utils.py         paginate(), search_users()
  admin.py         Django Admin configuration
  urls.py
  management/commands/close_due_sessions.py, merge_sessions.py
templates/         base.html, _nav.html, meetings/..., registration/, accounts/
static/            css/app.css, js/app.js, js/attendance.js
```

---

## 2. Configuration (`config/settings.py`)

Values are read with `python-decouple` (`config(...)`) from the environment or a `.env` file.

| Variable | Default | Purpose |
|---|---|---|
| `SECRET_KEY` | insecure placeholder | **Must be set in production.** |
| `DEBUG` | `False` | Never `True` in production. |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` | Comma-separated. `VERCEL_URL` is appended automatically. |
| `VERCEL_URL` | empty | Added to `ALLOWED_HOSTS` and (as `https://…`) `CSRF_TRUSTED_ORIGINS`. |
| `CSRF_TRUSTED_ORIGINS` | empty | Comma-separated origins, e.g. `https://example.com`. |
| `DATABASE_URL` | empty | If set, used for the database (`dj_database_url`). |
| `DB_SSL_REQUIRE` | `True` | Require SSL when `DATABASE_URL` is used. |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | – / `postgres` / – / `localhost` / `5432` | Local PostgreSQL, used when `DATABASE_URL` is empty and `DB_NAME` is set. |
| `TIME_ZONE` | `Africa/Lagos` | Django time zone. All datetimes are timezone-aware (`USE_TZ=True`). |
| `ATTENDANCE_PAGE_SIZE` | `25` | People per page on the usher attendance screen. |
| `AUTO_FINALIZE_AFTER_MINUTES` | `0` | Minutes after a session closes before it is finalized automatically. `0` = immediately, negative = never. |
| `SECURE_SSL_REDIRECT` | `True` (when not DEBUG) | If true: HTTPS redirect, secure cookies, HSTS, proxy header. |
| `SECURE_HSTS_SECONDS` | `31536000` | HSTS lifetime. |
| `LOG_LEVEL` | `INFO` | Root log level (console handler). |

Database selection order: `DATABASE_URL` → local PostgreSQL (`DB_NAME`) → SQLite file `db.sqlite3`.

> **Warnings.** (1) The default `SECRET_KEY` is public knowledge; set a real one. (2) The SQLite fallback
> ignores `select_for_update`, so the guarantees about simultaneous submissions only hold on PostgreSQL. Do not
> run production on SQLite.

Other settings: `AUTH_USER_MODEL = "accounts.User"`, password validators (similarity, min length 8, common,
numeric), `LOGIN_URL="login"`, `LOGIN_REDIRECT_URL="dashboard"`, session cookie age 12 h, `HttpOnly`/`SameSite=Lax`
cookies, `X_FRAME_OPTIONS="DENY"`. A fast MD5 password hasher is used **only** when `test` is in `sys.argv`.

---

## 3. Data model

```
User ──< AttendanceRecord >── MeetingSession ──< AttendanceAuditLog >── User
   └ created_by (session)      └ recorded_by (user)                      └ performed_by (user)
```
All foreign keys to users and sessions use `on_delete=PROTECT`.

### 3.1 `accounts.User`
Custom user (`AbstractBaseUser` + `PermissionsMixin`).

| Field | Notes |
|---|---|
| `student_id` | `CharField(30)`, **unique**, `USERNAME_FIELD`. Regex `^[A-Z0-9][A-Z0-9/\-_.]{2,29}$` (case-insensitive). |
| `full_name` | `CharField(150)`, in `REQUIRED_FIELDS`. |
| `is_active`, `is_staff`, `date_joined` | Standard. `is_staff` controls Django Admin login. |
| `password`, `last_login`, `is_superuser`, `groups`, `user_permissions` | From Django mixins. |

**Normalization.** `student_id`: all whitespace removed and upper-cased. `full_name`: whitespace collapsed.
Applied in `User.save()`, the manager, `get_by_natural_key()` (so login is case/space-insensitive) and all forms.
`BIU / csc/21/001` and `biu/CSC/21/001` are the same ID.

**Helpers.** `is_app_admin` (active and has `meetings.manage_app`), `has_usher_role`, `has_sub_admin_role`
(group-name checks; use `prefetch_related("groups")` in lists), `get_short_name()`.
Index on `full_name`; default ordering `full_name, student_id`.

### 3.2 `meetings.MeetingSession`

| Field | Notes |
|---|---|
| `title`, `meeting_date` | |
| `opens_at`, `closes_at` | Aware datetimes. DB check constraint `closes_at > opens_at` (`session_closes_after_opens`). |
| `status` | `scheduled`, `open`, `closed`, `finalized` (stored value; see §5). |
| `created_by`, `created_at` | |
| `closed_at`, `finalized_at` | Nullable. |

Indexes: `(status, closes_at)`, `(meeting_date)`. Ordering: newest first.
Custom permissions: `take_attendance`, `manage_app`.

### 3.3 `meetings.AttendanceRecord`
Existence of a row **is** the proof of attendance. There are no "absent" rows.

| Field | Notes |
|---|---|
| `user`, `session` | **Unique together** (`unique_attendance_per_session_user`). |
| `recorded_by` | Who saved it. |
| `recorded_at` | Defaults to now; preserved when records are merged. |

`save()` raises `ImmutableRecordError` on an existing row and `delete()` always raises. Rows are only removed with
**queryset** `.delete()` inside the audited services/admin actions.

### 3.4 `meetings.AttendanceAuditLog`
Immutable history of corrections and deletions.

| Field | Notes |
|---|---|
| `attendance_record_id` | Plain integer (not a FK) so it survives deletion of the record. |
| `session`, `user` | The affected session and person. |
| `action` | `add` ("Marked present") or `remove` ("Marked absent"). |
| `original_values`, `corrected_values` | JSON snapshots: `{"present": false}` or `{"present": true, "user_id", "session_id", "recorded_by_id", "recorded_at"}`. |
| `reason`, `performed_by`, `created_at` | |

`save()` on an existing row and `delete()` raise `ImmutableRecordError`. (Queryset updates/deletes bypass this by
design and are used only by `merge_sessions` and `delete_session`.)

---

## 4. Roles and permissions

Roles are Django groups/permissions, not editable strings.

| Role | How it is represented | Django Admin login |
|---|---|---|
| Regular user | no elevated group | no |
| **Usher** | group `Usher` → permission `meetings.take_attendance` | no |
| **Sub admin** | group `Sub admin` → permissions `take_attendance` + `manage_app` | **no** (never `is_staff`) |
| **Admin** (main administrator) | `is_superuser` (has all permissions) | yes (`is_staff` is kept equal to `is_superuser`) |

The groups and their permissions are created/refreshed by a `post_migrate` hook (`meetings/apps.py`) calling
`get_usher_group()` / `get_sub_admin_group()`.

### Capability matrix

| Capability | User | Usher | Sub admin | Admin |
|---|:-:|:-:|:-:|:-:|
| Register, log in, own dashboard/history | ✔ | ✔ | ✔ | ✔ |
| Take attendance (open sessions) | | ✔ | ✔ | ✔ |
| App admin pages: sessions, reports, CSV, audit, user detail | | | ✔ | ✔ |
| Create/edit/close/finalize sessions, audited corrections | | | ✔ | ✔ |
| Assign / remove **usher** | | | ✔ | ✔ |
| Assign / remove **sub admin** and **admin** | | | | ✔ |
| Delete attendance records / sessions, merge sessions | | | | ✔ |
| Django Admin (`/admin/`) | | | | ✔ |

### Role services (`accounts/roles.py`)
All raise `RoleError` (message safe to show) when a rule fails.

| Function | Who may call | Notes |
|---|---|---|
| `grant_usher(user_id, actor)` / `revoke_usher` | app admin (`is_app_admin`) | Granting needs an active account. |
| `grant_sub_admin` / `revoke_sub_admin` | superuser | |
| `grant_admin` / `revoke_admin` | superuser | `grant_admin` sets `is_superuser` and `is_staff`. `revoke_admin` clears both and **refuses to remove the last active admin** (locks all admin rows to make this race-safe). |
| `ACTIONS` | – | Map used by the `user_role` view: `grant_usher`, `revoke_usher`, `grant_admin`, `revoke_admin`, `grant_sub_admin`, `revoke_sub_admin`. |

Decorators (`meetings/decorators.py`): `admin_required` (login + `is_app_admin`), `usher_required`
(login + `take_attendance`). Failures raise `PermissionDenied` → 403 page (`handler403 = meetings.views.error_403`);
anonymous users are redirected to login.

---

## 5. Session lifecycle

```
scheduled ──(opens_at)──> open ──(closes_at or "Close now")──> closed ──(finalize / auto)──> finalized
```

### `effective_status(now)`
Computed, not read blindly:
- stored `finalized` or `closed` → returned as is;
- else `now >= closes_at` → `closed`; `now >= opens_at` → `open`; otherwise `scheduled`.

`is_accepting_attendance(now)` is true only when the effective status is `open`.
Because of this, a stale stored `open` can never accept attendance after `closes_at`.

### `MeetingSession.sync_statuses(now)`
Persists clock-driven changes (cheap `UPDATE`s):
1. `scheduled/open` with `closes_at <= now` → `closed` (`closed_at = closes_at`).
2. `scheduled` with `opens_at <= now < closes_at` → `open`.
3. If `AUTO_FINALIZE_AFTER_MINUTES >= 0`: `closed` with `closed_at <= now − delay` → `finalized`.
   Only already-closed sessions can be auto-finalized.

Called from: the dashboard, history, usher pages, admin dashboard/session pages, after session create/edit, and
the `close_due_sessions` command. `MeetingSession.open_now()` returns sessions currently open.

### Rules per state
| State | Ushers can record | Edit session | Corrections | Delete / merge |
|---|:-:|:-:|:-:|:-:|
| scheduled | no | yes | no | delete only |
| open | yes | yes | no | delete only |
| closed | no | no | yes | yes |
| finalized | no | no | yes | yes |

Notes: "Close now" sets stored `closed` and `closed_at = now` (`closes_at` is unchanged). Session form validation
requires `closes_at > opens_at` and `closes_at` in the future.

---

## 6. Service layer (`meetings/services.py`)

Errors: `AttendanceError` (user-safe message) and Django `PermissionDenied`. Every function opens a transaction
and locks the session row with `select_for_update()`, so concurrent submissions, closes and finalizations are serialized.

| Function | Permission | Behaviour |
|---|---|---|
| `record_attendance(session_id, raw_user_ids, actor, now=None)` | `take_attendance` | Parses IDs (`parse_user_ids`: integers > 0, no duplicates, 1–500 items). Session must be accepting attendance **at that moment**. All IDs must be active users. Existing records are skipped, never overwritten; new ones are created with `bulk_create(ignore_conflicts=True)`. All-or-nothing. Returns `{"created": n, "already_recorded": m}`. |
| `correct_attendance(session_id, user_id, action, reason, actor)` | `manage_app` | `action` is `add` or `remove`. Reason ≥ 5 chars. Session must be closed or finalized. `add` needs an active user without a record; `remove` needs an existing record. Writes an `AttendanceAuditLog` with before/after snapshots. |
| `finalize_session(session_id, actor)` | `manage_app` | Only from effective `closed`. Sets `finalized`, `finalized_at`, and `closed_at` if missing. |
| `close_session_now(session_id, actor)` | `manage_app` | Only from scheduled/open. |
| `delete_attendance(session_id, user_id, actor)` | superuser | Deletes one record in any session state; writes an audit entry (reason "Deleted from the admin dashboard"). |
| `delete_session(session_id, actor)` | superuser | Deletes the session **and its attendance records and audit entries** (the PROTECT foreign keys otherwise block it); logs a warning with who and how many. Returns `(label, records_deleted)`. |

---

## 7. Statistics (`meetings/stats.py`)

Always computed with database queries (no stored counters).

### Personal (dashboard, history)
- **Meetings held** = number of **all sessions created**, whatever their status.
- **Attended** = the user's attendance records.
- **Missed** = held − attended. **Attendance %** = attended ÷ held × 100 (one decimal), `None` (shown as "—") when held is 0.
- History lists every session with a `present` flag; scheduled/open sessions show their status instead of "Absent".
- A user only ever sees their own data (queries use `request.user`).

> Because *held* includes scheduled and open sessions, those count as "missed" until the person is marked present.

### Admin (dashboard, session reports, CSV)
These use **finalized sessions only**:
- **Eligible users for a session** = active accounts + any inactive account that has a record for that session.
- **Absent** = eligible − attendees. **Attendance %** = attendees ÷ eligible × 100.
- Period totals (`period_totals`): sessions, attendance records, absences (= `active_users × sessions + inactive attendees − attendance`),
  and overall percentage. Optional date filter on `meeting_date` (`DateRangeForm`).
- `annotate_counts()` / `session_rows()` produce per-session rows with two aggregate counts and one active-user count.

---

## 8. URLs, views and access

Root `config/urls.py`: `/admin/` (Django Admin), `/accounts/…`, everything else from `meetings.urls`.

### Accounts
| URL | Name | Access | Notes |
|---|---|---|---|
| `/accounts/register/` | `register` | public | `RegistrationForm`; creates a plain user and logs them in. Role fields do not exist. |
| `/accounts/login/` | `login` | public | `LoginForm` normalizes the ID. |
| `/accounts/logout/` | `logout` | POST | |

### Everyone signed in / ushers (`meetings/views.py`)
| URL | Name | Access | Notes |
|---|---|---|---|
| `/` | `dashboard` | login | Own stats + 5 most recent sessions. |
| `/history/` | `history` | login | Paginated own history. |
| `/attendance/` | `usher_sessions` | `take_attendance` | Sessions open now. |
| `/attendance/<id>/` | `usher_attendance` | `take_attendance` | **GET**: searchable, paginated list of active users with a `signed` flag. **POST**: saves selected IDs. |

`usher_attendance` POST checks the hidden `session_id` equals the URL ID, then calls `record_attendance`, flashes the
result and redirects back keeping `q`/`page`. Search: every whitespace-separated term must match `full_name`
(icontains) or `student_id` (icontains). Page size = `ATTENDANCE_PAGE_SIZE`.

### Application admin (`meetings/admin_views.py`)
Access `manage_app` (admin or sub admin) unless noted. State-changing views are POST-only.

| URL | Name | Notes |
|---|---|---|
| `/manage/` | `manage_dashboard` | Totals, latest finalized sessions, date filter. |
| `/manage/report.csv` | `manage_report_csv` | Finalized sessions summary (respects date filter). |
| `/manage/sessions/` | `manage_sessions` | Filter by status, paginated. |
| `/manage/sessions/new/` | `manage_session_create` | |
| `/manage/sessions/<id>/` | `manage_session_detail` | Stats, present/absent tabs, search, recent audit. |
| `/manage/sessions/<id>/edit/` | `manage_session_edit` | Scheduled/open only. |
| `/manage/sessions/<id>/close/` · `finalize/` | `manage_session_close`, `manage_session_finalize` | POST. |
| `/manage/sessions/<id>/export.csv` | `manage_session_csv` | Everyone active + anyone with a record. |
| `/manage/sessions/<id>/correct/<user_id>/` | `manage_correct` | Audited correction form. |
| `/manage/sessions/<id>/delete/` | `manage_session_delete` | **Superuser**, POST. |
| `/manage/sessions/<id>/attendance/<user_id>/delete/` | `manage_attendance_delete` | **Superuser**, POST. |
| `/manage/users/` | `manage_users` | Search, role filter (`usher`, `admin`, `subadmin`). |
| `/manage/users/<id>/` | `manage_user_detail` | A user's stats and history. |
| `/manage/users/<id>/role/` | `manage_user_role` | POST `action` from `roles.ACTIONS`; service enforces who may do what. |
| `/manage/audit/` | `manage_audit` | All corrections/deletions, optional `?session=<id>`. |

CSV output passes every cell through `_csv_safe`, which prefixes `'` to values starting with `= + - @` to block
spreadsheet formula injection from user-supplied names.

`paginate(request, qs, per_page=25)` returns `(page_obj, querystring_without_page)`.

---

## 9. Forms (`accounts/forms.py`, `meetings/forms.py`)
| Form | Purpose / validation |
|---|---|
| `RegistrationForm` | Full name (≥2 chars), normalized + regex-checked + unique student ID, two passwords validated by Django's validators. `IntegrityError` on a race is turned into a field error. |
| `LoginForm` | `AuthenticationForm` with a normalized "Student / matriculation ID" field. |
| `SessionForm` | Title, date, opens/closes (`datetime-local`). Closes must be after opens and in the future. |
| `CorrectionForm` | Hidden `action` (`add`/`remove`) + reason (5–1000 chars). |
| `DateRangeForm` | Optional from/to dates; start must not be after end. `apply(qs)` filters by `meeting_date`. |

---

## 10. Django Admin (`/admin/`, main admin only)

- **Users**: columns *Admin / Sub admin / Usher / User*; filter by role; form has **Admin, Sub admin, Usher** checkboxes
  that sync group membership. `is_staff` is **derived** (`is_staff = is_superuser`) on every save, so sub admins and
  ushers can never get Django Admin access. Raw permissions are collapsed under "Advanced permissions".
- **Meeting sessions**: read-only, except superusers may delete (single or bulk). Deletion goes through
  `delete_session`; `get_deleted_objects` is overridden to show the records/audit entries that will also go.
- **Attendance records**: read-only, except superusers may delete; each deletion writes an audit entry
  ("Deleted in Django Admin").
- **Audit log**: read-only, no add/change/delete.

---

## 11. Management commands

### `close_due_sessions`
```bash
python manage.py close_due_sessions
```
Runs `sync_statuses()`. Optional (cron every minute or few). Correctness never depends on it.

### `merge_sessions`
```bash
python manage.py merge_sessions KEEP_ID MERGE_ID [--dry-run] [--yes] [--by STUDENT_ID]
```
Everyone present in `MERGE_ID` is added to `KEEP_ID` (those already present are untouched; original recorder and
time preserved). New people get "Merged from session #X" audit entries; the other session's audit history moves to
`KEEP_ID`; `MERGE_ID` is deleted. Both sessions must be closed/finalized. Runs in one transaction. Back up first.

---

## 12. Security summary
- CSRF on all POST forms; logout is POST-only.
- Passwords hashed by Django; validators enforced at registration.
- Authorization is enforced in decorators **and** services (`has_perm` / `is_superuser` re-checked inside services).
- No IDOR: personal pages only query `request.user`; other users' data is behind `manage_app`.
- Attendance integrity: DB unique constraint, session row lock, in-transaction time check, immutable models.
- Privilege escalation: only superusers can change admin/sub-admin roles; last admin cannot be removed.
- Production hardening (when `DEBUG=False` and `SECURE_SSL_REDIRECT=True`): HTTPS redirect, secure cookies, HSTS,
  `X-Forwarded-Proto` trusted (your proxy must set it).
- Not included: login rate limiting (add at the proxy or with `django-axes`).

---

## 13. Operations runbook

```bash
python manage.py migrate                 # also creates the Usher and Sub admin groups
python manage.py createsuperuser         # first Admin: student ID, full name, password
python manage.py collectstatic --noinput # production
gunicorn config.wsgi:application
```
- **Add ushers / sub admins**: sign in → Users → "Make usher" (admins and sub admins) or "Make sub admin" (admin only).
- **Typical week**: create session → ushers record attendance → session closes at `closes_at` → auto-finalized
  (or finalize manually) → fix mistakes with *Correct* → export CSV.
- **Backup**: `pg_dump -Fc -U <user> -h <host> <db> > backup.dump`; restore with `pg_restore --clean --if-exists -d <db> backup.dump`.
- **Tests**: `python manage.py test` (needs PostgreSQL; includes a threaded concurrency test).
- After pulling code that changes permissions (e.g. adding `manage_app`): `makemigrations meetings` (if needed) and `migrate`.

---

## 14. Known limitations / decisions to be aware of
1. **No per-user eligibility.** Every session applies to every account; people who register late show earlier
   sessions as missed.
2. **Two different "held" definitions.** Personal pages count all sessions; admin reports count finalized sessions only.
3. **Deleting a session removes its audit history** (only a server-log line remains).
4. Corrections are only possible on closed/finalized sessions; deletions by the main admin work in any state.
5. SQLite fallback is for development only.
6. No login throttling, no API layer, no background worker (none are needed at this scale).