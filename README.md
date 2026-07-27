# DevOps Monitoring Stack

## Overview
A production grade monitoring stack built with Docker, Prometheus, Grafana and Node Exporter to monitor system metrics in real time.

## Stack
- **Node Exporter** - Collects system metrics (CPU, Memory, Disk, Network)
- **Prometheus** - Scrapes and stores metrics from Node Exporter
- **Grafana** - Visualizes metrics in beautiful dashboards

## Architecture
- Node Exporter (9100) → Prometheus (9090) → Grafana (3001)
## How to Run
```bash
docker compose -f Docker-compode.yml up -d
```

## Access
- Grafana: http://localhost:3001 (admin/admin)
- Prometheus: http://localhost:9090
- Node Exporter: http://localhost:9100

## Features
- Real time CPU, Memory, Disk and Network monitoring
- Beautiful Grafana dashboards
- Automatic container restart
- Persistent Grafana data with Docker volumes