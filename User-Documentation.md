# Cluster Manager

---

## 1. Project Overview and Cluster Manager Role

The **Backup Cluster Manager** project (AMOS) aims to develop a distributed backup management system consisting of a grid of service **nodes**. The primary motivation is to **scale up** backup processes to larger data volumes by increasing parallelism across this node grid.

| Role | Description |
|------|-------------|
| **Cluster Manager** | Supervisor instance managing the entire node grid and provides the user interface |
| **Backup Node** | Worker nodes that execute backup operations (currently simulated) |

Note: The Cluster Manager also functions as a Backup Node, participating in backup tasks while providing leadership and coordination.

### Key Cluster Manager Responsibilities:

* Managing the **addition or removal** of service nodes.
* Adding and removing **SEP sesam server nodes** to and from the cluster.
* Knowing which node is responsible for which **data**.
* Controlling the cluster mode at the SEP sesam server nodes.
* **Synchronizing** users, groups, ACLs, and potentially other information.
* **Synchronizing** the server and HTTPS certificates and keys.
* **Proxying** the communication between clients and the SEP sesam server nodes.

---

## 2. Getting Started

### Accessing the System
1. Open your web browser and navigate to: `http://localhost:4200`
2. Log in with your credentials
3. You'll see the main dashboard upon successful login

### First-Time Setup
If you're an administrator setting up the system for the first time:
1. Create user groups with appropriate permissions
2. Add users and assign them to groups
3. Verify nodes are registered and healthy
4. Configure your first backup task

### Navigation
The main menu provides access to:
- **Dashboard** — System metrics and overview
- **Nodes** — Node management
- **Users** — User management
- **Backups** — Backup operations
- **Tasks** — Task monitoring
- **Clients** — Client systems
- **Permissions** — Group permissions

## 2. Managing SEP sesam Server Nodes

The Cluster Manager manages all known **SEP sesam Server Nodes** and stores this information in a database table.

| Feature | Description |
| :--- | :--- |
| View All Nodes | Dashboard showing node status, health, and role |
| Node Registration | Nodes self-register with the Cluster Manager on startup |
| Heartbeat Monitoring | Automatic detection of node failures |
| Search & Filter | Find nodes by name, status, or other criteria |

### How to View Nodes
1. Navigate to **Nodes** in the main menu
2. View the list of all registered nodes with their current status
3. Use the search bar to find specific nodes by name or ID
4. Click on a node to view detailed information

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

### How to Create a User
1. Navigate to **Users** in the main menu
2. Click the **Create User** button
3. Fill in the required fields:
   - Username
   - Password
   - Group assignment
4. Click **Save**

## 4. Managing Backups

Users can create backups by calling a specific endpoint. In the frontend, the configured backups can be viewed and managed.

| Feature | Description |
| :--- | :--- |
| View Backups | List all backups with status, size, and timestamp |
| Create Backup | Initiate new (manual) backup task on selected node |
| Delete Backup | Remove backup from the system |
| Search & Filter | Filter by status (pending, running, completed, failed) |
| Task Monitoring | Real-time progress tracking for running backups |

### How to Create a Backup
1. Navigate to **Backups** in the main menu
2. Click **Create Backup**
3. Select the target client and task on a specific node
5. Click **Add Backup**
6. Monitor progress in the table

### How to Delete a Backup
1. Go to **Backups**
2. Find the backup you want to remove
3. Click the **Delete** button
4. Confirm the deletion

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
