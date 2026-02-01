# Overview

The application consists of an TypeScript-Angular Frontend, a Java-Spring Boot Backend and a Postgres DB.

The application is intended in a cluster-manner and therefore Docker is utilized for the Container Runtimes and Docker Compose as an Ochestration Tool.


# Frontend
The Frontend is deployed as one container for the interaction with human users.

**Main Features:**
- **Users** — Manage users and groups
- **Nodes** — Monitor and manage SEP Sesam Server Nodes
- **Backups** — View and manage backup tasks
- **Permissions** - View group permissions
- **Clients** - 
- **Dashboard** — Embedded Grafana metrics visualization

The Frontend exclusively communicates with the Cluster Manager backend.

# Backend

The Backend is a single application with modular functionality. The **shared** code runs on all backend instances, while role-specific code is activated via runtime configuration (Spring profiles).

## Cluster Manager

The Cluster Manager acts as the **leader role** in the cluster:

- Serves as the backbone backend to the Frontend (exclusive communication)
- Handles metadata and authentication
- Manages and orchestrates Backup Node instances
- Synchronizes users, groups, and permissions across nodes
- Proxies requests to downstream nodes

## Backup Node

Backup Nodes provide endpoints to accept delegated tasks:

- Execute backup creation tasks
- Store backup data (simulated via random data in PostgreSQL tables)
- Each Backup Node uses its own database schema (`bcm_nodeX`)
- Self-register with the Cluster Manager on startup

> **Note:** Backup functionality is simulated/mocked for this MVP. Actual backup data is represented by storing random data in separate PostgreSQL tables per node.

## Shared Functionality
Code and endpoints present on all backend instances:

- **Node Registration** — Nodes self-register with the Cluster Manager on startup
- **Heartbeat** — Health check mechanism for node monitoring
- **Common Models** — Shared domain models and DTOs
- **Base Configuration** — Security, CORS, web configuration

## Database

PostgreSQL is used with the following schema structure:

| Node Type | Database | Purpose |
|-----------|----------|---------|
| Cluster Manager | `bcm` | Cluster metadata, users, groups |
| Cluster Manager | `bcm_node0` | CM's own backup data |
| Backup Node X | `bcm_nodeX` | Node-specific backup data |

All databases run in the same PostgreSQL instance within the Docker Compose setup.



