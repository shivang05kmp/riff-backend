# Devlog

One entry per study day, newest first. Keep each entry short; it is a record for future you, not an essay.

Template:

```
## YYYY-MM-DD: <plan item>
**Did:** what you built or set up
**Learned:** 2–3 things that are new to you
**Stuck on:** what went wrong and how you fixed it
**SDE-2 question:** your answer (Day items only)
**Next:** the first thing to do next session
```

---

## 2026-12-13: Prep 3 — Docker fundamentals

**Did:** built `docker-compose.yaml` with Postgres 18 and Adminer, a named volume (`riff_pgdata`) and a `pg_isready` healthcheck. Both ports are published on `127.0.0.1` only (5432 for Postgres, 8081 for Adminer). Secrets live in `.env` (git-ignored), with `.env.example` committed. Installed `psql` with `brew install libpq`, created an `artist` table with 3 rows, and checked it in Adminer. Ran `docker compose down` then `up -d`: the db log said `Skipping initialization` and the same 3 artists came back. My Q&A is in `docs/notes/prep-3-docker.md`.
**Learned:**
- Why the data survived: deleting a container also deletes its container layer, so anything written only there is gone (the `pg-temp` test proved it). Postgres writes to the named volume `riff_pgdata` instead. `docker compose down` removes the containers and the network but keeps named volumes, so the new `db` container mounted the same volume and found the database. Only `down -v` deletes the volume, and the data with it.
- `ports: "127.0.0.1:5432:5432"` = Mac IP : Mac port : container port. Adminer goes on Mac 8081 because Spring Boot needs Mac 8080 from Day 2.
- Inside the Compose network every container has its own `localhost`, so Adminer reaches Postgres by service name (`db:5432`) through Docker's DNS. My Mac is outside that network and uses the published port, `localhost:5432`.
**Stuck on:** `docker compose config` failed with `volumes must be a mapping`. I had written `pgdata` without the colon under `volumes:`. `pgdata:` with nothing below it is a key with an empty value, which means a volume with default settings.
**Next:** Prep 4. First tick Prep 3 in the Progress tracker.

## 2026-12-07: Prep 2 — Networking

**Did:** served a test page with `python3 -m http.server`, then read the full exchange with `curl -v`. Sent a hand-typed `GET / HTTP/1.1` through `nc` and got `HTTP/1.0 200 OK` back. Compared a server bound to all addresses with one bound to `127.0.0.1`, saw NAT with private vs public IP, and traced `open.spotify.com` with `dig`. Raw outputs are in `docs/notes/prep-2-networking.md`.
**Learned:**
- HTTP is plain text over TCP: request line, headers, an empty line. `>` in `curl -v` is what I sent, `<` is the reply, `*` is curl's notes.
- Bind address decides who can connect. Via my Wi-Fi IP, `*:8000` gave `200` but `127.0.0.1:8001` gave `000` (connection refused). That's why the emulator (`10.0.2.2`) can reach a dev server a real phone can't.
- `open.spotify.com` is a CNAME to Fastly's CDN with 4 `A` records. The TTL is 300 s at Spotify's name server, and Google's cached copy counts it down.
**Stuck on:** `dig +trace spotify.com` stopped after one line on my network. I walked the tree by hand with `dig +norecurse @<server>`: root → `.com` servers → Spotify's `nsone.net` servers → the CNAME.
**Next:** Prep 3. First tick Prep 2 in the Progress tracker.

## 2026-11-24: Prep 1 — Terminal and Git

**Did:** made an SSH key for GitHub (ed25519, in `~/.ssh/id_ed25519`). Installed `gh` and `jq` with Homebrew, then logged in with `gh auth login` over SSH. Started the `docs/git-workflow` branch with `docs/git-workflow.md` and a PR template (`.github/pull_request_template.md`).
**Learned:**
- PATH: when I type `java`, zsh runs the first `java` it finds in the folders listed in PATH. `export X=1` only lasts for that terminal tab; `~/.zshrc` makes it stick.
- SSH key pair: the private key stays on my Mac, the public key (`.pub`) goes to GitHub. Like app signing: the keystore stays secret, only the certificate is shared. ed25519 is GitHub's recommended key type (shorter and faster than RSA).
- A PR template pre-fills every PR description, so each PR answers What / Why / How I tested.
**Stuck on:** `ssh-add ~/.ssh/id_ed25519` said "No such file". I had made an RSA key (`id_rsa`) instead, so the ed25519 file never existed. Fixed it by running `ssh-keygen -t ed25519` and pressing Enter at the file prompt. Then `gh` was "command not found", because I'd skipped it in Setup. Fixed it with `brew install gh jq`.
**Next:** finish Prep 1. Find and kill whatever holds port 8080 with `lsof` + `kill`, protect `main` with a ruleset, then open, squash-merge and pull my first PR.

## 2026-11-23: Setup (restart)

**Did:** installed Homebrew and Homebrew's bash 5.3. Installed SDKMAN and Temurin JDK 25.0.5.1 (checked with `java -version` and `sdk current java`).
**Learned:**
- JDK: Its a toolbar which u need to run/build java or kotlin code. Compiler (javac) - converts source code to byte code. JVM - the runtime that executes the source code. Has standard libaries like java.util, java.time etc. SpringBoot runs on it the same way Android App runs on ART
- SDKMAN: a version manager for JDKs (also Gradle, Kotlin, Maven). It installs versions side by side and points `java` on my PATH at the current one, so each project can use the Java it needs without uninstalling anything (`sdk use` = this terminal, `sdk default` = every terminal). Like Android Studio's SDK Manager keeping several API levels.
- Why the installer failed: bash in an old shell still meant macOS's /bin/bash. A new tab, or the full path /opt/homebrew/bin/bash, gets the new one.
- **Stuck on:** the SDKMAN installer failed because `curl … | bash` ran macOS's built-in bash 3.2, and SDKMAN needs bash 4 or newer. Fixed it by piping the installer to Homebrew's bash: `| /opt/homebrew/bin/bash`.
**Next:** Setup step 3: check Docker Desktop has 8 GB, Bruno and k6 run. Then step 5 (Ollama: `/api/embed` prints 768) and step 6 (Docker hands-on).

## 2026-11-05: Setup

**Did:** installed JDK 25 (Temurin via SDKMAN), IntelliJ IDEA, Docker Desktop (8 GB memory), Bruno, k6 and Ollama with `qwen2.5:3b` and `nomic-embed-text`. Split Riff into two repos, `riff-backend` and `riff-android`.
**Next:** Prep 1.
