# Plex Monitoring Stack (Grafana + Prometheus)

Docker Compose monitoring stack for TrueNAS SCALE (24.10+ native Docker) to track host/container CPU, RAM, Intel QuickSync/Arc GPU utilization, and Plex stream/transcode metrics.

![Plex Server Resources Dashboard](screenshot.png)

## Stack Components

- **Grafana** (`grafana/grafana:latest`): Visualization UI on port `3000`, auto-provisioned with Prometheus and the `Plex Server Resources (CPU, RAM, Intel GPU)` dashboard.
- **Prometheus** (`prom/prometheus:latest`): Time-series database on port `9090` (30-day retention).
- **Node Exporter** (`prom/node-exporter:latest`): Host CPU and RAM metrics.
- **cAdvisor** (`gcr.io/cadvisor/cadvisor:v0.49.1`): Per-container CPU and RAM metrics (filtered for `*plex*` containers in the dashboard).
- **Intel GPU Exporter** (`ghcr.io/onedr0p/intel-gpu-exporter:rolling`): Wraps `intel_gpu_top` via `/dev/dri` to expose VDBOX (Video), VEBOX (Video Enhance), Render 3D, Blitter, clock frequency, and GPU/package power.
- **Plex Exporter** (`ghcr.io/cplieger/plex-exporter:latest`): Polls Plex every 5 seconds for active streams, direct play vs. transcode, bandwidth, and library stats.

## Setup on TrueNAS SCALE

TrueNAS SCALE's **Install via YAML** editor does not parse `.env` files or `./` relative paths, so `docker-compose.yml` uses inline environment variables and absolute `/mnt/...` dataset paths.

1. Copy the `prometheus/` and `grafana/` folders (plus empty `data/prometheus` and `data/grafana` directories) to a TrueNAS dataset (for example, `/mnt/tank/appdata/monitoring`).
2. Set dataset ownership for the Prometheus (`65534`) and Grafana (`472`) containers in the TrueNAS Shell:
   ```bash
   sudo chown -R 65534:65534 /mnt/tank/appdata/monitoring/data/prometheus
   sudo chown -R 472:472 /mnt/tank/appdata/monitoring/data/grafana
   ```
3. In `docker-compose.yml`:
   - Replace `/mnt/tank/appdata/monitoring` with your dataset path if different.
   - Set `GF_SECURITY_ADMIN_PASSWORD`, `PLEX_URL`, and `PLEX_TOKEN` inline.
     - To find your token in Plex Web: open any media item > **...** > **Get Info** > **View XML**, and copy the `X-Plex-Token` value from the URL.
4. In TrueNAS SCALE, go to **Apps > Discover Apps > Custom App > Install via YAML**, paste the contents of `docker-compose.yml`, and deploy.
5. Open Grafana at `http://<TRUENAS_IP>:3000` and open **Dashboards > Plex Monitoring > Plex Server Resources (CPU, RAM, Intel GPU)**.

## Adding Plex Stream & Transcode Dashboards

`cplieger/plex-exporter` includes a pre-built Grafana dashboard for active streams, transcode types (hardware vs. CPU), bandwidth, and library sizes in its repository:
- [cplieger/plex-exporter](https://github.com/cplieger/plex-exporter)

Import its dashboard JSON via **Dashboards > New > Import** in Grafana and select your `Prometheus` datasource.

## Monitoring Additional Plex Servers

1. On the secondary Plex server, set that server's `PLEX_URL` and `PLEX_TOKEN` inline in `docker-compose.remote-node.yml` and deploy it (`docker compose -f docker-compose.remote-node.yml up -d`).
2. In `prometheus/prometheus.yml` on your TrueNAS host, uncomment the secondary server targets under `node-exporter`, `cadvisor`, `intel-gpu`, and `plex`, and set the `server` label (for example, `dvr-plex`).
3. Reload Prometheus (`curl -X POST http://<TRUENAS_IP>:9090/-/reload` or restart the `prometheus` container). The `$server` dropdown in Grafana will automatically pick up the new server.
