# Runique

Runique is a multi-module running tracker for Android phones and Wear OS watches. It tracks runs with live location on Google Maps, stores them offline first, syncs them with a backend, and mirrors the active run on the watch.

I built it following PL Coding's Android Essentials course bundle. The course's reference project is [philipplackner/Runique](https://github.com/philipplackner/Runique).

## What's inside

- **Project planning and architecture:** feature modules split into data, domain and presentation, plus shared core modules.
- **Gradle at scale:** version catalog and convention plugins in `build-logic` for application, library, Compose, Room, Ktor, JUnit 5 and dynamic feature modules.
- **Authentication:** register and log in with access and refresh tokens, stored with EncryptedSharedPreferences.
- **Offline first:** runs are saved to Room first and synced with WorkManager when the network is back.
- **Run tracking:** live location on Google Maps (maps-compose), a foreground service for the active run, and a run overview.
- **Dynamic feature module:** analytics is delivered on demand (`analytics:analytics_feature`).
- **Wear OS:** Compose for Wear OS, Health Services for heart rate and exercise tracking, ambient mode, and phone-watch sync over the Wearable Data Layer.
- **Testing:** JUnit 5, AssertK and Turbine unit tests, plus Android instrumented tests, with shared test helpers in `core:test` and `core:android-test`.

## Tech stack

| Area | Tools |
| --- | --- |
| Language and UI | Kotlin 2.0, Jetpack Compose, Compose for Wear OS |
| DI | Koin |
| Network | Ktor client, kotlinx.serialization |
| Persistence | Room, EncryptedSharedPreferences |
| Background work | WorkManager, foreground service |
| Maps and location | Google Maps Compose, Play Services Location |
| Wear OS | Health Services, Wearable Data Layer |
| Tests | JUnit 5, AssertK, Turbine, AndroidX instrumented tests |

## Modules

```
app                      phone app
auth/        data, domain, presentation
run/         data, domain, presentation, location, network
analytics/   data, domain, presentation, analytics_feature (dynamic feature)
wear/        app, run/data, run/domain, run/presentation
core/        domain, data, database, notification, connectivity,
             presentation/designsystem, presentation/designsystem_wear,
             presentation/ui, test, android-test
build-logic  convention plugins
```

## How to run it

You need two keys in `local.properties`:

```
API_KEY=<RUNIQUE_API_KEY>
MAPS_API_KEY=<GOOGLE_MAPS_API_KEY>
```

1. `API_KEY` for the Runique backend, granted with the course.
2. `MAPS_API_KEY` from the Google Cloud Console, with the Maps SDK for Android enabled.

Then build `app` for the phone and `wear:app` for the watch.

## Author

Juan David Gaines Puyo. [GitHub](https://github.com/juandgaines) · [LinkedIn](https://www.linkedin.com/in/juan-gaines/)
