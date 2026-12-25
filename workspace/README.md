# Event Tickets

| Folder | What |
|---|---|
| [`backend/`](backend/README.md) | Event Tickets API: Spring Boot 4.1 · Java 25 · PostgreSQL · JWT |
| [`android/`](android/README.md) | Android app: Kotlin · Jetpack Compose · MVVM |
| [`web/`](web/README.md) | Web app: Next.js · React · Tailwind CSS (component gallery only so far) |
| [`docs/`](docs/README.md) | Homework briefs and reference links for both projects |

## Quick start

```sh
cd backend
docker compose up -d --build     # API on http://localhost:8090 (database settings: /home/saonang/env/.env)
```

Then open `android/` in Android Studio and run the app on an emulator.
