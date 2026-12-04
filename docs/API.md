# CineSmart API

This is the reference for the CineSmart backend and for how the React app uses it. I wrote it as the contract between the two: if the frontend and backend disagree, this file decides who is wrong.

**Base URL:** `http://localhost:8080/api/v1` in development. Every route lives under `/api/v1`, and every request and response body is JSON.

---

## 1. Access levels

Every endpoint falls into one of three groups:

| Level | What it means |
|---|---|
| **Public** | No token needed. Don't send an `Authorization` header to the public auth routes: a stale token there gets a 401 before the endpoint even runs. |
| **Public, token optional** | Works for everyone. With a valid token, the response adds the user's own data (watchlist flags, ratings, the "For You" row). An expired or invalid token is quietly ignored and you get the anonymous response, never a 401. |
| **Login required** | A missing, expired or revoked token returns 401 `UNAUTHORIZED`. |

The token goes in the usual header: `Authorization: Bearer <accessToken>`. The server reads the user ID from the token itself, so no endpoint ever takes a user ID from the client.

---

## 2. Sessions and tokens

CineSmart uses two tokens:

| Token | Lifetime | Where it lives |
|---|---|---|
| Access token (JWT) | 15 minutes | Response body; the frontend keeps it in memory only |
| Refresh token | 2 hours, sliding; 7 days maximum from login | `refresh_token` cookie: `HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/api/v1/auth` |

The rules that matter:

- **Refresh tokens rotate.** Every call to `POST /auth/refresh` uses up the current refresh token and sets a new cookie.
- **Reuse means theft.** If an already-used refresh token comes back, the server assumes it was stolen and revokes every session for that user.
- **Password changes end other sessions.** A reset or change rejects every access token issued before it. A password change then hands the caller a fresh session, so they stay signed in.
- **Logout** blacklists the current access token, deletes the refresh token and clears the cookie. Other devices stay signed in.
- **The cookie needs credentials.** Requests to login, refresh, logout and password change must use `credentials: 'include'`, or the browser won't send or store the cookie.

---

## 3. How the frontend uses the API

All network calls go through one module, `src/api/http.ts`. Nothing else in the app calls `fetch` directly. That module:

1. Attaches the access token to every request.
2. Turns error responses into a typed `ApiError`, so components switch on `error.code` and never parse message text.
3. On a 401 from a login-required route, refreshes the session once and retries the original request. Login is the exception: a 401 there means a wrong password, not an expired session.

**Keeping the session alive.** A timer refreshes the access token 60 seconds before it expires. Because the backend treats a duplicate refresh as theft, refreshing has to be single-flight:

- Within a tab, concurrent callers share one in-flight refresh promise.
- Across tabs, the refresh runs inside a Web Locks API lock (`navigator.locks`), so two tabs can never refresh with the same cookie.
- Login and logout are broadcast to other tabs over a `BroadcastChannel`, so every open tab agrees on who is signed in.

**Caching.** Server data lives in TanStack Query. Query keys include the viewer (anonymous or a user ID), so signing out or switching accounts never shows the previous user's cached data.

**Optimistic updates.** Clicking watchlist, rating or like updates every cached copy of that movie card immediately. The server's reply then replaces the guess with the real state, or rolls it back on error. Every activity endpoint returns the user's full state for that movie, which makes this simple.

**Rate limits.** When the API returns 429 with a `Retry-After` header, the UI shows a countdown instead of a generic error.

---

## 4. Shared shapes

**MovieCard.** One card type is used by every list, search result, home row and recommendation:

```json
{
  "movieId": 118, "title": "Interstellar", "year": 2014,
  "poster": "https://m.media-amazon.com/images/...jpg",
  "imdbRating": 8.7, "averageRating": 8.40,
  "likeCount": 95, "dislikeCount": 6,
  "inWatchlist": true, "watched": false
}
```

`inWatchlist` and `watched` are `null` for anonymous visitors. `averageRating` and the like counts come from an hourly batch job, so they can lag by up to an hour.

**UserMovieState.** One user's state for one movie:

```json
{ "inWatchlist": true, "watched": false, "rating": 9.0, "reaction": "LIKE" }
```

`reaction` is `LIKE`, `DISLIKE` or `NEUTRAL`, never `null`.

**Page.** Paginated lists share one wrapper:

```json
{ "results": [], "page": 0, "size": 20, "totalResults": 137, "totalPages": 7 }
```

`page` is 0-based. `size` defaults to 20 and is capped at 30. A page past the end returns an empty `results` array, not a 404.

**Login response.** Returned by login, refresh and password change:

```json
{ "accessToken": "eyJhbGciOi...", "expiresIn": 900, "user": { "userId": 42, "username": "Amir" } }
```

---

## 5. Endpoints

### Auth (`/auth`)

| Method & path | Access | What it does |
|---|---|---|
| `POST /auth/signup` | Public | Creates an unverified account and emails a verification link. Returns 201. |
| `POST /auth/login` | Public | Signs in by username. Returns a login response and sets the refresh cookie. |
| `POST /auth/refresh` | Public (cookie) | Rotates the refresh token and returns a new access token. |
| `POST /auth/logout` | Login | Ends this session. Returns 204 with no body. |
| `POST /auth/email/verify` | Public | Verifies an email with the token from the link. Single use. |
| `POST /auth/email/resend` | Public | Sends a new verification link. Same response whether or not the account exists. |
| `POST /auth/password/forgot` | Public | Emails a reset link (valid 10 minutes). Same response whether or not the account exists. |
| `POST /auth/password/reset` | Public | Sets a new password with the reset token and signs the user out everywhere. |
| `POST /auth/password/change` | Login | Changes the password, ends other sessions and returns a fresh session. |
| `POST /auth/email/change` | Login | Emails a confirmation link to the new address. The email doesn't change yet. |
| `POST /auth/email/change/confirm` | Public | Confirms the new email with the token from that link. |

Validation rules:
- **Username:** 3–32 characters (letters, digits, `_`, `.`, `-`), unique ignoring case, and can never be changed.
- **Email:** valid, at most 64 characters, stored lowercase.
- **Password:** 8–100 characters.

### Profile (`/me`)

| Method & path | Access | Returns |
|---|---|---|
| `GET /me` | Login | Username, email, join date, and watchlist, watched and rating counts |
| `GET /me/watchlist` | Login | Page of cards with `addedAt`, newest first |
| `GET /me/ratings` | Login | Page of cards with `rating` and `ratedAt`, newest first |
| `GET /me/watched` | Login | Array of `{ movieId, watchedAt }` (not paginated) |
| `GET /me/reactions` | Login | Array of `{ movieId, reaction, reactedAt }`, likes and dislikes only |

### Activity (`/movies/{id}/...`)

| Method & path | Body | What it does |
|---|---|---|
| `PUT` / `DELETE /movies/{id}/watchlist` | — | Adds to or removes from the watchlist |
| `PUT` / `DELETE /movies/{id}/watched` | — | Marks or unmarks the movie as watched |
| `PUT` / `DELETE /movies/{id}/rating` | `{ "rating": 8.5 }` | Sets (1.0–10.0, one decimal) or clears a rating |
| `PUT` / `DELETE /movies/{id}/reaction` | `{ "reaction": "LIKE" }` | Sets or clears a like or dislike |

All eight require login, are idempotent, and return the updated `UserMovieState`. Repeating a `PUT` changes nothing, and a `DELETE` succeeds even when there was nothing to remove. An unknown movie returns 404 `MOVIE_NOT_FOUND`.

### Catalog and discovery

| Method & path | Access | Returns |
|---|---|---|
| `GET /home` | Optional | Home page rows: For You (signed in only), Trending, Top Rated, Most Liked, IMDb Top 250. Up to 10 cards each, with no movie repeated across rows. |
| `GET /movies` | Optional | Page of cards. Filters: `genreId`, `languageId`, `year`. |
| `GET /movies/search?q=` | Optional | Fuzzy search over titles and people. `q` is 3–100 characters. |
| `GET /movies/{id}` | Optional | Full details: plot, ratings, genres, cast and crew, platform stats, Canadian availability, and `userState` when signed in |
| `GET /movies/{id}/similar` | Optional | Array of similar cards (`size` 1–30, default 10) |
| `GET /movies/trending` | Optional | Page: the current top 10 trending titles, loaded by the ETL |
| `GET /movies/top-rated` | Optional | Page: movies with 5+ user ratings, ranked by Bayesian weighted rating |
| `GET /movies/most-liked` | Optional | Page: movies ranked by like count |
| `GET /movies/imdb-top-250` | Optional | Page: movies with 25,000+ IMDb votes, ranked by IMDb rating and capped at 250 |
| `GET /genres` | Optional | Genres that have at least one movie (cached for 1 hour) |
| `GET /languages` | Optional | Languages that have at least one movie (cached for 1 hour) |

`GET /movies` and `GET /movies/search` reject unknown query parameters with a 400. That catches typos like `?genre=` instead of silently ignoring them.

### Recommendations

| Method & path | Access | Returns |
|---|---|---|
| `GET /recommendations` | Login | Page of cards, each with a `reason`, up to 300 items |

Possible reasons: `More with <Person>`, `Because you liked <Title>`, `Matches your taste in <Genre>`, or `Popular on CineSmart` for new users without enough history. The list never includes movies the user has already watched, rated, reacted to or added to the watchlist.

---

## 6. Errors

Every error, whether it comes from a controller or a security filter, has the same shape:

```json
{
  "status": 400, "code": "VALIDATION_FAILED", "message": "Invalid request fields",
  "path": "/api/v1/auth/signup", "timestamp": "2026-10-12T14:03:00.512Z",
  "fields": { "email": "must be a well-formed email address" }
}
```

Switch on `code`, never on `message`: messages are for people and may change. `fields` appears only for field-level validation errors, so forms can show each message next to its input.

| Code | Status | When |
|---|---|---|
| `VALIDATION_FAILED` | 400 | Input broke a rule |
| `BAD_REQUEST` | 400 | Malformed body, wrong type, or an unknown query parameter |
| `TOKEN_INVALID` | 400 | Email link token is unknown, expired or already used |
| `UNAUTHORIZED` | 401 | Missing or bad access token, or a failed refresh |
| `INVALID_CREDENTIALS` | 401 | Wrong username or password at login |
| `ACCOUNT_NOT_VERIFIED` | 403 | Correct password, but the email isn't verified yet |
| `MOVIE_NOT_FOUND` | 404 | No movie with that ID |
| `EMAIL_TAKEN` / `USERNAME_TAKEN` | 409 | Already registered |
| `ACCOUNT_LOCKED` | 429 | Five failed attempts; locked for 1 hour |
| `RATE_LIMITED` | 429 | Too many requests (comes with `Retry-After`) |
| `SERVICE_UNAVAILABLE` | 503 | Redis is down on a flow that can't run safely without it |
| `INTERNAL_ERROR` | 500 | Something unexpected; no details are exposed |

---

## 7. Rate limits

Limits use fixed windows, are stored in Redis, and return 429 with `Retry-After`.

| Applies to | Limit |
|---|---|
| Login (per IP) | 10 per minute |
| Signup, forgot password, resend, email and password change (per IP) | 5 per 15 minutes |
| Email link tokens: verify, reset, confirm (per IP) | 10 per 15 minutes |
| Public browsing and refresh (per IP, shared) | 120 per minute |
| Activity writes (per user, shared) | 60 per minute |
| Profile and recommendation reads (per user, shared) | 120 per minute |

On top of these, five failed logins lock a username for an hour, and ten failed logins block the IP from logging in for an hour. Unknown usernames are counted and locked the same way, so a lock never reveals whether an account exists.

---

## 8. When Redis is down

Redis holds sessions, counters and token blacklists, so I picked a failure mode for each feature on purpose:

| Feature | Behaviour without Redis |
|---|---|
| Browsing, search, profile, activity | Keep working |
| Rate limits | Fail open: not enforced until Redis is back |
| Access-token revocation checks | Fail open: tokens work until they expire (at most 15 minutes) |
| Login, refresh, signup, email and password flows | Fail closed: return 503 |

Logins fail closed because lockouts and sessions can't be trusted without Redis. Browsing fails open because a site you can't browse is worse than one that briefly skips rate limiting.
