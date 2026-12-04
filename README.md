# PROJECT ECHO

PROJECT ECHO is an AI-native interactive detective game set in Meridian Research Station, a futuristic research facility. A sudden shutdown coincides with the disappearance of a lead scientist. Players investigate the station, find evidence, and question people whose accounts may conflict.

The game is designed around a clear boundary: the game engine owns the facts, rules, evidence, and story progression. AI can help produce character dialogue in a future milestone, but its output is untrusted and cannot directly change authoritative game state. Core investigation must remain playable without a paid service or configured AI model.

## Core concept

- Explore locations in the research station.
- Collect evidence and use it to advance the investigation.
- Meet characters with distinct personalities, motives, and knowledge boundaries.
- Add natural-language conversations in a future milestone.
- Let player choices shape the investigation and its possible conclusions.

Only the repository scaffolding is implemented today; the game systems above are planned.

## Technology

| Area | Technology |
| --- | --- |
| Frontend | JavaScript ES modules, Phaser 3.90.0, Vite 8.4.1, HTML, CSS |
| Backend | Java 21, Spring Boot 4.2.0, Maven Wrapper, Spring Web, Actuator, Validation |
| Planned persistence | PostgreSQL, with Supabase-hosted PostgreSQL as the planned initial hosted option; Flyway migrations |
| Future/optional | Redis for a demonstrated need; provider-independent AI with local Ollama experiments and optional hosted providers; voice interaction later |

The backend version and dependencies are defined in `Backend/pom.xml`. Frontend dependency ranges and exact lockfile resolutions are in `Frontend/package.json` and `Frontend/package-lock.json`.

## Repository structure

```text
Project-Echo/
├── Backend/
│   ├── .mvn/wrapper/             Maven Wrapper distribution settings
│   ├── src/main/java/            Spring Boot application entry point
│   ├── src/main/resources/       Backend application properties
│   ├── src/test/java/            Backend tests
│   ├── pom.xml
│   ├── mvnw
│   └── mvnw.cmd
├── Frontend/
│   ├── public/                   Static public assets
│   ├── src/                      Vite starter JavaScript, CSS, and assets
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   └── DEVELOPMENT.md
└── README.md
```

## Prerequisites

- Git.
- Node.js compatible with the installed Vite 8 release and npm. Node.js 22 LTS is a suitable development choice.
- JDK 21. Ensure the terminal running Maven uses this JDK; IntelliJ's project JDK setting does not necessarily configure external terminals.
- Network access for the first dependency and Maven Wrapper downloads. After dependencies are available locally, day-to-day development can use the local toolchain; hosted AI is not required.

PostgreSQL is not needed for the current scaffold because the backend does not yet connect to a database.

## Run the frontend

From the repository root, in PowerShell:

```powershell
cd Frontend
npm ci
npm run dev
```

Vite prints the local development URL in the terminal. To create a production bundle or serve that bundle locally:

```powershell
npm run build
npm run preview
```

## Run the backend

Use a terminal configured for JDK 21. From the repository root, in PowerShell:

```powershell
cd Backend
.\mvnw.cmd spring-boot:run
```

The application uses Spring Boot's default HTTP port unless configured otherwise. Actuator is included; the default health URL is `http://localhost:8080/actuator/health`. The current scaffold has no game API or database connection.

Run backend tests and create a packaged artifact with:

```powershell
cd Backend
.\mvnw.cmd test
.\mvnw.cmd package
```

The Maven Wrapper downloads the configured Maven distribution on first use if it is not cached. See [Development workflow](docs/DEVELOPMENT.md) for toolchain setup, Git practices, and troubleshooting.

## Current implementation status

- **Frontend:** Vite starter page and counter; Phaser 3.90.0 is installed but no Phaser game scene is implemented.
- **Backend:** Spring Boot application scaffold with Actuator, Validation, Spring Web, and a context-load test. There are no game endpoints, domain modules, persistence entities, or migrations yet.
- **Database and AI:** PostgreSQL/Flyway persistence and AI integration are planned, not implemented.
- **Verification:** The frontend production build has passed. The project owner reports that the Spring Boot test and backend startup/health check passed with Java 21. A later verification in a separate terminal reached Maven but could not start project scanning because Maven could not open a lock file in the local `.m2` repository; see the development guide. Results depend on the environment.

## Planned roadmap

The order is tentative; each milestone should stay small and reviewable.

1. Replace the starter page with a Phaser application shell and an initial explorable station scene.
2. Define the game domain and authoritative rules for locations, evidence, and investigation progress.
3. Add a small REST API and connect the frontend to backend-owned state.
4. Introduce PostgreSQL persistence and Flyway migrations when saved player/session progress is needed.
5. Add character profiles and conversations with explicit knowledge boundaries.
6. Add provider-independent AI dialogue behind validated backend interfaces, keeping the game usable without a model.
7. Explore voice interaction and additional outcomes after the text investigation loop works.

See [Architecture](docs/ARCHITECTURE.md), [Database design](docs/DATABASE.md), and [Development workflow](docs/DEVELOPMENT.md) for planned boundaries and working practices.
