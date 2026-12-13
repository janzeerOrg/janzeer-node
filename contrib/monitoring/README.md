# Janzeer node monitoring: the node, Prometheus and the Grafana dashboard

One command brings up a **watch-only** Janzeer node, Prometheus scraping it, and
Grafana with [the existing dashboard](../grafana/janzeer-node.json) already
provisioned — datasource included, nothing to import after `up`. A watch-only
node is enough: no registration, no coins, no inbound port.

## Quick start

Requirements: Docker Engine with Compose v2, about 1 GB of free RAM, 20 GB of
disk and an NTP-synchronised clock. The node needs an outbound internet
connection only.

```bash
cd contrib/monitoring
docker compose up -d
```

(or from the repository root: `docker compose -f contrib/monitoring/docker-compose.yml up -d`)

The first start pulls three images and the node begins syncing the chain (a
fresh node walks the whole history, so give it time). Open
**<http://localhost:3000>** for the dashboard; the Janzeer dashboard is the home
page. The direct link is <http://localhost:3000/d/janzeer-node>.

| Service | Image | Role | Published to the host | Volume |
|---|---|---|---|---|
| `janzeer` | `ghcr.io/janzeerorg/janzeer-node:latest` | watch-only node; serves REST/API and the actuator | nothing (by design) | `janzeer-data` — ledger + node identity |
| `prometheus` | `prom/prometheus:v3.1.0` | scrapes the node every 30 s, keeps 15 days | nothing | `prometheus-data` |
| `grafana` | `grafana/grafana:11.5.1` | dashboard UI, datasource and dashboard provisioned | `127.0.0.1:3000` | `grafana-data` |

## How the metrics endpoint gets enabled (container)

The image's launcher, `/opt/janzeer/start.sh`, starts the node with
`--management.endpoints.web.exposure.include=health`, so the container exposes
only the health endpoint by default. `/actuator/prometheus` returns 404 until it
is added to that list.

**An environment variable alone does not work here.** `management.endpoints.web.exposure.include`
is already set as a command-line argument, and Spring Boot gives command-line
arguments precedence over OS environment variables, so setting
`MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=health,prometheus` is silently
overridden by the baked flag.

**The supported way is to append the flag to the launcher.** The published
image's config declares `ENTRYPOINT ["/opt/janzeer/start.sh"]` and no `CMD`, so
arguments given to the container are appended to the launcher and can never
replace it. `start.sh` passes the arguments it receives through to the node
(`"$@"`), and the bundle README documents appending `--key=value` options to the
launcher. Compose does exactly that on the `janzeer` service:

```yaml
command: ["--management.endpoints.web.exposure.include=health,prometheus"]
```

The effective command line then carries the flag twice. Spring Boot combines the
repeated values into `health,health,prometheus`, and because the actuator's
exposure list is a set, the node serves both `/actuator/health` and
`/actuator/prometheus`. Verified against the published image: a node started
with the appended flag answers `/actuator/prometheus` with metrics where the
unmodified launcher returns 404. The metrics are then at
`http://janzeer:7019/actuator/prometheus` **inside the compose network**, and
[`prometheus.yml`](prometheus.yml) scrapes that URL every 30 seconds. Nothing is
published to the host: the actuator reveals process and chain internals, so keep
it on the compose network (the node guide says the same: behind a firewall or a
reverse proxy).

This is the container equivalent of the bundle instructions in
[`contrib/grafana/README.md`](../grafana/README.md#1-expose-the-prometheus-endpoint-on-the-node),
where you would edit `start.sh` by hand. In this stack no file in the image is
touched — the compose `command:` is the supported override.

## The dashboard

- `contrib/grafana/janzeer-node.json` is mounted read-only into Grafana and
  loaded by the file provider in
  [`provisioning/dashboards/dashboards.yml`](provisioning/dashboards/dashboards.yml).
  The file in the repository is the source of truth; edit it there and Grafana
  reloads it.
- The Prometheus datasource is provisioned by
  [`provisioning/datasources/prometheus.yml`](provisioning/datasources/prometheus.yml)
  as `name: prometheus`, `uid: prometheus`, default, `http://prometheus:9090`.
  The dashboard's `$datasource` variable resolves to it, and the `job` /
  `instance` variables select the node. No click is needed on first load.
- Viewing needs no login: the port is bound to loopback and anonymous users get
  the Viewer role. To **edit** dashboards, sign in as `admin` / `admin` (change
  the password). To require a login even for viewing, set
  `GF_AUTH_ANONYMOUS_ENABLED: "false"` in `docker-compose.yml` and run
  `docker compose up -d` again.
- Process/JVM panels fill in after the first scrape (about 30 seconds); chain
  panels show the node's height and sync state as soon as the node exposes
  metrics, and catch up as the node syncs.

## Check that everything works

```bash
docker compose ps
docker compose exec janzeer curl -fsS http://localhost:7019/api/v1/info       # "syncStatus":"SYNCHRONIZED" when caught up
docker compose exec janzeer curl -fsS http://localhost:7019/actuator/prometheus | head
docker compose exec prometheus promtool query instant http://localhost:9090 'up{job="janzeer-node"}'  # => 1 when the target is up
curl -fsS http://localhost:3000/api/health                                     # Grafana: {"database":"ok",...}
curl -fsS -u admin:admin 'http://localhost:3000/api/search?query=Janzeer'      # the provisioned dashboard
```

If the Prometheus target is down, check `docker compose logs janzeer` and
`docker compose logs prometheus`; if `/actuator/prometheus` is 404, the
`command:` override is missing.

## Stopping

```bash
docker compose down
```

This stops and removes the containers but keeps the three named volumes, so the
ledger, the metrics and the Grafana database survive. `docker compose down -v`
also deletes the volumes — that wipes the ledger **and the node identity**
(`config.json`); the node would resync from scratch.

## Disk usage after a day

Three named volumes hold everything. The figures below are planning estimates,
not guarantees: the ledger follows chain size and the monitoring volumes depend
on cardinality and retention. Measure the real numbers on your machine with
`docker system df -v` (or `docker volume ls`).

- **`janzeer-data`** — the ledger plus the node identity. This is the dominant
  consumer: on the first day the node syncs the whole existing chain, so expect
  the full ledger rather than one day of blocks. The node's requirements budget
  **20 GB of disk** for the ledger (the repository README states the same).
  Afterwards it grows by the chain's daily data — at the network's current
  15-second block interval that is 86,400 / 15 = 5,760 blocks per day.
- **`prometheus-data`** — the TSDB. A 30-second scrape kept for 15 days
  (`--storage.tsdb.retention.time=15d`) writes 2 samples per minute per series,
  about 43,000 samples per series over the retention window; compressed at
  roughly 1–2 bytes per sample, this metric set (a few hundred series) stays in
  the tens of MB.
- **`grafana-data`** — a few MB (SQLite database and settings).

So after one day the monitoring pair (Prometheus + Grafana) typically stays
under 0.5 GB; the ledger is the part worth watching.

## Upgrades and backups

- Upgrade: `docker compose pull` (or edit the pinned tags) and
  `docker compose up -d`. The volumes are kept.
- Back up `janzeer-data`: it contains `config.json`, the node identity (the
  validator signing key once registered). Never run two containers on the same
  volume.
- `restart: unless-stopped` brings the stack back after a reboot.

## Alerts

[`contrib/grafana/README.md`](../grafana/README.md) has an example Prometheus
rule group (height stalled, out of sync, no peers). Save it next to
`prometheus.yml`, add `rule_files:` pointing at it, and mount it in the
`prometheus` service like `prometheus.yml`.

## Security

Only Grafana is published, and only on `127.0.0.1:3000`. The node's REST API,
the actuator and Prometheus stay on the compose network; the metrics and the API
reveal process and chain internals, so do not publish port 7019 or 9090 to the
internet. The Grafana admin password in this file is a local default — change
it before exposing the dashboard to anything but loopback.

## Files

| File | Purpose |
|---|---|
| `docker-compose.yml` | the three services and three named volumes |
| `prometheus.yml` | scrape job for `janzeer:7019/actuator/prometheus` |
| `provisioning/datasources/prometheus.yml` | Grafana datasource (`uid: prometheus`, default) |
| `provisioning/dashboards/dashboards.yml` | Grafana file provider for the dashboard JSON |
| `../grafana/janzeer-node.json` | the dashboard itself (existing, unchanged) |
