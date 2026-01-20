# MULTINOTES AI - TECHNICAL ARCHITECTURE DOCUMENT

## PART 1: SYSTEM OVERVIEW & INFRASTRUCTURE ARCHITECTURE

**Document Version:** 1.0
**Date:** January 20, 2025
**Classification:** Technical Specification
**Environment:** Self-Hosted VPS (Hostinger)

---

## TABLE OF CONTENTS - PART 1

1. [System Overview](#1-system-overview)
2. [Infrastructure Architecture](#2-infrastructure-architecture)
3. [Server Specifications & Resource Allocation](#3-server-specifications--resource-allocation)
4. [Network Architecture](#4-network-architecture)
5. [Container Orchestration](#5-container-orchestration)
6. [Service Discovery & Load Balancing](#6-service-discovery--load-balancing)

---

## 1. SYSTEM OVERVIEW

### 1.1 High-Level Architecture Diagram

```
                                    MULTINOTES AI - SYSTEM ARCHITECTURE
                                    ===================================

                                         ┌─────────────────────┐
                                         │    CLOUDFLARE CDN   │
                                         │  (SSL/DDoS/Cache)   │
                                         └──────────┬──────────┘
                                                    │
                                                    │ HTTPS (443)
                                                    ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              HOSTINGER VPS (32GB RAM / 16 CORES / 2TB)                  │
│                                                                                          │
│  ┌────────────────────────────────────────────────────────────────────────────────────┐ │
│  │                              NGINX REVERSE PROXY                                    │ │
│  │                    (SSL Termination, Load Balancing, Rate Limiting)                │ │
│  │                              Port 80/443 → Internal Services                        │ │
│  └────────────────────────────────────────────────────────────────────────────────────┘ │
│                     │                    │                    │                          │
│         ┌──────────┴──────────┐         │         ┌─────────┴──────────┐               │
│         ▼                     ▼         ▼         ▼                    ▼               │
│  ┌─────────────┐       ┌─────────────┐  │  ┌─────────────┐      ┌─────────────┐        │
│  │   FRONTEND  │       │   BACKEND   │  │  │  WEBSOCKET  │      │   WORKER    │        │
│  │   Next.js   │       │   Node.js   │  │  │   Server    │      │  Services   │        │
│  │   (SSR/SSG) │       │   Express   │  │  │  Socket.io  │      │  (Bull MQ)  │        │
│  │  Port 3000  │       │  Port 4000  │  │  │  Port 4001  │      │  Port 4002  │        │
│  └─────────────┘       └──────┬──────┘  │  └──────┬──────┘      └──────┬──────┘        │
│         │                     │         │         │                    │               │
│         │              ┌──────┴─────────┴─────────┴────────────────────┘               │
│         │              │                                                                │
│         │              ▼                                                                │
│         │  ┌─────────────────────────────────────────────────────────────────────────┐ │
│         │  │                        PYTHON AI ORCHESTRATION LAYER                     │ │
│         │  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐                │ │
│         │  │  │  Agent        │  │  Solution     │  │  Prompt       │                │ │
│         │  │  │  Orchestrator │  │  Engine       │  │  Optimizer    │                │ │
│         │  │  │  Port 5000    │  │  Port 5001    │  │  Port 5002    │                │ │
│         │  │  └───────────────┘  └───────────────┘  └───────────────┘                │ │
│         │  └─────────────────────────────────────────────────────────────────────────┘ │
│         │                              │                                                │
│         │              ┌───────────────┼───────────────────────────────┐               │
│         │              │               │                               │               │
│         │              ▼               ▼                               ▼               │
│         │  ┌─────────────────┐ ┌─────────────────┐         ┌─────────────────┐        │
│         │  │   PostgreSQL    │ │     Redis       │         │   MinIO/Local   │        │
│         │  │   (Primary DB)  │ │  (Cache/Queue)  │         │  File Storage   │        │
│         │  │   Port 5432     │ │   Port 6379     │         │   Port 9000     │        │
│         │  └─────────────────┘ └─────────────────┘         └─────────────────┘        │
│         │              │               │                               │               │
│         │              └───────────────┴───────────────────────────────┘               │
│         │                              │                                                │
│         │                              ▼                                                │
│         │  ┌─────────────────────────────────────────────────────────────────────────┐ │
│         │  │                        MONITORING & LOGGING                              │ │
│         │  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐            │ │
│         │  │  │ Prometheus│  │  Grafana  │  │   Loki    │  │ Promtail  │            │ │
│         │  │  │ Port 9090 │  │ Port 3001 │  │ Port 3100 │  │           │            │ │
│         │  │  └───────────┘  └───────────┘  └───────────┘  └───────────┘            │ │
│         │  └─────────────────────────────────────────────────────────────────────────┘ │
│         │                                                                               │
└─────────┴───────────────────────────────────────────────────────────────────────────────┘
                                                    │
                                                    │ External API Calls
                                                    ▼
                              ┌─────────────────────────────────────────┐
                              │         EXTERNAL AI PROVIDERS           │
                              │  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
                              │  │ OpenAI  │ │Anthropic│ │ Google  │   │
                              │  │ GPT-4   │ │ Claude  │ │ Gemini  │   │
                              │  └─────────┘ └─────────┘ └─────────┘   │
                              │  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
                              │  │ElevenLabs│ │ Runway │ │  Suno   │   │
                              │  │  Voice  │ │ Video  │ │  Music  │   │
                              │  └─────────┘ └─────────┘ └─────────┘   │
                              └─────────────────────────────────────────┘
```

### 1.2 Architecture Principles

| Principle | Description |
|-----------|-------------|
| **Microservices** | Each component is a separate service with defined boundaries |
| **Containerization** | All services run in Docker containers for consistency |
| **Event-Driven** | Asynchronous communication via Redis queues |
| **Stateless APIs** | Backend services are stateless; state lives in Redis/PostgreSQL |
| **Horizontal Scalability** | Services can be replicated within container limits |
| **Defense in Depth** | Multiple security layers (Cloudflare → Nginx → App) |
| **Observability** | Full logging, metrics, and tracing capabilities |

### 1.3 Technology Stack Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TECHNOLOGY STACK                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FRONTEND                    │  BACKEND                                     │
│  ─────────                   │  ───────                                     │
│  • Next.js 14 (React 18)     │  • Node.js 20 LTS (Express.js)              │
│  • TypeScript 5.x            │  • TypeScript 5.x                            │
│  • Tailwind CSS 3.x          │  • Python 3.11+ (AI Orchestration)          │
│  • Zustand (State Mgmt)      │  • FastAPI (Python Services)                │
│  • TanStack Query            │  • Socket.io (Real-time)                    │
│  • Socket.io Client          │  • Bull MQ (Job Queues)                     │
│                              │  • Prisma ORM                                │
│                              │                                              │
│  DATABASE & STORAGE          │  INFRASTRUCTURE                              │
│  ──────────────────          │  ──────────────                              │
│  • PostgreSQL 16             │  • Docker & Docker Compose                   │
│  • Redis 7.x                 │  • Nginx (Reverse Proxy)                    │
│  • MinIO (S3-compatible)     │  • Cloudflare (CDN/SSL/DDoS)               │
│  • Elasticsearch 8.x         │  • Certbot (SSL Certificates)              │
│                              │                                              │
│  AI/ML INTEGRATIONS          │  MONITORING & LOGGING                        │
│  ──────────────────          │  ────────────────────                        │
│  • OpenAI API (GPT-4)        │  • Prometheus (Metrics)                     │
│  • Anthropic API (Claude)    │  • Grafana (Dashboards)                     │
│  • Google AI (Gemini)        │  • Loki (Log Aggregation)                   │
│  • Replicate/Together AI     │  • Promtail (Log Shipping)                  │
│  • ElevenLabs (Voice)        │  • Sentry (Error Tracking)                  │
│  • Runway/Pika (Video)       │                                              │
│  • Suno (Music)              │                                              │
│                              │                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. INFRASTRUCTURE ARCHITECTURE

### 2.1 VPS Server Specifications

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    HOSTINGER VPS SPECIFICATIONS                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  HARDWARE                                                                    │
│  ────────                                                                    │
│  • CPU: 16 vCPU Cores (AMD EPYC or Intel Xeon)                             │
│  • RAM: 32 GB DDR4                                                          │
│  • Storage: 2 TB NVMe SSD                                                   │
│  • Network: 1 Gbps unmetered                                                │
│                                                                              │
│  OPERATING SYSTEM                                                            │
│  ────────────────                                                            │
│  • Ubuntu 22.04 LTS (Recommended)                                           │
│  • Kernel: 5.15+ with cgroups v2                                            │
│                                                                              │
│  NETWORK                                                                     │
│  ───────                                                                     │
│  • Static IPv4 Address                                                       │
│  • IPv6 Support (Optional)                                                  │
│  • Dedicated IP for SSL                                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Resource Allocation Strategy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      RESOURCE ALLOCATION (32GB RAM / 16 CORES)              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  SERVICE                    │  RAM     │  CPU    │  INSTANCES  │  PRIORITY │
│  ───────────────────────────┼──────────┼─────────┼─────────────┼───────────│
│                             │          │         │             │           │
│  CORE APPLICATION SERVICES  │          │         │             │           │
│  ──────────────────────────────────────────────────────────────────────────│
│  Nginx Reverse Proxy        │  512 MB  │  1 core │      1      │  Critical │
│  Next.js Frontend           │  2 GB    │  2 cores│      2      │  Critical │
│  Node.js Backend API        │  3 GB    │  3 cores│      3      │  Critical │
│  WebSocket Server           │  1 GB    │  1 core │      2      │  Critical │
│  Worker Services (Bull)     │  2 GB    │  2 cores│      4      │  High     │
│                             │          │         │             │           │
│  PYTHON AI SERVICES         │          │         │             │           │
│  ──────────────────────────────────────────────────────────────────────────│
│  Agent Orchestrator         │  2 GB    │  2 cores│      2      │  Critical │
│  Solution Engine            │  2 GB    │  2 cores│      2      │  Critical │
│  Prompt Optimizer           │  1 GB    │  1 core │      1      │  Medium   │
│                             │          │         │             │           │
│  DATA STORES                │          │         │             │           │
│  ──────────────────────────────────────────────────────────────────────────│
│  PostgreSQL                 │  4 GB    │  2 cores│      1      │  Critical │
│  Redis                      │  2 GB    │  1 core │      1      │  Critical │
│  MinIO File Storage         │  1 GB    │  1 core │      1      │  High     │
│  Elasticsearch              │  3 GB    │  1 core │      1      │  Medium   │
│                             │          │         │             │           │
│  MONITORING                 │          │         │             │           │
│  ──────────────────────────────────────────────────────────────────────────│
│  Prometheus                 │  512 MB  │  0.5 core│     1      │  Low      │
│  Grafana                    │  512 MB  │  0.5 core│     1      │  Low      │
│  Loki                       │  1 GB    │  0.5 core│     1      │  Low      │
│                             │          │         │             │           │
│  SYSTEM RESERVED            │          │         │             │           │
│  ──────────────────────────────────────────────────────────────────────────│
│  OS & System Processes      │  2 GB    │  1 core │      -      │  Critical │
│  Buffer/Emergency           │  2 GB    │  -      │      -      │  Reserved │
│                             │          │         │             │           │
│  ───────────────────────────┼──────────┼─────────┼─────────────┼───────────│
│  TOTAL ALLOCATED            │  ~30 GB  │ ~16 cores│     -      │     -     │
│  HEADROOM                   │  ~2 GB   │  Buffer │     -      │     -     │
│                             │          │         │             │           │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Storage Allocation (2TB)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        STORAGE ALLOCATION (2TB NVMe)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PARTITION/USAGE            │  SIZE     │  MOUNT POINT      │  FILESYSTEM  │
│  ───────────────────────────┼───────────┼───────────────────┼──────────────│
│                             │           │                   │              │
│  Operating System           │  50 GB    │  /                │  ext4        │
│  Docker Images & Containers │  100 GB   │  /var/lib/docker  │  ext4        │
│  PostgreSQL Data            │  200 GB   │  /data/postgres   │  ext4        │
│  Redis Persistence          │  20 GB    │  /data/redis      │  ext4        │
│  Elasticsearch Indices      │  100 GB   │  /data/elastic    │  ext4        │
│  MinIO File Storage         │  1000 GB  │  /data/minio      │  ext4        │
│  Application Logs           │  50 GB    │  /var/log/app     │  ext4        │
│  Backups (Local)            │  300 GB   │  /backups         │  ext4        │
│  Temp/Swap                  │  32 GB    │  /swapfile        │  swap        │
│  Reserved/Buffer            │  148 GB   │  -                │  -           │
│                             │           │                   │              │
│  ───────────────────────────┼───────────┼───────────────────┼──────────────│
│  TOTAL                      │  2000 GB  │                   │              │
│                             │           │                   │              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.4 Directory Structure

```
/
├── opt/
│   └── multinotes/                    # Application root
│       ├── docker-compose.yml         # Main orchestration file
│       ├── docker-compose.prod.yml    # Production overrides
│       ├── .env                       # Environment variables
│       ├── .env.production            # Production secrets
│       │
│       ├── frontend/                  # Next.js application
│       │   ├── Dockerfile
│       │   ├── src/
│       │   ├── public/
│       │   └── package.json
│       │
│       ├── backend/                   # Node.js API
│       │   ├── Dockerfile
│       │   ├── src/
│       │   ├── prisma/
│       │   └── package.json
│       │
│       ├── websocket/                 # WebSocket server
│       │   ├── Dockerfile
│       │   ├── src/
│       │   └── package.json
│       │
│       ├── workers/                   # Background workers
│       │   ├── Dockerfile
│       │   ├── src/
│       │   └── package.json
│       │
│       ├── ai-services/               # Python AI services
│       │   ├── orchestrator/
│       │   │   ├── Dockerfile
│       │   │   ├── main.py
│       │   │   └── requirements.txt
│       │   ├── solution-engine/
│       │   │   ├── Dockerfile
│       │   │   ├── main.py
│       │   │   └── requirements.txt
│       │   └── prompt-optimizer/
│       │       ├── Dockerfile
│       │       ├── main.py
│       │       └── requirements.txt
│       │
│       ├── nginx/                     # Nginx configuration
│       │   ├── nginx.conf
│       │   ├── conf.d/
│       │   │   ├── default.conf
│       │   │   ├── ssl.conf
│       │   │   └── security.conf
│       │   └── ssl/                   # SSL certificates
│       │
│       ├── monitoring/                # Monitoring configs
│       │   ├── prometheus/
│       │   │   └── prometheus.yml
│       │   ├── grafana/
│       │   │   └── dashboards/
│       │   └── loki/
│       │       └── loki-config.yml
│       │
│       └── scripts/                   # Utility scripts
│           ├── deploy.sh
│           ├── backup.sh
│           ├── restore.sh
│           └── health-check.sh
│
├── data/                              # Persistent data
│   ├── postgres/                      # PostgreSQL data
│   ├── redis/                         # Redis persistence
│   ├── minio/                         # File storage
│   ├── elastic/                       # Elasticsearch
│   └── prometheus/                    # Metrics data
│
├── backups/                           # Backup storage
│   ├── daily/
│   ├── weekly/
│   └── monthly/
│
└── var/
    └── log/
        └── app/                       # Application logs
            ├── nginx/
            ├── backend/
            ├── frontend/
            └── workers/
```

---

## 3. SERVER SPECIFICATIONS & RESOURCE ALLOCATION

### 3.1 Linux System Configuration

```bash
# /etc/sysctl.conf - System Tuning for Multinotes AI

# ============================================
# NETWORK TUNING
# ============================================

# Increase system IP port limits
net.ipv4.ip_local_port_range = 1024 65535

# Increase TCP max buffer size
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216

# Increase Linux autotuning TCP buffer limits
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216

# Increase number of incoming connections backlog
net.core.netdev_max_backlog = 30000
net.core.somaxconn = 65535

# TCP keepalive settings
net.ipv4.tcp_keepalive_time = 600
net.ipv4.tcp_keepalive_intvl = 60
net.ipv4.tcp_keepalive_probes = 10

# Enable TCP Fast Open
net.ipv4.tcp_fastopen = 3

# Reuse TIME_WAIT sockets
net.ipv4.tcp_tw_reuse = 1

# ============================================
# MEMORY TUNING
# ============================================

# Reduce swappiness (prefer RAM)
vm.swappiness = 10

# Increase inotify limits for file watching
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 1024

# Increase file descriptor limits
fs.file-max = 2097152

# ============================================
# SECURITY
# ============================================

# Prevent SYN flood attacks
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 65535

# Disable IPv6 if not needed
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
```

### 3.2 File Descriptor Limits

```bash
# /etc/security/limits.conf

# Multinotes application limits
*               soft    nofile          65535
*               hard    nofile          65535
root            soft    nofile          65535
root            hard    nofile          65535

# Process limits
*               soft    nproc           65535
*               hard    nproc           65535
```

### 3.3 Docker Daemon Configuration

```json
// /etc/docker/daemon.json
{
  "data-root": "/var/lib/docker",
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  },
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 65535,
      "Soft": 65535
    }
  },
  "live-restore": true,
  "userland-proxy": false,
  "default-address-pools": [
    {
      "base": "172.17.0.0/16",
      "size": 24
    }
  ],
  "metrics-addr": "127.0.0.1:9323",
  "experimental": true
}
```

---

## 4. NETWORK ARCHITECTURE

### 4.1 Network Topology

```
                              INTERNET
                                  │
                                  │
                    ┌─────────────┴─────────────┐
                    │       CLOUDFLARE          │
                    │  ┌─────────────────────┐  │
                    │  │ • DDoS Protection   │  │
                    │  │ • SSL/TLS (Edge)    │  │
                    │  │ • WAF Rules         │  │
                    │  │ • CDN Caching       │  │
                    │  │ • Rate Limiting     │  │
                    │  └─────────────────────┘  │
                    └─────────────┬─────────────┘
                                  │
                                  │ HTTPS (Full Strict SSL)
                                  │
                    ┌─────────────┴─────────────┐
                    │      VPS PUBLIC IP        │
                    │    (Hostinger Static IP)  │
                    │         :443/:80          │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │         UFW FIREWALL      │
                    │  ┌─────────────────────┐  │
                    │  │ Allow: 80, 443      │  │
                    │  │ Allow: 22 (SSH)     │  │
                    │  │ Deny: All Others    │  │
                    │  └─────────────────────┘  │
                    └─────────────┬─────────────┘
                                  │
┌─────────────────────────────────┴─────────────────────────────────────────┐
│                        DOCKER NETWORK: multinotes_network                  │
│                              (172.20.0.0/16)                               │
│                                                                            │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │                    FRONTEND NETWORK (172.20.1.0/24)                  │ │
│  │  ┌─────────────┐                                                     │ │
│  │  │   nginx     │ 172.20.1.2                                         │ │
│  │  │   :80/:443  │────────────────────────────────────┐               │ │
│  │  └─────────────┘                                    │               │ │
│  │        │                                            │               │ │
│  │        │              ┌─────────────┐               │               │ │
│  │        └─────────────►│  frontend   │ 172.20.1.10  │               │ │
│  │                       │   :3000     │               │               │ │
│  │                       └─────────────┘               │               │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                                    │                                       │
│  ┌──────────────────────────────────────────────────────────────────────┐ │
│  │                    BACKEND NETWORK (172.20.2.0/24)                   │ │
│  │                                                                       │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │ │
│  │  │   backend   │  │  websocket  │  │   workers   │                  │ │
│  │  │   :4000     │  │   :4001     │  │   :4002     │                  │ │
│  │  │ 172.20.2.10 │  │ 172.20.2.11 │  │ 172.20.2.12 │                  │ │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                  │ │
│  │         │                │                │                          │ │
│  │         └────────────────┼────────────────┘                          │ │
│  │                          │                                           │ │
│  └──────────────────────────┼───────────────────────────────────────────┘ │
│                             │                                              │
│  ┌──────────────────────────┼───────────────────────────────────────────┐ │
│  │                    AI NETWORK (172.20.3.0/24)                        │ │
│  │                          │                                           │ │
│  │  ┌─────────────┐  ┌──────┴──────┐  ┌─────────────┐                  │ │
│  │  │ orchestrator│  │   solution  │  │   prompt    │                  │ │
│  │  │   :5000     │  │    :5001    │  │   :5002     │                  │ │
│  │  │ 172.20.3.10 │  │ 172.20.3.11 │  │ 172.20.3.12 │                  │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                  │ │
│  │                                                                       │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                             │                                              │
│  ┌──────────────────────────┼───────────────────────────────────────────┐ │
│  │                    DATA NETWORK (172.20.4.0/24)                      │ │
│  │                          │                                           │ │
│  │  ┌─────────────┐  ┌──────┴──────┐  ┌─────────────┐  ┌─────────────┐ │ │
│  │  │  postgres   │  │    redis    │  │    minio    │  │ elasticsearch│ │ │
│  │  │   :5432     │  │    :6379    │  │   :9000     │  │   :9200     │ │ │
│  │  │ 172.20.4.10 │  │ 172.20.4.11 │  │ 172.20.4.12 │  │ 172.20.4.13 │ │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │ │
│  │                                                                       │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Port Mapping

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            PORT MAPPING TABLE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  EXTERNAL PORTS (Exposed to Internet via Cloudflare)                        │
│  ──────────────────────────────────────────────────────────────────────────│
│  Port  │  Service           │  Protocol  │  Description                    │
│  ──────┼────────────────────┼────────────┼─────────────────────────────────│
│  80    │  Nginx             │  HTTP      │  Redirect to HTTPS              │
│  443   │  Nginx             │  HTTPS     │  Main application entry         │
│                                                                              │
│  INTERNAL PORTS (Docker Network Only)                                        │
│  ──────────────────────────────────────────────────────────────────────────│
│  Port  │  Service           │  Protocol  │  Description                    │
│  ──────┼────────────────────┼────────────┼─────────────────────────────────│
│  3000  │  Frontend (Next.js)│  HTTP      │  SSR/SSG Application            │
│  3001  │  Grafana           │  HTTP      │  Monitoring Dashboard           │
│  3100  │  Loki              │  HTTP      │  Log Aggregation                │
│  4000  │  Backend API       │  HTTP      │  REST API Server                │
│  4001  │  WebSocket         │  WS        │  Real-time Communication        │
│  4002  │  Workers           │  HTTP      │  Background Job Processing      │
│  5000  │  AI Orchestrator   │  HTTP      │  Agent Coordination             │
│  5001  │  Solution Engine   │  HTTP      │  Solution Execution             │
│  5002  │  Prompt Optimizer  │  HTTP      │  Prompt Enhancement             │
│  5432  │  PostgreSQL        │  TCP       │  Primary Database               │
│  6379  │  Redis             │  TCP       │  Cache & Message Queue          │
│  9000  │  MinIO             │  HTTP      │  S3-Compatible Storage          │
│  9001  │  MinIO Console     │  HTTP      │  MinIO Admin Interface          │
│  9090  │  Prometheus        │  HTTP      │  Metrics Collection             │
│  9200  │  Elasticsearch     │  HTTP      │  Search Engine                  │
│  9323  │  Docker Metrics    │  HTTP      │  Container Metrics              │
│                                                                              │
│  ADMIN PORTS (Localhost Only)                                               │
│  ──────────────────────────────────────────────────────────────────────────│
│  Port  │  Service           │  Protocol  │  Description                    │
│  ──────┼────────────────────┼────────────┼─────────────────────────────────│
│  22    │  SSH               │  TCP       │  Server Administration          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Firewall Configuration (UFW)

```bash
#!/bin/bash
# /opt/multinotes/scripts/firewall-setup.sh

# Reset UFW to default
sudo ufw --force reset

# Set default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (rate limited)
sudo ufw limit 22/tcp comment 'SSH rate limited'

# Allow HTTP and HTTPS
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'

# Allow from Cloudflare IPs only (recommended)
# https://www.cloudflare.com/ips/
CLOUDFLARE_IPS=(
  "173.245.48.0/20"
  "103.21.244.0/22"
  "103.22.200.0/22"
  "103.31.4.0/22"
  "141.101.64.0/18"
  "108.162.192.0/18"
  "190.93.240.0/20"
  "188.114.96.0/20"
  "197.234.240.0/22"
  "198.41.128.0/17"
  "162.158.0.0/15"
  "104.16.0.0/13"
  "104.24.0.0/14"
  "172.64.0.0/13"
  "131.0.72.0/22"
)

for ip in "${CLOUDFLARE_IPS[@]}"; do
  sudo ufw allow from $ip to any port 80,443 proto tcp comment 'Cloudflare'
done

# Enable UFW
sudo ufw --force enable

# Show status
sudo ufw status verbose
```

---

## 5. CONTAINER ORCHESTRATION

### 5.1 Docker Compose Configuration

```yaml
# /opt/multinotes/docker-compose.yml
version: '3.9'

# ============================================
# NETWORKS
# ============================================
networks:
  multinotes_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16

  frontend_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.1.0/24

  backend_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.2.0/24

  ai_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.3.0/24

  data_net:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.20.4.0/24

# ============================================
# VOLUMES
# ============================================
volumes:
  postgres_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/postgres

  redis_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/redis

  minio_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/minio

  elastic_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/elastic

  prometheus_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/prometheus

# ============================================
# SERVICES
# ============================================
services:

  # ==========================================
  # REVERSE PROXY
  # ==========================================
  nginx:
    image: nginx:1.25-alpine
    container_name: multinotes_nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
      - /var/log/app/nginx:/var/log/nginx
    networks:
      - frontend_net
      - backend_net
    depends_on:
      - frontend
      - backend
      - websocket
    healthcheck:
      test: ["CMD", "nginx", "-t"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M

  # ==========================================
  # FRONTEND
  # ==========================================
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        - NODE_ENV=production
    container_name: multinotes_frontend
    restart: unless-stopped
    expose:
      - "3000"
    environment:
      - NODE_ENV=production
      - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}
      - NEXT_PUBLIC_WS_URL=${NEXT_PUBLIC_WS_URL}
    networks:
      - frontend_net
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G

  # ==========================================
  # BACKEND API
  # ==========================================
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: multinotes_backend
    restart: unless-stopped
    expose:
      - "4000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
      - JWT_SECRET=${JWT_SECRET}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - GOOGLE_AI_API_KEY=${GOOGLE_AI_API_KEY}
    volumes:
      - /var/log/app/backend:/app/logs
    networks:
      - backend_net
      - ai_net
      - data_net
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '3'
          memory: 3G
        reservations:
          cpus: '1'
          memory: 1G

  # ==========================================
  # WEBSOCKET SERVER
  # ==========================================
  websocket:
    build:
      context: ./websocket
      dockerfile: Dockerfile
    container_name: multinotes_websocket
    restart: unless-stopped
    expose:
      - "4001"
    environment:
      - NODE_ENV=production
      - REDIS_URL=${REDIS_URL}
      - JWT_SECRET=${JWT_SECRET}
    networks:
      - backend_net
      - data_net
    depends_on:
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4001/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  # ==========================================
  # WORKER SERVICES
  # ==========================================
  workers:
    build:
      context: ./workers
      dockerfile: Dockerfile
    container_name: multinotes_workers
    restart: unless-stopped
    expose:
      - "4002"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
      - MINIO_ENDPOINT=${MINIO_ENDPOINT}
      - MINIO_ACCESS_KEY=${MINIO_ACCESS_KEY}
      - MINIO_SECRET_KEY=${MINIO_SECRET_KEY}
    volumes:
      - /var/log/app/workers:/app/logs
    networks:
      - backend_net
      - ai_net
      - data_net
    depends_on:
      - postgres
      - redis
      - minio
    deploy:
      replicas: 4
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M

  # ==========================================
  # AI SERVICES - ORCHESTRATOR
  # ==========================================
  ai-orchestrator:
    build:
      context: ./ai-services/orchestrator
      dockerfile: Dockerfile
    container_name: multinotes_ai_orchestrator
    restart: unless-stopped
    expose:
      - "5000"
    environment:
      - ENVIRONMENT=production
      - REDIS_URL=${REDIS_URL}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - GOOGLE_AI_API_KEY=${GOOGLE_AI_API_KEY}
    networks:
      - ai_net
      - data_net
    depends_on:
      - redis
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G

  # ==========================================
  # AI SERVICES - SOLUTION ENGINE
  # ==========================================
  ai-solution-engine:
    build:
      context: ./ai-services/solution-engine
      dockerfile: Dockerfile
    container_name: multinotes_ai_solution
    restart: unless-stopped
    expose:
      - "5001"
    environment:
      - ENVIRONMENT=production
      - REDIS_URL=${REDIS_URL}
      - DATABASE_URL=${DATABASE_URL}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
    networks:
      - ai_net
      - data_net
    depends_on:
      - redis
      - postgres
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G

  # ==========================================
  # AI SERVICES - PROMPT OPTIMIZER
  # ==========================================
  ai-prompt-optimizer:
    build:
      context: ./ai-services/prompt-optimizer
      dockerfile: Dockerfile
    container_name: multinotes_ai_prompt
    restart: unless-stopped
    expose:
      - "5002"
    environment:
      - ENVIRONMENT=production
      - REDIS_URL=${REDIS_URL}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    networks:
      - ai_net
      - data_net
    depends_on:
      - redis
    deploy:
      replicas: 1
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  # ==========================================
  # POSTGRESQL DATABASE
  # ==========================================
  postgres:
    image: postgres:16-alpine
    container_name: multinotes_postgres
    restart: unless-stopped
    expose:
      - "5432"
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
      - PGDATA=/var/lib/postgresql/data/pgdata
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - data_net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
        reservations:
          cpus: '1'
          memory: 2G
    command: >
      postgres
      -c max_connections=200
      -c shared_buffers=1GB
      -c effective_cache_size=3GB
      -c maintenance_work_mem=256MB
      -c checkpoint_completion_target=0.9
      -c wal_buffers=16MB
      -c default_statistics_target=100
      -c random_page_cost=1.1
      -c effective_io_concurrency=200
      -c min_wal_size=1GB
      -c max_wal_size=4GB
      -c max_worker_processes=4
      -c max_parallel_workers_per_gather=2
      -c max_parallel_workers=4
      -c max_parallel_maintenance_workers=2

  # ==========================================
  # REDIS CACHE & QUEUE
  # ==========================================
  redis:
    image: redis:7-alpine
    container_name: multinotes_redis
    restart: unless-stopped
    expose:
      - "6379"
    volumes:
      - redis_data:/data
    networks:
      - data_net
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 1G
    command: >
      redis-server
      --appendonly yes
      --appendfsync everysec
      --maxmemory 1536mb
      --maxmemory-policy allkeys-lru
      --tcp-keepalive 300

  # ==========================================
  # MINIO FILE STORAGE
  # ==========================================
  minio:
    image: minio/minio:latest
    container_name: multinotes_minio
    restart: unless-stopped
    expose:
      - "9000"
      - "9001"
    environment:
      - MINIO_ROOT_USER=${MINIO_ACCESS_KEY}
      - MINIO_ROOT_PASSWORD=${MINIO_SECRET_KEY}
    volumes:
      - minio_data:/data
    networks:
      - data_net
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
    command: server /data --console-address ":9001"

  # ==========================================
  # ELASTICSEARCH
  # ==========================================
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    container_name: multinotes_elasticsearch
    restart: unless-stopped
    expose:
      - "9200"
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
      - bootstrap.memory_lock=true
    volumes:
      - elastic_data:/usr/share/elasticsearch/data
    networks:
      - data_net
    ulimits:
      memlock:
        soft: -1
        hard: -1
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:9200/_cluster/health || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 3G
        reservations:
          cpus: '0.5'
          memory: 2G

  # ==========================================
  # PROMETHEUS
  # ==========================================
  prometheus:
    image: prom/prometheus:v2.47.0
    container_name: multinotes_prometheus
    restart: unless-stopped
    expose:
      - "9090"
    volumes:
      - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    networks:
      - backend_net
      - data_net
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=15d'
      - '--web.enable-lifecycle'
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  # ==========================================
  # GRAFANA
  # ==========================================
  grafana:
    image: grafana/grafana:10.2.0
    container_name: multinotes_grafana
    restart: unless-stopped
    expose:
      - "3001"
    environment:
      - GF_SECURITY_ADMIN_USER=${GRAFANA_ADMIN_USER}
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_SERVER_HTTP_PORT=3001
    volumes:
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards:ro
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources:ro
    networks:
      - backend_net
    depends_on:
      - prometheus
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  # ==========================================
  # LOKI (Log Aggregation)
  # ==========================================
  loki:
    image: grafana/loki:2.9.0
    container_name: multinotes_loki
    restart: unless-stopped
    expose:
      - "3100"
    volumes:
      - ./monitoring/loki/loki-config.yml:/etc/loki/local-config.yaml:ro
    networks:
      - backend_net
    command: -config.file=/etc/loki/local-config.yaml
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 1G
        reservations:
          cpus: '0.25'
          memory: 512M

  # ==========================================
  # PROMTAIL (Log Shipping)
  # ==========================================
  promtail:
    image: grafana/promtail:2.9.0
    container_name: multinotes_promtail
    restart: unless-stopped
    volumes:
      - ./monitoring/promtail/promtail-config.yml:/etc/promtail/config.yml:ro
      - /var/log/app:/var/log/app:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - backend_net
    command: -config.file=/etc/promtail/config.yml
    deploy:
      resources:
        limits:
          cpus: '0.25'
          memory: 256M
        reservations:
          cpus: '0.1'
          memory: 128M
```

---

## 6. SERVICE DISCOVERY & LOAD BALANCING

### 6.1 Nginx Configuration

```nginx
# /opt/multinotes/nginx/nginx.conf

user nginx;
worker_processes auto;
worker_rlimit_nofile 65535;

error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Logging format
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for" '
                    'rt=$request_time uct="$upstream_connect_time" '
                    'uht="$upstream_header_time" urt="$upstream_response_time"';

    log_format json escape=json '{'
        '"time": "$time_iso8601",'
        '"remote_addr": "$remote_addr",'
        '"request_method": "$request_method",'
        '"request_uri": "$request_uri",'
        '"status": "$status",'
        '"body_bytes_sent": "$body_bytes_sent",'
        '"request_time": "$request_time",'
        '"upstream_response_time": "$upstream_response_time",'
        '"http_referrer": "$http_referer",'
        '"http_user_agent": "$http_user_agent"'
    '}';

    access_log /var/log/nginx/access.log json;

    # Performance tuning
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    keepalive_requests 1000;
    types_hash_max_size 2048;

    # Buffer sizes
    client_body_buffer_size 128k;
    client_max_body_size 100M;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 32k;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml application/json application/javascript
               application/rss+xml application/atom+xml image/svg+xml;

    # Security headers (additional to Cloudflare)
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Rate limiting zones
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=30r/s;
    limit_req_zone $binary_remote_addr zone=auth_limit:10m rate=5r/s;
    limit_req_zone $binary_remote_addr zone=upload_limit:10m rate=2r/s;
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

    # Upstream definitions
    upstream frontend {
        least_conn;
        server frontend:3000 weight=1 max_fails=3 fail_timeout=30s;
        keepalive 32;
    }

    upstream backend {
        least_conn;
        server backend:4000 weight=1 max_fails=3 fail_timeout=30s;
        keepalive 64;
    }

    upstream websocket {
        ip_hash;  # Sticky sessions for WebSocket
        server websocket:4001 weight=1 max_fails=3 fail_timeout=30s;
        keepalive 32;
    }

    # Include server configurations
    include /etc/nginx/conf.d/*.conf;
}
```

### 6.2 Server Block Configuration

```nginx
# /opt/multinotes/nginx/conf.d/default.conf

# Redirect HTTP to HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name multinotes.ai www.multinotes.ai;

    # Allow Cloudflare health checks
    location /health {
        return 200 'OK';
        add_header Content-Type text/plain;
    }

    # Redirect all other traffic to HTTPS
    location / {
        return 301 https://$server_name$request_uri;
    }
}

# Main HTTPS server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name multinotes.ai www.multinotes.ai;

    # SSL configuration
    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_session_tickets off;

    # Modern SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 1.1.1.1 8.8.8.8 valid=300s;
    resolver_timeout 5s;

    # Connection limits
    limit_conn conn_limit 50;

    # ===========================================
    # FRONTEND ROUTES
    # ===========================================
    location / {
        proxy_pass http://frontend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 60s;
        proxy_connect_timeout 60s;
    }

    # Next.js static assets
    location /_next/static/ {
        proxy_pass http://frontend;
        proxy_cache_valid 200 60d;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # ===========================================
    # API ROUTES
    # ===========================================
    location /api/ {
        limit_req zone=api_limit burst=50 nodelay;

        proxy_pass http://backend/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
        proxy_connect_timeout 60s;
        proxy_send_timeout 120s;

        # CORS headers (backup to backend)
        add_header Access-Control-Allow-Origin $http_origin always;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;
        add_header Access-Control-Allow-Credentials true always;

        if ($request_method = OPTIONS) {
            return 204;
        }
    }

    # Authentication routes (stricter rate limit)
    location /api/auth/ {
        limit_req zone=auth_limit burst=10 nodelay;

        proxy_pass http://backend/auth/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # File upload routes
    location /api/upload/ {
        limit_req zone=upload_limit burst=5 nodelay;
        client_max_body_size 100M;

        proxy_pass http://backend/upload/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }

    # ===========================================
    # WEBSOCKET ROUTES
    # ===========================================
    location /ws/ {
        proxy_pass http://websocket/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }

    # Socket.io specific
    location /socket.io/ {
        proxy_pass http://websocket/socket.io/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }

    # ===========================================
    # HEALTH & MONITORING
    # ===========================================
    location /health {
        access_log off;
        return 200 'OK';
        add_header Content-Type text/plain;
    }

    location /nginx_status {
        stub_status on;
        access_log off;
        allow 127.0.0.1;
        allow 172.20.0.0/16;
        deny all;
    }

    # ===========================================
    # ERROR PAGES
    # ===========================================
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }
}
```

---

## PART 1 COMPLETE

This completes Part 1 of the Technical Architecture document covering:

1. **System Overview** - High-level architecture and technology stack
2. **Infrastructure Architecture** - VPS specifications and resource allocation
3. **Server Specifications** - Linux tuning and Docker configuration
4. **Network Architecture** - Network topology and firewall rules
5. **Container Orchestration** - Complete Docker Compose configuration
6. **Service Discovery & Load Balancing** - Nginx configuration

**Next Part:** Frontend Architecture (Part 2)
