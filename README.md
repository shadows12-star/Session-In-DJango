# Session Authentication in Django REST Framework

A focused practice project demonstrating **session-based authentication** in Django REST Framework. Unlike JWT (which is stateless and token-based), Django's session auth stores login state server-side and identifies users via a session cookie — making it the natural choice for browser-based API interaction.

---

## What This Project Covers

| Concept | Details |
|---|---|
| `SessionAuthentication` | Set as the global DRF authentication class |
| `IsAuthenticated` | All endpoints require login — no public access |
| `api-auth/` | DRF's built-in browser login/logout UI |
| `SessionMiddleware` | Enabled in middleware stack (handles session cookie lifecycle) |
| `django.contrib.sessions` | Installed app — stores session data in the database |
| Per-request user access | `request.user.username` available after session login |

---

## How Session Auth Works Here

```
1. User visits /api-auth/login/ and submits credentials
2. Django validates credentials and creates a session in the database
3. Browser receives a sessionid cookie automatically
4. On every subsequent request, the browser sends the cookie
5. Django looks up the session → identifies the user
6. request.user is populated in every view
7. User visits /api-auth/logout/ → session is destroyed
```

No tokens, no Authorization headers — the browser cookie handles everything.

---

## API Endpoints

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| GET | `/app/post/` | Yes | Returns welcome message (session required) |
| POST | `/app/post/` | Yes | Returns the logged-in user's username |
| GET/POST | `/api-auth/login/` | No | DRF browsable login form |
| GET | `/api-auth/logout/` | No | Logs out and clears the session |

> All `/app/` endpoints are protected. Unauthenticated requests return `403 Forbidden`.

---

## DRF Configuration (`settings.py`)

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework.authentication.SessionAuthentication',
    ),
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
}
```

Key difference from JWT:
- No third-party package needed — `SessionAuthentication` is built into DRF
- `IsAuthenticated` globally means **every** endpoint requires a logged-in session
- Login/logout is handled by DRF's own browsable API URLs via `rest_framework.urls`

---

## Session vs JWT — Side by Side

| | Session Auth | JWT Auth |
|---|---|---|
| State stored | Server (database) | Client (token payload) |
| Sent via | Cookie (automatic) | `Authorization: Bearer` header |
| Built into DRF | Yes | Requires `simplejwt` |
| Login UI | `/api-auth/login/` | Manual (POST to `/api/token/`) |
| Best for | Browser-based apps | APIs, mobile, SPAs |
| Logout | Destroys session on server | Token just expires |

---

## Project Structure

```
Session-In-DJango/
├── app/
│   ├── views.py       # posts view — both GET and POST require session login
│   └── urls.py
├── projectalpha/
│   ├── settings.py    # SessionAuthentication + IsAuthenticated configured
│   └── urls.py        # api-auth/ for DRF login/logout UI
└── manage.py
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Django 6, Django REST Framework |
| Authentication | Django `SessionAuthentication` (built-in) |
| Session Storage | SQLite (via `django.contrib.sessions`) |
| Language | Python 3 |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/shadows12-star/Session-In-DJango.git
cd Session-In-DJango
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install django djangorestframework
```

### 4. Apply migrations

```bash
python manage.py migrate
```

### 5. Create a user to test with

```bash
python manage.py createsuperuser
```

### 6. Run the server

```bash
python manage.py runserver
```

### 7. Test in the browser

- Go to `http://127.0.0.1:8000/api-auth/login/` and log in
- Then visit `http://127.0.0.1:8000/app/post/` — you'll see the DRF browsable API
- Try a POST request — it will return your username
- Go to `http://127.0.0.1:8000/api-auth/logout/` to end the session

---

## Learning Notes

- `SessionAuthentication` requires CSRF validation on unsafe methods (POST, PUT, DELETE). DRF handles this automatically in the browsable API, but if testing with Postman, you'll need to include a CSRF token.
- The session is stored in the `django_session` table in the database — you can inspect it via `python manage.py dbshell`.
- `request.user` is populated automatically from the session on every request — no need to decode a token like with JWT.

---

## License

Open source for learning purposes. MIT License recommended.
