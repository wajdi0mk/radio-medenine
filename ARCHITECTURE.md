# Architecture

One backend, two clients, one database, and YouTube for anything that moves.

```
   ┌──────────────────────┐          ┌──────────────────────┐
   │  Vue admin website   │          │    Android app       │
   │  the station owner   │          │    the listener      │
   └──────────┬───────────┘          └──────────┬───────────┘
              │  /admin/v1  (login required)    │  /v1  (public)
              └────────────────┬────────────────┘
                               ▼
                    ┌──────────────────────┐
                    │   Fastify API        │   one process, one codebase
                    │   TypeScript         │   Node 22+
                    └──────────┬───────────┘
                               ▼
                    ┌──────────────────────┐
                    │   SQLite             │   one file: backend/data/radio.db
                    │   news, programmes,  │
                    │   events, settings   │
                    └──────────────────────┘

   The app also talks to one service that is not ours:

                    ┌──────────────────────┐
                    │   YouTube            │   the video and the live stream,
                    │   embedded player    │   hosted and delivered by YouTube
                    └──────────────────────┘
                               ▲
                               │  https://www.youtube.com/embed/<id>
                               │  (loaded in a WebView; nothing is proxied)
```

**The station stores addresses, not media.** An article has an image and text; a
programme has a title, a description, a picture and a YouTube link. Video never
passes through this system.

---

## What each component is responsible for

### The Fastify API — the only source of truth

Everything both clients know comes from here. It owns:

- The database schema and all reading and writing of it.
- **Authentication** for the console: password sign-in, sessions, CSRF protection.
  The phone app has no account and never will.
- Validation. A payload the API does not understand is refused with a message,
  not stored hopefully.
- Deriving what can be derived — read time, excerpt, slugs, image dimensions — so
  two clients cannot disagree about the same record.

Its two surfaces are separated structurally rather than by convention: the admin
routes are registered inside a child scope carrying the authentication hook, so a
new admin route is protected by default. Adding a route *outside* that scope is what
it would take to expose one by accident.

**The API is not a video service.** It stores a YouTube URL and hands it back.

### The Vue admin website — where content is created

The station owner's tool. It owns nothing; it is a window onto `/admin/v1`.

It carries **no duplicated business rules** — no read-time computation, no slug
generation, no excerpt logic. It shows what the server sends and sends back what
the owner typed. Where the two could drift, the server wins.

Its design, navigation and authentication are fixed and are not part of any planned
change. New screens are built from the pieces that exist: the same form controls,
the same image upload, the same preview, the same status handling.

### The Android app — what the listener sees

Read-only, apart from nothing at all: it never writes to the backend. It owns:

- Rendering the four sections: البث المباشر · أخبار · شباب ومجتمع · برامج.
- Local presentation decisions — relative Arabic timestamps, RTL layouts, image
  sizing — that do not change what the data means.
- **Distinguishing four states, always, on every networked screen:** loading,
  ready, empty, unreachable. An empty list is never shown for a request that failed.

**It embeds YouTube; it does not play video itself.** A `WebView` loads YouTube's
own embed page and YouTube's player runs inside it — YouTube's controls, YouTube's
branding, YouTube's advertising, untouched.

### SQLite — the station's own archive

One file, `backend/data/radio.db`, gitignored. It holds the station's content and
nothing that could be regenerated. Media lives elsewhere.

### The two sources — and the one thing that is not an integration

A station item's video comes from **YouTube** or from **Facebook**, and both are stored
as an address rather than as media. What differs is what the app can do with it.

**YouTube is embedded.** The app loads YouTube's own embed page in a `WebView` it
controls the contents of, and YouTube's player runs inside it. It is not an integration
in the code sense: no API key, no channel import, no automatic detection of whether the
station is live. **The owner pastes a URL and clears it when he stops.**

**Facebook is not embedded, and cannot be.** There is no Graph API here, no Meta login
and no access token; nothing is downloaded and nothing is rehosted. The app hands the
stored address to the operating system — `ACTION_VIEW`, with no package named — and
whatever the listener has opens it. **The server never calls Facebook at all**, not even
to check that the address works: validation is a host allowlist and a set of path shapes,
and it proves nothing about whether the content is public, still there, or permitted to
be shown. That is stated on the console's screen and in the app's copy, because the
alternative is a promise the product cannot keep.

**`source_type` is the field everything branches on**, and the two are deliberately not
interchangeable: a Facebook item has no `embed_url` and no video id, and a client that
assumes one is looking at a bug it cannot recover from.

The only other third party is the phone's own system, which is not a dependency this
project manages.

---

## The entities

Seven tables exist today. The product needs one more. Deliberately few.

| Table | Holds | Status |
| --- | --- | --- |
| `admin_users` | The owner's account. Password stored as a scrypt hash, never plaintext. | exists |
| `admin_sessions` | Live console sessions. Stores a SHA-256 of the cookie value, never the cookie. | exists |
| `articles` | News: title, excerpt, body blocks, image, category, publication date, published/draft status, original Facebook link, a flag for an estimated date. | exists |
| `programmes` | **To be created.** Title, description, image, YouTube URL, publication date, category (programme or youth), published/draft status. | **planned** |
| `settings` | **To be created.** One row. Holds the current YouTube livestream URL, or nothing. One station, one stream — this does not need a table per stream. | **planned** |
| `live_events` | Scheduled broadcasts. Used by the app's "what is coming up" list and the console's event screen. | exists — see the note below |
| ~~`competitions`, `matches`, `standings`~~ | Sport. Fixtures, results and league tables, all with invented contents. | **removed from the product on 12 October 2026** — see below |

**A note on the three sport tables.** They are no longer created, no longer read and no
longer written; the module that queried them and the routes that served them are gone,
and those routes answer `404`. **An existing database still holds them, and that is
deliberate rather than unfinished** — `CREATE TABLE IF NOT EXISTS` only ever adds, so
removing the statements from the schema does not drop anything, and dropping them is a
deployment step that wants a backup and a reason rather than a restart. There is no
destructive migration in this codebase and none is planned as part of this removal.

**A note on `live_events`.** It exists and works, and it is not what the Live tab
needs. The Live tab needs *one YouTube URL*, which is why `settings` is the planned
shape. `live_events` is the richer model — a schedule of broadcasts with kinds,
presenters and times — and the current scope does not ask for it. It is not being
removed, and it is not being extended. **Whether it stays is a decision for Phase 1,
not an oversight.**

**What is deliberately not an entity:** no `users` for listeners, no `likes`, no
`comments`, no `categories` table (categories are a constant — six values that do
not change without a release), no `media` table (there is no media library, only
URLs and uploaded images on disk), no `analytics_events`.

---

## The endpoints

What exists today, and what the remaining phases add. Nothing here is implemented
that is not needed by a client that exists.

### Public — `/v1`, no credentials

| Endpoint | Purpose | Status |
| --- | --- | --- |
| `GET /v1/health` | Is the process alive | exists |
| `GET /v1/config` | The first call the app makes: version floor, feature flags | exists |
| `GET /v1/live` | Is the station on air now, and if not, what is next | exists |
| `GET /v1/events`, `/v1/events/{id}` | The schedule underneath it | exists |
| `GET /v1/articles`, `/v1/articles/{id}` | The news feed and one article, by id **or** slug | exists |
| `GET /v1/media/uploads/{name}` | An image the owner uploaded | exists |
| `GET /v1/media/demo/{seed}.png` | Generated placeholder images. A development stand-in; goes when real images do. | exists, temporary |
| `GET /v1/stream` | **The current YouTube livestream URL, or nothing** | **planned — Phase 1** |
| `GET /v1/programmes`, `/v1/programmes/{id}` | The programme list and one programme | **planned — Phase 2** |
| ~~`GET /v1/matches`, `/v1/competitions`, `/v1/competitions/{id}/standings`~~ | Sport | **removed 12 October 2026; all three now answer `404`** |

> **`/v1/live` and `/v1/stream` are two different things, and the difference matters.**
>
> - **`GET /v1/live` exists today.** It answers "is the station on air right now, and
>   if not, what is next" — a status question, backed by the `live_events` schedule.
>   It is what the Live screen reads now, and it is not a video address.
> - **`GET /v1/stream` is planned, for Phase 1.** It answers a narrower question:
>   *what is the current YouTube URL, or is there none*. One value, no schedule.
>
> **Phase 1 must decide whether both are needed rather than assuming it.** The Live
> screen today reads `/v1/live` and renders an off-air card plus the upcoming list.
> Adding a video player means it needs a URL as well. Two honest options, and the
> choice belongs to Phase 1:
>
> 1. Keep both — `/v1/live` for "what is on", `/v1/stream` for "where to watch it".
>    The Live screen then makes two calls, which is what it already does today.
> 2. Fold the URL into `/v1/live` and have one call answer both. Fewer moving parts,
>    but it puts a video address on a status endpoint.
>
> **Either way, the current Live screen must keep working.** It is not acceptable for
> Phase 1 to leave the tab showing less than it shows now.

### Private — `/admin/v1`, password and session

| Endpoint | Purpose | Status |
| --- | --- | --- |
| `POST /admin/v1/auth/login`, `/logout`, `GET …/me`, `POST …/password` | Sign in, sign out, who am I, change password | exists |
| `GET`/`POST /admin/v1/articles`, `GET`/`PATCH`/`DELETE …/{id}`, `…/{id}/publish`, `…/{id}/unpublish` | The newsroom | exists |
| `POST /admin/v1/media` | Upload an image | exists |
| `GET`/`POST /admin/v1/live-events`, `…/{id}/golive`, `…/{id}/end` | Schedule a broadcast and take it on air | exists |
| `GET`/`PUT`/`DELETE /admin/v1/stream` | Read, set or clear the livestream URL | **planned — Phase 1** |
| `GET`/`POST /admin/v1/programmes`, `…/{id}`, publish, unpublish, delete | Programme management | **planned — Phase 2** |

**Conventions every new endpoint follows**, because they already exist and a
second way of doing anything is worse than a slightly awkward first way:

- One error envelope for both surfaces, from `backend/src/errors.ts`.
- One `request_id` echoed back on every response, for tying a screenshot to a log line.
- Cursor pagination, opaque to clients, fetching one row more than asked to answer
  "is there more" without a second count.
- Values that are an enum in the contract are validated against that enum; an
  unknown value is a `400` naming the parameter, not a silent empty list.
- `404` means "not found" and is rendered as such; it is never used for "the server
  broke".

---

## The visual layer

The app's appearance is not decoration bolted on at the end; it is part of what the
product is. [PRODUCT-SCOPE.md](PRODUCT-SCOPE.md) § 7–15 states the requirements.
This is how they are built.

**Where the colours live.** One file, `android/app/src/main/java/tn/radiomedenine/app/ui/theme/`,
holds the palette mapped onto Material 3's colour roles, in two variants — light and
dark. **No screen contains a literal colour.** A screen asks for `primary` or
`surfaceVariant` and the theme decides what that means, which is what makes a palette
change a one-file change instead of a search across the codebase.

**The palette is the station's own.** Red, blue and white, measured from the logo
rather than taken from an older design document — the two disagreed, and the logo
won. Every contrast ratio in the theme file is computed and written beside the value
it describes, so a later edit can see what it is breaking.

**Two rules that are easy to break and are therefore written down:**

- **Red is a signal, never a body colour.** It marks a selected filter, a live
  indicator, a category accent. It does not carry paragraphs, because it does not have
  the contrast for them in either mode.
- **A colour means the same thing in both modes.** Light and dark change a colour's
  lightness, never its meaning. If red means "selected" in light mode it means
  "selected" in dark.

**How screens are built.** From a small set of shared pieces in the app —
`RemoteUi.kt` for the four states, the card components, the badge. A new screen is
assembled from those. **A screen that draws its own loading card, its own empty state
or its own card is a defect**, because that is how two screens come to disagree about
what "empty" looks like.

**Responsiveness is structural, not per-screen.** Nothing is given a fixed width.
Content fills what it is given, text wraps, images scale, and a list is a single
column at every size. There is no breakpoint logic to maintain because there is no
second layout.

---

## Documentation authority

**Four documents at the repository root are the product:** `README.md`,
`BUILD-PLAN.md`, `ARCHITECTURE.md` and `PRODUCT-SCOPE.md`.

**Everything under `docs/` is historical.** Those 25 documents were written before
the product was narrowed, and several describe a system several times this size —
microservices, PostgreSQL and Redis, an iOS app, offline reading, push notifications,
analytics, a custom streaming origin. They are kept because the reasoning in them is
still worth reading, and because deleting work loses the argument for why it is not
being done.

**Where they disagree with the four root documents, the root documents win.** This is
not a preference, it is the rule: a document under `docs/` that describes an excluded
feature is describing history, not a requirement. Any such document that is still
being read as a plan should be marked withdrawn in place, the way
`docs/backend/streaming.md` already is.

---

## What must not be introduced

Every one of these has a plausible-sounding argument for it and none of them is
worth the cost here. **This list is a constraint on the code, not a preference.**

| Not this | Because |
| --- | --- |
| A video player we write, or video files we host | YouTube hosts and delivers it. We store a URL. |
| Any audio playback, streaming, encoder or CDN | The station removed audio from the product entirely. |
| A second programme model for youth content | Youth is a category of a programme. One model, one player, one editor. |
| PostgreSQL, Redis, a message queue | One station, a few hundred rows, one process. SQLite is a file. |
| Microservices, a gateway, service discovery | The clients see only the API contract; the number of processes is invisible to them. |
| An ORM or a repository layer over SQLite | The queries are simple and visible. A layer would add a place for them to be wrong. |
| A dependency-injection container | Objects are created once in the app's root and passed down. |
| A state-management library in the console | Four screens and a handful of values. |
| iOS, or a cross-platform rewrite to get it | A second codebase and a Mac, for a product not yet proven on the first one. |
| Listener accounts, likes, comments, chat | It is a radio station's news app, not a social network. |
| Push notifications, analytics, A/B tests | Not asked for, and each one is a permanent operational cost. |
| Offline downloads and a sync engine | The hardest thing here by an order of magnitude, for a station whose content is small text. |
| An admin audit log, roles or a kill switch | One account, one person. The audit log is the one worth revisiting — see [BUILD-PLAN.md](BUILD-PLAN.md). |
| A second database for "later scale" | There is no later scale. If there is, it will be a different machine, not a different schema. |

---

## The rules the code already follows

Kept because they are load-bearing, and worth stating to anyone adding to this.

1. **A failure is never rendered as emptiness.** Loading, ready, empty and
   unreachable are four different things, and a screen that shows "nothing here"
   when the truth is "we could not ask" has told the listener something false about
   the station.
2. **Null means unknown, never zero.** A match that has not started has no score, and
   must never display 0–0.
3. **Nothing invented is presented as real.** Placeholders are labelled as
   placeholders in the code and in this documentation. A guessed date carries a
   visible mark.
4. **The contract changes before the code does.** `contracts/openapi.yaml` is the
   interface; an endpoint that is not in it is not implemented.
5. **A cancelled requirement is marked withdrawn, not deleted**, with the date and
   the reason — so cross-references keep working and the idea cannot creep back in
   unnoticed.
