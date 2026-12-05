# observability

Logs and metrics of every Compose service on the host of [gaile.ee](https://gaile.ee) in one Grafana:
[CV](https://github.com/GaileAlex/cv), [Whisper](https://github.com/GaileAlex/Whisper-Speech-to-Text),
[Estonian TTS](https://github.com/GaileAlex/Estonian-Text-to-Speech),
[Kokoro](https://github.com/GaileAlex/Kokoro-FastAPI), Ollama.
All parts are free and self-hosted; nothing is sent outside, only Grafana is published and only on 127.0.0.1.

| Part | Version | What it does |
|---|---|---|
| Grafana | 13.2 | dashboards, alerts by e-mail |
| Loki | 3.7 | logs, kept 180 days |
| Alloy | 1.20 | reads the logs of the containers through the Docker API |
| Prometheus | 3.15 | metrics, kept 180 days |
| cAdvisor | 0.60 | CPU and memory of the containers |
| nvidia_gpu_exporter | 1.15 | load, memory, temperature of the GPU (nvidia-smi) |
| blackbox exporter | 0.28 | is Kokoro / the Whisper service / Ollama / the site / the way out to the Internet answering |

## Start

The containers join the external network `kokoro-net` of the other projects.

```bash
cp .env.example .env    # Grafana admin password, Gmail account for the alerts (SPRING_MAIL_* of CV/.env)
docker compose up -d
```

Alloy also reads the error log of nginx for Windows in front of cv-ui (`etc/windows-proxy` of CV), a folder of the
host: `C:/nginx/logs`, or `WINDOWS_NGINX_LOGS` in `.env`.

- **Grafana**: http://127.0.0.1:3000 (user `admin`) - dashboards "обзор", "логи", "JVM", "медленные запросы" in
  the folder gaile.ee (Dashboards → gaile.ee; "Library panels" stays empty: the panels are generated, not shared)
- **Prometheus**: http://127.0.0.1:9090/targets - what is scraped and whether it answers
- **Alloy**: http://127.0.0.1:12345 - the pipelines of the logs

## What is collected

- **Which containers**: only the services of the Compose projects, started by `docker compose up` (the label
  `com.docker.compose.oneoff=False`). The throwaway containers of the checks and the experiments are not collected,
  neither their logs nor their CPU and memory: a plain `docker run` (`cv-*-check`, `cv-*-stand`, the random names
  like `brave_diffie`; also of an image built by Compose, which passes its project and service labels on), a
  `docker compose run` (one-off: `whisper-test`, `whisper-bench`), the containers of Testcontainers. Kept, they
  filled the list of the containers over a long range with hundreds of names and fired the alert on the errors in
  the logs. A new service is collected once it is in a `docker-compose.yml`. What was collected before 2026-11-20
  was deleted (see [Deleting stored data](#deleting-stored-data))
- **Logs** (`alloy/config.alloy`): every such container, with the labels `container`, `project`, `service`, `stream`,
  `level` (error / warn / info), and the error log of nginx for Windows as `container="windows-nginx"`. The level is
  parsed from the Spring Boot, nginx, Python, Go (logfmt), RabbitMQ and PostgreSQL formats; a Java stack trace and
  a multi-line SQL statement stay one entry. Debug lines, static files served by nginx, the probes and other noise
  are dropped. The Spring applications write `[traceId-spanId]` into every line of a request: cv-app passes the
  traceId to Whisper and the Estonian TTS, so one traceId finds the request in all of them. Examples in Loki:
  - `{container="cv-app"} | logger="access-accounting-log"` - sign-ins (and wrong passwords), registrations,
    password resets, articles and comments
  - `{container="cv-app"} | logger="client-error-log"` - errors of the scripts in the browsers of the visitors
  - `{container=~".+"} | trace_id="..."` - every line of one request (the dashboard "логи" has a field for it)
  - `{container="cv-ui"} | rt > 2` - requests to the site slower than 2 s
  - `{container="cv-postgres"} | duration_ms > 1000` - SQL statements slower than 1 s (PostgreSQL logs those over
    500 ms, see docker-compose.yml of CV)
  - `{level="error", container!~"obs-.*"}` - the errors of the applications
- **Metrics** (`prometheus/prometheus.yml`): the Spring applications (cv-app, cv-whisper-app, cv-imagegen-app)
  expose `/actuator/prometheus` on the management port 8081, not published: HTTP requests with histograms,
  the calls of Ollama / Whisper / TTS made by cv-app (`http_client_requests` by host), JVM, Hikari, `@Scheduled`
  tasks. RabbitMQ of the Estonian TTS has its own plugin. Kokoro, the Whisper service and Ollama have no metrics
  of their own: the blackbox exporter checks that they answer, their load is seen from cv-app and cAdvisor.
  The blackbox exporter also opens https://gaile.ee the way a visitor does (the router, nginx for Windows, cv-ui)
  and reads the date the certificate expires. Every 15 s it connects to 1.1.1.1 and ollama.com (job
  probe-internet): when the site probe fails, these tell the broken uplink from the broken path back through
  the router. The start and the end of a proxy check are marked on those graphs (its connections go out too).
- **Alerts** (`grafana/provisioning/alerting`): a service or the site does not answer, 5xx responses, many errors in
  the logs, a container restarting, the certificate expires in less than 14 days, password
  guessing (more than 20 wrong passwords in 15 minutes), requests refused by the limits of CV (more than 20 to one
  address in 15 minutes: 429 in the access log of cv-ui; the connections cut by the limit of nginx for Windows are
  not counted, they come from mass scanners; the e-mail names the address; see "Request limits" in the README of CV), errors in the browsers of the visitors, no backup of the database for a day. Grafana reads
  these files only at start: `docker compose restart grafana` after a change.

## Dashboards

`grafana/dashboards/*.json` are generated by `scripts/gen-dashboards.js`: change the script, then

```bash
node scripts/gen-dashboards.js
```

Grafana picks the files up within 30 s. A dashboard changed in the UI cannot be saved over the provisioned one:
move the change into the script.

"медленные запросы" gathers what tells where a request loses its time: p95 of every application, the slowest
endpoints (p95 and maximum), requests to the site slower than 2 s, the calls cv-app waits for (LLM, Whisper, TTS),
the `@Scheduled` tasks, the Hikari pool, slow SQL, GPU, CPU and GC.

The stars and the bookmarks of the menu are preferences of the user `admin` (the volume `grafana-data`), not
provisioned. A dashboard can be bookmarked only while it is starred, and by the URL the menu gives it: the menu
drops the Cyrillic of the slug (`/d/gaile-slow/gaileee-`, not the `url` of `/api/search`), so a bookmark set through
`PATCH /api/user/preferences` with another URL is silently not shown.

## Deleting stored data

Both keep 180 days; to drop the data of some containers before that (as was done on 2026-11-20 for
the throwaway ones), with a selector of the containers, e.g. `{container=~".+", container!~"cv-app|cv-ui|..."}`:

- **Loki**: `POST /loki/api/v1/delete?query=<selector>&start=<unix>&end=<unix>` (from inside the network, e.g.
  `docker exec obs-grafana wget -qO- --post-data= "http://obs-loki:3100/loki/api/v1/delete?..."`). The compactor
  carries it out only 24 h later (the time to cancel it): to have it in minutes, start Loki for that while with
  `-compactor.delete-request-cancel-period=1m -compactor.compaction-interval=1m` added to its `command` (an
  override file, `docker compose -f docker-compose.yml -f <override> up -d loki`), wait for `"status":"processed"`
  in `GET /loki/api/v1/delete`, then `docker compose up -d loki`. The names of the deleted streams stay in the
  label index until the retention drops its tables: a list of label values without a stream selector still shows
  them, so the variable "Контейнер" asks `label_values({container=~".+"},container)`
- **Prometheus**: the admin API, off by default: the same way, `--web.enable-admin-api` in an override, then
  `POST /api/v1/admin/tsdb/delete_series?match[]={job="cadvisor",name=~".+",name!~"..."}` and
  `POST /api/v1/admin/tsdb/clean_tombstones`, then `docker compose up -d prometheus`. `name=~".+"` keeps `up` and
  the other series of the scrape itself, which have no `name`

## Versions

Every image is pinned to an exact tag in `docker-compose.yml`, never `latest`: an update is a commit. To move one,
change its tag there and in the table above, then (e.g. Grafana)

```bash
docker compose pull grafana && docker compose up -d grafana
```

Grafana publishes a security fix for all its supported lines on the same day (13.2.x, 13.1.x...): take the patch of
the line in use. `scripts/gen-dashboards.js` needs only Node, no npm packages.

Dependabot alerts and security updates are on for the repository, as for CV, but GitHub reads package manifests
only: it does not look into Docker images, so the alerts stay empty here. New releases are checked by hand.
