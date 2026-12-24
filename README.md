# MailDesk

MailDesk tracks a shared team inbox. Every thread gets a status (New, Assigned, Replied, Waiting on them, Done) and an owner, so a club inbox stops losing mail and stops answering the same person twice. Every change is written to an activity log, and an AI layer classifies each thread, rates urgency from 1 to 5 and pulls out deadlines and asks like "send the report by Friday".

Stack: Spring Boot 3.5, Java 17, Maven, Postgres 16, Flyway for migrations, H2 in PostgreSQL mode for tests. Root package `dev.lazybrain.maildesk`.

This repo is the shape of the project, not the implementation. Folders and config only, no classes, no migrations, no logic. The Maven build (`pom.xml`) arrives with the first code commit.

## Folders

```
src/main/java/dev/lazybrain/maildesk/
  domain/   entities and enums: mailbox, message, thread, status, owner, activity log
  ingest/   the write path: incoming event, the idempotency claim, the applier, thread state
  sync/     mail provider interface, simulator, Gmail provider, sync cursor, repair scheduler
  ai/       classifier interface, offline stub, hosted model, async classification service
  api/      REST controllers and DTOs for dashboard, threads, sync status, push endpoint
src/main/resources/
  application.yml        datasource and JPA settings, read from env vars
  db/migration/          Flyway migrations, V1 first
src/test/java/dev/lazybrain/maildesk/   integration and unit tests
docs/     Gmail Pub/Sub setup notes and the measurement plan
scripts/  the demo script that drives 100 emails through ingestion
```

Root files: `.env.example` (variable names only), `docker-compose.yml` (Postgres 16), `.gitignore`.

## How it runs, once the code exists

```
cp .env.example .env      # fill it in, .env is ignored
docker compose up -d      # Postgres 16
mvn spring-boot:run       # app on localhost:8080
mvn test                  # H2 in PostgreSQL mode
```

## Build order

1. Schema and ingestion. Flyway V1 for mailboxes, messages, threads, statuses, owners, the activity log and the processed event table, then the write path end to end against real Postgres with the simulator standing in for Gmail.
2. Dashboard API. Unreplied for 2+ days, assigned to me, thread detail, sync status, and the activity log on each thread.
3. Gmail. OAuth for the shared inbox, `users.watch()` and its renewal, history fetch from the cursor, and verification of the push request.
4. Frontend. A minimal dashboard on the existing API, and real team sign-in in place of the header.

## Design rules the structure is built around

Dedupe on the message, not the event. One monotonic sync cursor per mailbox. Thread state is derived from stored messages every time, never incremented per event. Human-set fields (owner, Waiting on them, Done) stay separate from derived ones. Classification runs after commit, behind an interface, so a model failure cannot stop an email landing.
