# Jodchha

**Connect. Discover. Go.**

Jodchha is a web directory for discovering useful Nepali and global websites, online services, and tools — with a built-in URL shortener, click analytics, and an admin dashboard.

---

## Tech Stack

| Layer     | Technology                              |
| --------- | --------------------------------------- |
| Frontend  | Next.js 16 · TypeScript · Tailwind CSS  |
| Backend   | Django 6.1 · Django REST Framework      |
| Database  | PostgreSQL 16                           |
| Auth      | JWT (SimpleJWT)                         |
| Prod      | Gunicorn · Docker Compose               |

## Features

- **Website directory** — browse by category, search, featured listings
- **Website detail pages** — SEO-friendly `/websites/[slug]` pages with logos, descriptions, and related sites
- **URL shortener** — create short links, QR codes, share them
- **Click analytics** — daily click charts, top websites, recent clicks (admin)
- **Admin dashboard** — full CRUD for categories, websites, short links, and clicks
- **Rate limiting** — throttled short-link creation and redirects
- **Production-ready** — gunicorn, security headers, HTTPS settings, Docker

---

## Quick Start (Local Development)

### Prerequisites

- Python 3.12+
- Node.js 20+
- PostgreSQL 16+

### 1. Clone

```bash
git clone https://github.com/sameer9860/Jodchha.git
cd Jodchha
```

### 2. Backend

```bash
cd backend

# Create a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env — set DB_NAME, DB_USER, DB_PASSWORD, and generate a SECRET_KEY:
#   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"

# Create database & run migrations
python manage.py migrate

# Create an admin user
python manage.py createsuperuser

# Start the dev server
python manage.py runserver
```

The API is now running at **http://127.0.0.1:8000/api/**.

### 3. Frontend

```bash
cd frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env.local
# Edit .env.local if your backend is on a different host/port

# Start the dev server
npm run dev
```

The frontend is now running at **http://localhost:3000**.

---

## Deploy (Render + Vercel)

The Render web service is defined in [`render.yaml`](./render.yaml). Deploy the Django API on Render and the Next.js app on Vercel:

### 1. Deploy the backend on Render

1. Push this repository to GitHub and create a PostgreSQL database in Render.
2. Create a Render Blueprint from the repository. It will create the `jodchha-api` web service from `render.yaml`.
3. When prompted for the Blueprint's unsynced environment variables, provide:
   - `DATABASE_URL` to the database's **internal** connection URL from Render.
   - `CORS_ALLOWED_ORIGINS` to the Vercel production origin, for example `https://your-project.vercel.app` (include your custom domain too, if applicable).
   - `CSRF_TRUSTED_ORIGINS` to the same full `https://...` origins.
4. Deploy the service. Its start command runs migrations before starting Gunicorn. Render provides `RENDER_EXTERNAL_HOSTNAME`; Django uses it for `ALLOWED_HOSTS` by default.

Render's PostgreSQL plan and retention vary; choose a plan appropriate for your data and backups.

### 2. Deploy the frontend on Vercel

1. Import the same GitHub repository into Vercel and set **Root Directory** to `frontend`.
2. Add these environment variables for Production (and Preview if you want preview deployments to use the API):
   - `NEXT_PUBLIC_API_URL`: `https://<your-render-service>.onrender.com/api` (no trailing slash).
   - `NEXT_PUBLIC_SITE_URL`: your Vercel production URL or custom domain, including `https://`.
3. Deploy or redeploy after setting the variables; `NEXT_PUBLIC_API_URL` is used during the Next.js build and configures both API requests and short-link rewrites.

After deployment, visit the Vercel site and test browsing, admin login, and a short-link redirect. For a custom domain, add its origin to both Render CORS/CSRF variables and configure the domain in Vercel.

---

## Quick Start (Docker)

```bash
# 1. Configure backend env
cp backend/.env.example backend/.env
# Edit backend/.env — set DB_PASSWORD and DJANGO_SECRET_KEY

# 2. Build & start all services
docker compose up --build -d

# 3. Run migrations & create admin
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py createsuperuser

# 4. Open in browser
#    Frontend → http://localhost:3000
#    Backend  → http://localhost:8000/api/
```

To stop: `docker compose down` (add `-v` to also remove the database volume).

---

## Environment Variables

### Backend (`backend/.env`)

| Variable               | Required | Default                                         | Description                    |
| ---------------------- | -------- | ----------------------------------------------- | ------------------------------ |
| `DJANGO_SECRET_KEY`    | ✅       | `change-me-to-a-random-secret`                  | Django secret key              |
| `DEBUG`                | —        | `True`                                          | Set `False` for production     |
| `DB_NAME`              | ✅       | —                                               | PostgreSQL database name       |
| `DB_USER`              | ✅       | —                                               | PostgreSQL user                |
| `DB_PASSWORD`          | ✅       | —                                               | PostgreSQL password            |
| `DB_HOST`              | —        | `localhost`                                     | Database host                  |
| `DB_PORT`              | —        | `5432`                                          | Database port                  |
| `DATABASE_URL`         | —        | —                                               | Hosted PostgreSQL URL; overrides the `DB_*` settings |
| `ALLOWED_HOSTS`        | —        | `localhost,127.0.0.1,[::1]`                     | Comma-separated allowed hosts  |
| `CORS_ALLOWED_ORIGINS` | —        | `http://localhost:3000,http://127.0.0.1:3000`   | Frontend origins               |
| `CSRF_TRUSTED_ORIGINS` | —        | `http://localhost:3000,http://127.0.0.1:3000`   | CSRF trusted origins           |

### Frontend (`frontend/.env.local`)

| Variable               | Default                          | Description                     |
| ---------------------- | -------------------------------- | ------------------------------- |
| `NEXT_PUBLIC_API_URL`  | `http://127.0.0.1:8000/api`     | Backend API base URL            |
| `NEXT_PUBLIC_SITE_URL` | `https://jodchha.com.np`        | Public site URL for short links |

---

## API Endpoints

### Public

| Method | Path                       | Description                  |
| ------ | -------------------------- | ---------------------------- |
| GET    | `/api/categories/`         | List active categories       |
| GET    | `/api/websites/`           | List websites (paginated)    |
| GET    | `/api/websites/<slug>/`    | Website detail by slug       |
| GET    | `/api/go/<slug>/`          | Redirect to website + track  |
| POST   | `/api/shortlinks/`         | Create a short link          |
| GET    | `/api/s/<code>/`           | Redirect short link + track  |

**Query params for `/api/websites/`:** `category`, `featured`, `search`, `page`, `page_size`

### Auth

| Method | Path                       | Description              |
| ------ | -------------------------- | ------------------------ |
| POST   | `/api/auth/token/`         | Admin login (JWT)        |
| POST   | `/api/auth/token/refresh/` | Refresh access token     |

### Admin (requires JWT)

| Method     | Path                          | Description             |
| ---------- | ----------------------------- | ----------------------- |
| GET/POST   | `/api/admin/categories/`      | List / create categories|
| GET/PATCH/DELETE | `/api/admin/categories/<id>/` | Detail / update / delete |
| GET/POST   | `/api/admin/websites/`        | List / create websites  |
| GET/PATCH/DELETE | `/api/admin/websites/<id>/`   | Detail / update / delete |
| GET/POST   | `/api/admin/shortlinks/`      | List / create short links |
| GET/PATCH/DELETE | `/api/admin/shortlinks/<id>/` | Detail / update / delete |
| GET        | `/api/admin/clicks/`          | List clicks             |
| GET/DELETE | `/api/admin/clicks/<id>/`     | Detail / delete click   |
| GET        | `/api/analytics/`             | Analytics dashboard     |

---

## Running Tests

```bash
cd backend
source .venv/bin/activate
python manage.py test directory -v2
```

---

## Project Structure

```
Jodchha/
├── backend/
│   ├── config/          # Django project settings, urls, wsgi
│   ├── directory/       # Main app (models, views, admin_api, tests)
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── app/             # Next.js pages (App Router)
│   ├── components/      # React components
│   ├── lib/             # API client, types
│   ├── Dockerfile
│   └── .env.example
├── docker-compose.yml
└── README.md
```

---

## Rate Limits

| Endpoint            | Limit         |
| ------------------- | ------------- |
| Short link creation | 10 / minute   |
| Redirects           | 60 / minute   |

---

## Production Checklist

- [ ] Generate a real `DJANGO_SECRET_KEY`
- [ ] Set `DEBUG=False`
- [ ] Configure `ALLOWED_HOSTS` and `CORS_ALLOWED_ORIGINS` for your domain
- [ ] Set up HTTPS (nginx/Caddy reverse proxy)
- [ ] Run `python manage.py collectstatic`
- [ ] Set up database backups
- [ ] Configure a process manager (systemd or Docker)

---

## License

🚧 Under development — license TBD.