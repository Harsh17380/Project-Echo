# Development workflow

This guide describes the current scaffold and planned local setup. PostgreSQL, Flyway, Redis, and AI provider configuration are not required for the application as it exists today.

## Required tools

- Git for source control.
- Node.js and npm for the frontend. Use a Node release compatible with Vite 8; Node.js 22 LTS is a suitable choice.
- JDK 21 for the backend.
- Maven Wrapper, included in `Backend/`; a separate Maven installation is not required.

The wrapper's version and distribution URL are set in `Backend/.mvn/wrapper/maven-wrapper.properties` (Wrapper 3.3.4, Maven 3.10.2). The project targets Java 21 and Spring Boot 4.2.0 in `Backend/pom.xml`.

## Java 21 configuration

Confirm the JDK installation and selection in the same terminal where Maven will run:

```powershell
$env:JAVA_HOME
where.exe java
java -version
```

`JAVA_HOME` should point to the JDK 21 installation, and the first `java` returned by `where.exe` should be from that JDK. For a one-terminal PowerShell session, set it for that process/session (adjust the path if your JDK is elsewhere):

```powershell
$env:JAVA_HOME = 'C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot'
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
java -version
```

This affects only that PowerShell process and child commands. IntelliJ's configured project SDK and an external terminal's `JAVA_HOME`/`PATH` are separate settings. Configure them independently if needed; no global Java setting is required by this guide.

Check which JVM Maven Wrapper will use with:

```powershell
cd Backend
.\mvnw.cmd -version
```

The output should list Java 21 and its runtime path. On first use, Maven Wrapper may download its configured Maven distribution.

## Frontend commands

From the repository root, run:

```powershell
cd Frontend
npm ci
npm run dev
```

`npm ci` installs the exact dependency tree recorded in `package-lock.json`. Vite prints the development URL. To build and preview the production bundle:

```powershell
npm run build
npm run preview
```

The current frontend is still the Vite starter. Phaser is installed but not initialized in a game scene.

## Backend commands

From the repository root, use a terminal configured for Java 21:

```powershell
cd Backend
.\mvnw.cmd spring-boot:run
```

The scaffold starts on Spring Boot's default port unless overridden. Actuator is included; the default health endpoint is `http://localhost:8080/actuator/health`. There are no game REST endpoints or database connection in the current implementation.

Run backend tests and build the packaged artifact with:

```powershell
cd Backend
.\mvnw.cmd test
.\mvnw.cmd package
```

## Git workflow

- Create a short-lived branch for each focused milestone or change.
- Keep changes small enough to review and describe the user-visible or architectural result.
- Commit only files relevant to that change; do not commit build outputs, local configuration, credentials, or generated dependency directories.
- Use concise commit subjects in the imperative mood, for example `Document initial architecture` or `Add station scene shell`.
- Review `git diff` and `git status` before committing. Do not commit or push without the project owner's instruction for that task.

These conventions are recommendations; no automated commit-message rule is configured in the repository.

## Environment variables and secrets

The current backend defines only `spring.application.name`; no database or AI environment variables are consumed yet. When these integrations are added, document variable names and safe setup steps, but keep actual values in local ignored files or a secret store. Never commit provider keys, database passwords, access tokens, or production connection strings. Do not put server secrets in Vite variables or frontend code: values bundled into a browser application are public to its users.

PostgreSQL connection variable names are proposed in [Database design](DATABASE.md). Hosted AI credentials and database values must remain optional so local development and the core game can work without paid services.

## Troubleshooting

| Symptom | Checks |
| --- | --- |
| Maven reports an unsupported Java version or uses the wrong JVM | In the same terminal, inspect `$env:JAVA_HOME`, `where.exe java`, and `java -version`; then inspect `.\mvnw.cmd -version`. Point that terminal/session at JDK 21. IntelliJ's SDK setting does not automatically guarantee the terminal uses the same JDK. |
| Maven Wrapper appears to hang or cannot download Maven/dependencies | Check network/proxy access to the configured Maven repository and inspect the complete wrapper output. The configured distribution is Maven 3.10.2. |
| Maven cannot open a `.m2` lock file | Check whether another Maven process is running and whether the current user can access the local Maven repository and its `.locks` directory. Do not delete lock files while a Maven process may be using them. Retry after resolving the file-access or concurrent-process issue. |
| Frontend dependencies do not match the lockfile | From `Frontend/`, run `npm ci` and review any error output. This replaces the local `node_modules` tree from the committed lockfile; it does not update dependency versions. |
| Vite build fails | Confirm Node/npm versions, run `npm ci` from `Frontend/`, and rerun `npm run build`; review the first reported source or dependency error. |
| Backend health URL does not respond | Confirm the backend started successfully, check its startup output and port, then request `http://localhost:8080/actuator/health`. Actuator is included, but another process or local port configuration can affect the URL. |

For database connectivity issues, first remember that PostgreSQL is not configured in the current scaffold. Database troubleshooting becomes applicable after the persistence milestone.
