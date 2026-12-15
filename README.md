# Radio Médenine

An Android app and an Arabic (right-to-left) admin website for a local radio station in Médenine, Tunisia. This is a client project for the station, paused at the client's request before it was completed.

The station publishes mostly on Facebook and has no app of its own. This project gives listeners a native app for live broadcasts, news and programmes, and gives the station's owner a web console to publish without a developer.

This repository is the public case study: the README and [ARCHITECTURE.md](ARCHITECTURE.md). The source code is in a private repository and is available on request.

## What it does

- **Admin console (Vue 3, RTL Arabic):** sign in, write and publish news articles with images and categories, manage programmes, and set the station's live broadcast.
- **API (Fastify 5):** one process serving a public read API for the app and a login-protected API for the console.
- **Android app (Kotlin, Jetpack Compose):** four Arabic RTL tabs: Live, News, Youth and Community, Programmes.
- **Video from two sources, handled differently by design:** YouTube is played inside the app through YouTube's own embed; Facebook links are validated against a host allowlist, rebuilt, and opened outside the app. Nothing is hosted, downloaded or scraped, and there is no Meta login or API token.

## Stack

| Part | Technology |
| --- | --- |
| API | Node 22+, TypeScript, Fastify 5 |
| Database | SQLite (`node:sqlite`), a single file |
| Admin console | Vue 3, Vite, TypeScript |
| Android app | Kotlin, Jetpack Compose (Material 3), Gradle |
| API description | One OpenAPI YAML file; client types are written by hand |

## Status

**Working**
- The API and the admin console build and run locally.
- The console can create, edit, preview, publish and delete news, and manage programmes and the live source.
- The Android source has the four tabs wired together and 80 unit tests.
- A fresh database includes 13 invented sample articles, so the app has content to show. They are sample content, not real reporting.

**Unconfirmed**
- Playing a YouTube video inside the Android app is implemented but has not been confirmed working. The emulator used so far could not render the player.

**Not done**
- Not deployed anywhere, and there is no CI.
- Authentication is a single owner account, with no roles.
- iOS, push notifications and analytics are specification only, not built.

## Architecture

```
  Vue admin console ─┐
                     ├──>  Fastify API  ──>  SQLite
  Android app ───────┘
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the components, data model and the reasoning behind the YouTube and Facebook handling.

## Author

Wajdi. GitHub: [@wajdi0mk](https://github.com/wajdi0mk)
