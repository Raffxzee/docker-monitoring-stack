# Dockerized Infrastructure & Service Monitoring Stack

This project demonstrates the implementation of centralized container management and real-time service uptime monitoring on a resource-constrained Linux Virtual Machine (1 vCPU, 4GB RAM).

## System Architecture

```text
[ User / Admin ]
         │
         ▼ (HTTPS / Secure Tunnel)
[ Cloudflare Tunnel (cloudflared) ]
         │
         ▼ (Localhost / Internal Bridge)
┌────────────────────────────────────────────────────────┐
│              Linux Virtual Machine (Docker)            │
│                                                        │
│  ┌──────────────────┐        ┌──────────────────────┐  │
│  │     Portainer    │◄──────►│     Uptime Kuma      │  │
│  │  (Port 9000)     │        │     (Port 3002)      │  │
│  └────────┬─────────┘        └──────────┬───────────┘  │
│           │ Manages                     │ Monitors     │
│           ▼                             ▼              │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Deployed Applications               │  │
│  │  • Testing App (Port 8081)                       │  │
│  │  • Aureve Storefront (Port 8082)                 │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

## Tech Stack
* **Virtualization / Host:** Proxmox VE
* **Containerization:** Docker & Docker Compose
* **Container Management:** Portainer CE
* **Monitoring & Status Page:** Uptime Kuma
* **Secure Remote Access:** Cloudflare Tunnel (`cloudflared`)

## Key Features
1. **Resource-Efficient Deployment:** Runs the monitoring stack alongside multiple web applications simultaneously on a 1 vCPU / 4GB RAM VM.
2. **Centralized Container Management:** Tracks container healthchecks, logs, and network usage through the Portainer web UI.
3. **Real-Time Uptime Monitoring:** Periodically checks service availability (`HTTP 200 OK`) over the internal Docker bridge network.
4. **Public Status Page:** Provides a clean, public-facing status page displaying real-time operational status (*All Systems Operational*).
5. **Zero-Trust External Access:** Utilizes Cloudflare Quick Tunnel for secure HTTPS external testing without exposing public firewall ports.

## Getting Started

1. **Clone this repository:**
   ```bash
   git clone https://github.com/Raffxzee/docker-monitoring-stack.git
   cd docker-monitoring-stack
   ```

2. **Start the stack using Docker Compose:**
   ```bash
   docker compose up -d
   ```

3. **Access the services:**
   * **Portainer:** `http://<SERVER-IP>:9000`
   * **Uptime Kuma:** `http://<SERVER-IP>:3002`

## Visual Documentation

### 1. Portainer Container List
![Portainer Containers](./screenshots/portainer-containers.png)
*Centralized management of all active containers (`running` and `healthy`) in a single dashboard.*

### 2. Uptime Kuma Monitoring Dashboard
![Uptime Kuma Dashboard](./screenshots/uptime-kuma-dashboard.png)
*Real-time service monitoring list showing 100% uptime.*

### 3. Uptime Kuma Status Page
![Status Page](./screenshots/Uptime-kuma-status.png)
*Public operational status page (`All Systems Operational`) for all deployed services.*