# Janzeer node monitoring: Prometheus + Grafana

One command brings up a Janzeer node with Prometheus scraping its metrics
endpoint and Grafana showing the `contrib/grafana/janzeer-node.json`
dashboard — the datasource and the dashboard are provisioned, so there is
nothing to click after `up`. A **watch-only** node is enough: no
registration and no coins are needed.

```bash
docker compose -f contrib/monitoring/docker-compose.yml up -d
```

## Where is the dashboard

Open <http://localhost:3000> and log in with `admin` / `admin` (change the
password after the first login; it is set through
`GF_SECURITY_ADMIN_PASSWORD` in the compose file). The dashboard is under
**Dashboards → Janzeer → Janzeer Node - Validator**.

The node takes a while to sync before the chain panels show data; the
process panels (memory, CPU, uptime) start populating after the first
scrape (about 30 seconds after `up`).

## How the metrics endpoint gets enabled

The image's launcher (`start.sh`) starts the node with
`--management.endpoints.web.exposure.include=health`, so the container
exposes only `/actuator/health` by default. Because that flag is a
command-line argument, it overrides environment variables — setting
`MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE` alone has no effect here.

The supported way is the compose `command:` on the `janzeer` service,
which the launcher appends after the baked flag (`start.sh` ends with
`"$@"`). Spring takes the last value, so the effective setting becomes
`health,prometheus` and the node serves
`/actuator/prometheus` on its REST port.

Keep the actuator inside the compose network: the `janzeer` service
publishes no host ports here, and Prometheus scrapes
`http://janzeer:7019/actuator/prometheus` over the network. The metrics
reveal process and chain internals, so do not expose port 7019 to the
internet.

## Stopping

```bash
docker compose -f contrib/monitoring/docker-compose.yml down
```

`down` stops and removes the containers but keeps the named volumes, so
the ledger and the dashboards survive a restart. Add `-v` to also delete
the volumes (wipes the ledger — you would have to resync from scratch).

## Disk usage

Three named volumes: `janzeer-data` (ledger + node identity),
`prometheus-data` (metrics) and `grafana-data` (Grafana database).

- **Node ledger** (`janzeer-data`): the dominant consumer, grows with the
  chain — budget ~20 GB over the long run (see the node operator guide).
- **Prometheus** (`prometheus-data`): retention is capped at 15 days in
  the compose file; at a 30-second scrape interval this stays in the low
  hundreds of MB.
- **Grafana** (`grafana-data`): small — roughly 1–2 GB including plugins.

After the first day of operation expect roughly the ledger size plus
~50–100 MB for Prometheus and Grafana combined. Raise
`--storage.tsdb.retention.time` in the compose file if you want metrics
kept longer.

## Alerts

`contrib/grafana/README.md` shows an example Prometheus rule group
(stopped height, out of sync, no peers). Copy those rules into a file and
add `rule_files:` to this stack's `prometheus.yml` to load them.
