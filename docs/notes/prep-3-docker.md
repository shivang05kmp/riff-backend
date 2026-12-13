# Prep 3 — Docker fundamentals

Questions I had while writing `docker-compose.yaml`, and the answers.

## Does every project have only one compose file?

Usually yes: one compose file at the repo root lists all the infrastructure the project needs locally. It's a convention, not a rule:

- `compose.override.yaml` next to it is merged in automatically (handy for personal tweaks).
- `docker compose -f a.yaml -f b.yaml up` combines several files.
- `profiles:` marks services that only start when asked for.

Riff will have other YAML files too (Spring Boot's `application.yaml`, GitHub Actions workflows), but they do different jobs. Only the compose file is about Docker.

## What is a service?

A service is one piece of software Compose runs for me: one image plus its settings (ports, volumes, environment variables). All of a project's services go in that one file, under `services:`.

- Today: `db` (Postgres) and `adminer` (a database viewer).
- Later: Redis (cache), Kafka (message queue), MinIO (file storage for audio), Grafana (dashboards), and Riff's own backend.

A service can also run several identical containers if I scale it.
Android parallel: each service is like a separate app process, and `docker compose up` launches them all together on one private network.

## What is Adminer?

A small web app for looking inside a database: log in from the browser, browse tables, see rows, run SQL. It's the same job as Android Studio's Database Inspector for Room.
Riff doesn't need it to run. `psql` or IntelliJ's Database tool do the same job. It's in the stack for two reasons: a visual view of the data, and a live demo of container-to-container networking (below).

## What does `"127.0.0.1:5432:5432"` mean?

**Mac address : Mac port : container port.** A container is like a small separate machine with its own ports, so Docker needs both sides:

```
my Mac 127.0.0.1:5432   ──forwards to──►   db container's port 5432 (Postgres)
```

- **5432** is Postgres's standard port, the way 80 is HTTP's and 443 is HTTPS's.
- **Why it's written twice:** the first one is the door on my Mac, the second is the door inside the container. They match by convention but don't have to. If my Mac's 5432 is taken, `"127.0.0.1:5433:5432"` means Mac 5433 → Postgres 5432, and I'd connect with `localhost:5433`.
- **Why `127.0.0.1`** (Prep 2): only my Mac can reach the port. Without it Docker uses `0.0.0.0`, and anyone on my Wi-Fi could reach the database with `riff_local_pw`.

Android parallel: `adb forward tcp:5432 tcp:5432`, with the laptop's port on one side and the device's port on the other.

## What are 8081 and 8080?

The same pattern: **Mac port 8081 → Adminer's port 8080 inside its container.**

- Adminer listens on 8080 inside its container (the image's default).
- Spring Boot also uses 8080 by default, and from Day 2 Riff's backend runs directly on my Mac, so my Mac's 8080 must stay free.
- So Adminer is published on my Mac's 8081 instead: http://localhost:8081.

Ports only clash on the Mac side. Ten containers can each use 8080 inside, because each one is its own little machine. Two things can't both claim my Mac's 8080.

## Is the healthcheck always needed?

No, it's optional. Docker calls a container "running" as soon as its process starts, but Postgres needs a few seconds to set up before it accepts connections. The healthcheck runs `pg_isready` every 5 seconds to find out when it's really ready.

- `docker compose ps` then shows `(healthy)` instead of just `Up`.
- `depends_on: condition: service_healthy` uses it so a dependent service starts only after Postgres is ready. That condition only works if the healthcheck exists.

For Adminer it barely matters, because Adminer only connects when I log in. It will matter when Riff's backend runs in Compose: started before Postgres or Kafka is ready, it would crash.

## Why does Adminer reach Postgres at `db`, not `localhost`?

**Every container has its own `localhost`.** A container gets its own network stack, including its own loopback address. Inside the Adminer container, `localhost` means the Adminer container itself. Nothing listens on 5432 there, so typing Server `localhost` in Adminer fails with a connection error.

**Compose builds a private network and a phone book for it.** `docker compose up` creates the network `riff_default` and attaches both containers. Each container gets a private IP (like `172.18.0.2`). Docker also runs a small DNS server on that network that knows every service name. So when Adminer asks for `db`, Docker's DNS answers with the Postgres container's IP. That's Prep 2's DNS, but private to this project.

```
              riff_default network (inside Docker Desktop's Linux VM)
   ┌──────────────────────────────────────────────────────────┐
   │   adminer  172.18.0.3            db  172.18.0.2           │
   │   "db:5432" ──── Docker DNS ───►  Postgres on :5432       │
   │       ▲                               ▲                   │
   └───────┼───────────────────────────────┼───────────────────┘
           │ 127.0.0.1:8081 → 8080          │ 127.0.0.1:5432 → 5432
   ┌───────┴───────────────────────────────┴───────────────────┐
   │ my Mac: browser → localhost:8081    psql → localhost:5432  │
   └────────────────────────────────────────────────────────────┘
```

- **Inside the network** (container → container): use the **service name** and the **container port**: `db:5432`. The `ports:` mapping isn't involved. Even if I changed it to `5433:5432`, Adminer would still use `db:5432`.
- **Outside the network** (my Mac → container): my Mac can't resolve `db`. It goes through the published port: `localhost:5432` (the **Mac port**).
- **Why a name, not an IP:** the container's IP can change every time it is re-created. The service name stays the same. It's the same reason apps call `api.example.com`, not a hard-coded IP.

Android parallel: in the emulator, `localhost` is the emulator itself, and it reaches my Mac at the special address `10.0.2.2`. A container reaches my Mac at `host.docker.internal`.
