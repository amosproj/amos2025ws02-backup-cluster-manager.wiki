# Cluster Manager – User Documentation

---

## 1. Project Overview and Cluster Manager Role

The **Backup Cluster Manager** project (AMOS) aims to develop a distributed backup management system consisting of a grid of service **nodes**. The primary motivation is to **scale up** backup processes to larger data volumes by increasing parallelism across this node grid.

| Role | Description |
|------|-------------|
| **Cluster Manager** | Supervisor instance managing the entire node grid |
| **Backup Node** | Handles backup operations (simulated) |

### Key Cluster Manager Responsibilities:

* Managing the **addition or removal** of service nodes.
* Adding and removing **SEP sesam server nodes** to and from the cluster.
* Knowing which node is responsible for which **data**.
* Controlling the cluster mode at the SEP sesam server nodes.
* **Synchronizing** users, groups, ACLs, and potentially other information.
* **Synchronizing** the server and HTTPS certificates and keys.
* **Proxying** the communication between clients and the SEP sesam server nodes.

---

## 2. Managing SEP sesam Server Nodes

The Cluster Manager manages all known **SEP sesam Server Nodes** and stores this information in a database table.

| Feature | Description |
| :--- | :--- |
| View All Nodes | Dashboard showing node status, health, and role |
| Node Registration | Nodes self-register with the Cluster Manager on startup |
| Heartbeat Monitoring | Automatic detection of node failures |
| Search & Filter | Find nodes by name, status, or other criteria |

---

## 3. Managing Users and Groups

The Cluster Manager manages and **synchronizes** user and group configurations across the enabled nodes.

| Feature | Description |
| :--- | :--- |
| View Users | List all users with their status and group membership |
| Create User | Add new user with name, password, and group assignment |
| Edit User | Modify user details and group membership |
| Enable/Disable | Temporarily disable users without deletion |
| Delete User | Permanently remove user from the system |
| Search & Filter | Search by name/ID, filter by enabled/disabled status |

### User Roles

| Role | Permissions |
|------|-------------|
| **Superuser** | All permissions, can create/remove admins |
| **Administrator** | Full access except admin management |
| **Operator** | Read-only access to backups (no modifications) |
| **Restore User** | Can restore backups, no user management |
| **Backup User** | Can create backups, no user management |

## 4. Managing Backups

Users can create backups by calling a specific endpoint. In the frontend, the configured backups can be viewed and managed.

| Feature | Description |
| :--- | :--- |
| View Backups | List all backups with status, size, and timestamp |
| Create Backup | Initiate new (manual) backup task on selected node |
| Delete Backup | Remove backup from the system |
| Search & Filter | Filter by status (pending, running, completed, failed) |
| Task Monitoring | Real-time progress tracking for running backups |

## 5. Client Management

Manage systems that are backed up by SEP Sesam Server Nodes.

| Feature | Description |
|---------|-------------|
| View Clients | List all clients across the cluster |
| Search & Filter | Find clients by name or associated node |

## 6. Dashboard

The dashboard displays an **embedded Grafana dashboard** showing real-time system metrics directly in the frontend.

**Available Metrics:**
- CPU and memory usage per node
- HTTP request rates and latencies
- Backup task duration and success rates
- JVM heap and garbage collection stats
