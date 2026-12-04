# CineSmart

A movie discovery app for Canada. Search for something to watch, see where it's streaming, and get recommendations based on what you've rated and liked.

I built this because I kept bouncing between three different sites to answer one question: what should I watch tonight, and is it on a service I actually pay for? I wanted one place that answered both.

<!-- Add a screenshot or GIF here: ![CineSmart home page](docs/screenshot.png) -->

## What it does

- **Search** movies and people, even with typos ("intersteller" still finds Interstellar)
- **Browse** trending titles, IMDb's Top 250, and the community's top-rated and most-liked movies
- **See where to watch** each movie in Canada: streaming, rent, buy or free
- **Track** a watchlist, movies you've watched, 1–10 ratings, and likes and dislikes
- **Get recommendations** with a reason attached ("Because you liked Inception", "More with Christopher Nolan")

## Tech stack

| Part | Tech |
|---|---|
| Backend | Java 25, Spring Boot 4, Spring Security (JWT), Spring Data JPA, JDBC, Redis |
| Frontend | React 19, TypeScript, Vite, TanStack Query, React Router, Tailwind |
| Database | PostgreSQL (16 tables, `pg_trgm` for fuzzy search) |
| Data pipeline | Python 3.13, psycopg 3, using the OMDb, TMDB and Watchmode APIs |
| Testing | JUnit, MockMvc, Testcontainers, Vitest, MSW, Playwright |

## How it fits together

```
React app  ──HTTPS──▶  Spring Boot API  ──▶  PostgreSQL (movies + user activity)
                              │
                              └──────────▶  Redis (sessions, tokens, rate limits)

Python ETL  ──▶  OMDb / TMDB / Watchmode  ──▶  PostgreSQL (catalog tables)
```

The browser only talks to the API. The ETL pipeline loads the movie catalog, and the API owns everything users create. PostgreSQL is the contract between the two.

The full API reference, including how the frontend handles sessions, is in [`docs/API.md`](docs/API.md).

## Things I'm proud of

**Login and sessions.** This took the most work. Access tokens are short-lived JWTs (15 minutes) kept in memory only. Refresh tokens live in an HttpOnly cookie and rotate on every use. If an old refresh token ever shows up again, the app assumes it was stolen and signs the user out everywhere. Failed logins are rate-limited and lock the account after five attempts. Unknown usernames take the same time to reject as real ones, so an attacker can't use response times to find valid accounts.

**Planning for Redis going down.** I had to decide what happens to each feature if Redis is unavailable. Login and token refresh fail closed, because I can't trust lockouts or sessions without Redis. Rate limiting fails open, so the site stays usable. I test both cases by pausing the Redis container in the integration tests.

**No N+1 queries.** Loading a page of movie cards always takes exactly five SQL queries, whether the page has 5 movies or 50.

**Recommendations.** "For You" builds a profile from your ratings, likes and watch history, scores up to 300 candidate movies on genre, cast and crew, language and IMDb rating, and explains every pick. New users with too little history get top-rated movies instead.

**Fair rankings.** Top-rated lists use a Bayesian weighted average (the same idea IMDb uses), so a movie with two 10/10 ratings doesn't beat one with fifty 9/10s. The calculation runs as an hourly batch job.

## How I built this

I started with a product requirements document ([`docs/CineSmart-Product-Requirements-and-System-Design.md`](docs/CineSmart-Product-Requirements-and-System-Design.md)) and an API contract ([`docs/API.md`](docs/API.md)) before writing any code. I designed the architecture, the database schema and the security model, then built the backend, frontend and data pipeline against those documents.

The backend has 191 integration tests that run against real PostgreSQL and Redis containers, so every feature is checked against the same databases it uses in practice.

## Running it locally

You'll need JDK 25, Maven, Node 24 with pnpm, Python 3.13, PostgreSQL with the `pg_trgm` extension, Redis, and Docker (for the backend tests).

**1. Database**

Create a database and run [`Cinesmart_database_schema.sql`](Cinesmart_database_schema.sql).

**2. Load the movie catalog**

```bash
cd Data_Ingestion
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# set DB_* and OMDB_API_KEY, TMDB_API_KEY, TMDB_API_TOKEN, WATCHMODE_API_KEY
python Scripts/Ingestion_Script.py
```

**3. Backend**

Copy the variables from `Cinesmart-Backend/.env.example` into your environment, then run:

```bash
cd Cinesmart-Backend
mvn spring-boot:run    # API on http://localhost:8080
mvn test               # needs Docker running
```

**4. Frontend**

```bash
cd Cinesmart-Frontend
cp .env.example .env.local    # set VITE_API_BASE_URL=http://localhost:8080/api/v1
pnpm install
pnpm dev                      # app on http://localhost:5173
pnpm test:e2e                 # Playwright, needs the backend running
```

## Known limitations

- Database migrations are plain SQL files applied by hand; there's no Flyway yet.
- No Docker Compose, CI or deployment setup yet. These are next on my list.
- Recommendations are recalculated on every request; there's no caching yet.
- Re-running the ETL doesn't update IMDb ratings for movies already in the database.
- Top-rated and most-liked lists update hourly, not instantly.

## Repository layout

```
CineSmart/
├── Cinesmart-Backend/     Spring Boot API
├── Cinesmart-Frontend/    React app
├── Data_Ingestion/        Python ETL pipeline
├── docs/
│   ├── CineSmart-Product-Requirements-and-System-Design.md
│   └── API.md
└── Cinesmart_database_schema.sql
```
