# Database design (planned)

No database connection, persistence entity, or migration is implemented yet. This document records a starting design for a later persistence milestone; table names and columns are candidates and should be refined against actual gameplay needs before migrations are written.

## PostgreSQL selection

PostgreSQL is the planned primary database because it is a mature relational database with transactions, foreign keys, constraints, and indexes suited to player sessions, evidence, and structured story progress. It supports a clear source of truth while keeping integrity rules close to stored data. Supabase-hosted PostgreSQL is the planned initial hosted option; local PostgreSQL development should remain possible so local play does not depend on a paid service.

Flyway is planned to apply ordered, versioned schema migrations. PostgreSQL and Flyway are not currently dependencies or active configuration.

## Candidate entities and relationships

The following are logical entities, not implemented JPA entities or SQL tables. Normalize stable reference data separately from session-specific state, and add only what a feature needs.

| Candidate table | Purpose and likely relationships |
| --- | --- |
| `players` | Player/account identity if accounts are introduced. One player can own multiple game sessions. Avoid storing credentials directly; use an appropriate identity mechanism if authentication is added. |
| `game_sessions` | A playthrough owned by a player (nullable ownership may support local/guest play). Stores lifecycle and timestamps. One session has progress, discoveries, and conversations. |
| `session_progress` | Session-specific objective flags, milestones, and ending-relevant state. References `game_sessions`; structure should follow concrete rules rather than serialize all state into an opaque blob. |
| `characters` | Stable character definitions such as identity and authored profile. Reusable across sessions. Avoid putting private per-session memory on this shared row. |
| `session_characters` | A character's session-specific status, relationship, and allowed knowledge/memory scope. References a session and a character. |
| `evidence` | Stable authored evidence definitions: identifier, description, and discovery rule metadata. |
| `session_evidence` | Evidence discovered in a particular session, with discovery time/source and any session-specific status. References a session and evidence; uniqueness prevents duplicate discovery where appropriate. |
| `conversations` | A conversation belonging to a session and character (and potentially a player participant). References the relevant session and character. |
| `conversation_messages` | Ordered player/character turns belonging to a conversation. Store only what the product needs, with retention and privacy considered. |
| `character_memories` | Optional scoped memory facts derived from validated events or dialogue. References the session character and, when useful, the source event/message. Must preserve knowledge boundaries and be validated. |

The relationship shape is roughly: `players 1—many game_sessions`; `game_sessions 1—many session_progress records` (or a single progress record if that model is chosen); `game_sessions many—many characters` through `session_characters`; `game_sessions many—many evidence items` through `session_evidence`; and `conversations` belong to a session and character, with ordered messages and optional scoped memories.

## Integrity and query design

- Use primary keys for row identity and foreign keys for ownership and parent-child relationships.
- Add `NOT NULL`, `UNIQUE`, and `CHECK` constraints where they express real invariants, such as one discovery per evidence/session pair or valid lifecycle values.
- Use transactions for a state-changing action that must update progress and record a discovery together.
- Index foreign keys and common lookup paths, such as sessions by owner, discoveries by session, and conversations by session/character. Confirm indexes against real queries; avoid indexing every column.
- Use timestamps consistently and consider optimistic concurrency/version fields if multiple requests can update one session concurrently.
- Define deletion and retention behavior deliberately, especially for conversation text and memory records. Avoid storing sensitive data without a product need.

The application layer remains responsible for game rules. Database constraints add durable integrity protection but do not replace authorization or validation.

## Flyway migration strategy

When persistence begins:

1. Add PostgreSQL and Flyway dependencies/configuration in the implementation milestone that needs them.
2. Create small, ordered migrations under the conventional `src/main/resources/db/migration` location, for example `V1__create_game_sessions.sql`.
3. Review migrations as durable schema history; prefer forward migrations over editing migrations already applied to shared environments.
4. Apply migrations automatically in local/test environments as configured, and use a deliberate release process for hosted environments.
5. Test migrations against PostgreSQL, including relevant constraints and rollback/recovery expectations.

No SQL migration files should be created until the schema milestone is approved.

## Environment configuration

The current `Backend/src/main/resources/application.properties` only sets `spring.application.name`. It has no datasource configuration. When database support is implemented, credentials and connection details should be injected through environment variables or a local, ignored configuration file—not committed into source control. Candidate Spring Boot settings are:

| Setting | Purpose |
| --- | --- |
| `SPRING_DATASOURCE_URL` | JDBC URL for local or hosted PostgreSQL. |
| `SPRING_DATASOURCE_USERNAME` | Database user. |
| `SPRING_DATASOURCE_PASSWORD` | Database password. |

The application must map these values explicitly through Spring configuration or its standard environment property binding. The names above are a future configuration convention, not currently consumed variables. Use the database provider's current connection guidance for TLS and network access; do not put real credentials in docs, commits, screenshots, or frontend variables.

## Why Redis is separate

Redis is not the primary store. PostgreSQL must remain authoritative for persistent progress and evidence. Redis may be considered later for a demonstrated need such as expensive derived-data caching, rate limiting, or short-lived coordination data. Introducing it adds operational and consistency work, so do not add it until measurements or a concrete requirement justify it. Cache loss must not erase canonical game progress.
