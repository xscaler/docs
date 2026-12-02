---
id: connect-database
title: Connect a database
sidebar_label: Connect a database
slug: /insights/databases/connect
---

# Connect a database

This guide connects a PostgreSQL database to xScaler, end to end. You prepare
the database (a monitoring user and the `pg_stat_statements` extension), make
sure an agent can reach it, then walk the **Connect database** wizard and watch
the first data arrive.

It takes about ten minutes. The only step that may need a database restart is
loading `pg_stat_statements`, and many managed services load it already.

---

## Before you begin

You need:

- **A tenant with metrics enabled.** The database's metrics and query
  statistics go there.
- **Admin access to the database**: a superuser, or the managed service's admin
  user (`rds_superuser` on RDS and Aurora, `cloudsqlsuperuser` on Cloud SQL,
  `azure_pg_admin` on Azure). You only use it to run the setup SQL once.
- **An xscaler agent that can reach the database** on its port (usually 5432):

  | Where the database runs | Agent that connects |
  |---|---|
  | Kubernetes | The cluster's **database agent** |
  | A VM or bare-metal server | A **host agent**, on the server itself or one that can reach it |
  | AWS RDS, Aurora, Cloud SQL, Azure | A cluster's **database agent** in the same network (VPC or VNet), or a host agent there |

  [Step 2](#step-2-run-an-agent-that-can-reach-the-database) shows how to set
  one up.

:::tip[A demo to follow along]
The screenshots below connect `shop-pg`, a PostgreSQL 17 database in a Kubernetes
cluster called `docs-demo`, at `shop-pg.data.svc:5432`. Replace those names with
your own.
:::

---

## Step 1: Prepare the database

Run these steps once per database server, as the admin user.

### 1a. Load `pg_stat_statements`

Query analytics (the **Queries** tab) reads `pg_stat_statements`, and PostgreSQL
only loads that module at startup. Check whether it is already loaded:

```sql
SHOW shared_preload_libraries;
```

If the result includes `pg_stat_statements`, go to [1b](#1b-create-the-monitoring-user).
Otherwise, add it where your hosting keeps server settings:

| Hosting | Where to set it | Restart? |
|---|---|---|
| **Self-hosted** | `shared_preload_libraries = 'pg_stat_statements'` in `postgresql.conf`. Keep any libraries already listed, comma-separated. | Yes, restart PostgreSQL |
| **Kubernetes** | The PostgreSQL parameters of your operator or chart (the cluster resource's `postgresql.parameters`, the chart's extra configuration, or the mounted `postgresql.conf`) | Yes, the operator or a rollout restarts the pods |
| **AWS RDS / Aurora** | The `shared_preload_libraries` parameter of the instance's (RDS) or cluster's (Aurora) **parameter group**. Default parameter groups can't be edited: create a custom one, set it there and attach it. | Yes, reboot the instance |
| **Google Cloud SQL** | Nothing: Cloud SQL loads it already. | No |
| **Azure Flexible Server** | Three **server parameters**: add `PG_STAT_STATEMENTS` to `azure.extensions` (the allow-list), keep `pg_stat_statements` in `shared_preload_libraries`, and set `pg_stat_statements.track` to `TOP`. Azure's default for it, `NONE`, records no statements, so the Queries tab would stay empty. | Only if you changed `shared_preload_libraries` |

:::tip[I/O timing]
Set `track_io_timing = on` as well (a database flag on Cloud SQL, a server
parameter on Azure, the parameter group on RDS). Without it, PostgreSQL records
no read and write times, so the I/O time of each statement stays at zero.
:::

### 1b. Create the monitoring user

The agent logs in as its own read-only user. `pg_monitor` is PostgreSQL's
built-in role for monitoring: it reads the statistics views, not your tables.

Connect to the database where you want `pg_stat_statements` installed (in the
demo, `shop`; usually your application's database, or `postgres`) and run:

```sql
-- As an admin user. Read-only: pg_monitor reads statistics views, not table data.
CREATE ROLE xscaler_monitor WITH LOGIN PASSWORD '<password>';
GRANT pg_monitor TO xscaler_monitor;

-- Query analytics: in this database.
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Choose a strong password and keep it at hand: you enter it in the
wizard's [Monitoring user](#monitoring-user) step.

The wizard shows the same SQL for your hosting on its **Monitoring user** step,
with your user and database names filled in.

### 1c. Allow the agent's connection

The agent connects like any other client, so the database must accept it:

| Hosting | What to allow |
|---|---|
| **Self-hosted** | A `pg_hba.conf` entry for the agent's address and the `xscaler_monitor` user, and `listen_addresses` covering the interface the agent uses. Reload PostgreSQL after editing `pg_hba.conf`. |
| **Kubernetes** | Usually nothing: the database agent reaches the database's Service. If a NetworkPolicy restricts the database's pods, allow traffic from the `xscaler` namespace. |
| **AWS RDS / Aurora** | An inbound rule on the instance's **security group** for port 5432 from the agent's nodes (their security group, or the VPC's CIDR). |
| **Google Cloud SQL** | Over **private IP**: the agent's VPC must be peered with the instance's. Over **public IP**: add the agent's egress IP to **Authorized networks**. |
| **Azure Flexible Server** | With **private access (VNet)**: the agent must run in or be peered with that VNet. With **public access**: add a **firewall rule** for the agent's egress IP. |

### 1d. Turn on SSL for managed databases

On RDS, Aurora, Cloud SQL and Azure, the agent should connect over SSL. Make
sure the service accepts SSL connections only, then choose **TLS: Require** in
the wizard:

| Hosting | Setting |
|---|---|
| **AWS RDS** | Set `rds.force_ssl` to `1` in the instance's parameter group (the default from PostgreSQL 15). |
| **Amazon Aurora** | Set `rds.force_ssl` to `1` in the cluster's parameter group. |
| **Google Cloud SQL** | Under **Connections → Security**, set **SSL mode** to **Allow only SSL connections**. |
| **Azure Flexible Server** | Keep the `require_secure_transport` server parameter `ON` (the default). |

### Check the connection

Before moving on, you can check everything from a machine in the agent's
network:

```bash
psql "host=<endpoint> port=5432 dbname=<database> user=xscaler_monitor sslmode=require" \
  -c "SELECT count(*) FROM pg_stat_statements;"
```

A number back means the network, the user, the password and the extension all
work. Use `sslmode=disable` for a server without TLS.

---

## Step 2: Run an agent that can reach the database

### Kubernetes: turn on the database agent

The database agent is one small Deployment in the `xscaler-agent` chart. It
monitors only the databases you connect, and nothing until you do.

**New cluster.** In **Fleet → Deploy agent**, choose Kubernetes and tick
**Database monitoring → Run the database agent**, then install the chart with
the command the page gives you. **Read PostgreSQL server logs from pods**, on
by default, is where the cluster's PostgreSQL logs are set up: see
[Server logs in Kubernetes](#server-logs-in-kubernetes).

**Cluster that already runs the chart.** Turn the database agent on in the
existing release:

```bash
helm upgrade xscaler-agent oci://ghcr.io/xscaler/charts/xscaler-agent \
  --namespace xscaler --reuse-values \
  --set dbAgent.enabled=true
```

Use your release name and namespace if they differ. The wizard shows this command
too, filled in, when it finds no database agent in the cluster you name.

The database agent also serves managed databases (RDS, Aurora, Cloud SQL, Azure)
that the cluster can reach over the network.

### VM or bare metal: use a host agent

Deploy a host agent from **Fleet → Deploy agent** on the database server, or on
any host that can reach it. Choose **Linux** to install it as a package, or
**Docker** to run it as a container. It appears in the wizard's **Agent** list
once it has connected.

On the database server itself, tick **Database monitoring → A PostgreSQL server
runs on this host**. The install command then lets the agent read PostgreSQL's
log directory (`/var/log/postgresql` by default), for the
[server logs](#server-logs-self-hosted).

The same works for a managed database: a host agent in its network (for
example a VM in the same Azure subscription, allowed through the server's
firewall) can connect it instead of a cluster's database agent.

---

## Step 3: Walk the Connect database wizard

Open **Insights → Databases** and select **Connect database**.

![An empty Databases list with the Connect database button](/img/databases/00-databases-before.png)

### Database

Select **PostgreSQL**, then **Continue**.

![Step 1: pick the database engine](/img/databases/01-database.png)

### Location

Pick where the database runs. This decides which agent connects and which
fields the next steps ask for.

![Step 2: where the database runs and the agent that connects](/img/databases/02-location.png)

| Field | What to enter |
|---|---|
| **Hosting** | Kubernetes, Self-hosted, AWS RDS, Amazon Aurora, Google Cloud SQL or Azure Database for PostgreSQL |
| **Agent that connects** | For a managed database, choose **A cluster's database agent** or **A host agent** |
| **Cluster** | The cluster whose database agent connects. The wizard lists clusters whose agents have connected and confirms with **Database agent connected**. |
| **Agent** | For a host agent: the agent on the server, or one in its network |
| **Tenant** | Where the database's metrics and query statistics go |
| **Ingestion token** | Shown only when the cluster has no ingestion token secret for this tenant yet. Paste the tenant's ingestion token to create it. |

### Connection

Tell the agent how to reach the database.

![Step 3: endpoint, name, TLS and databases](/img/databases/03-connection.png)

| Field | What to enter |
|---|---|
| **Endpoint** | `host:port`, **as your applications connect to it**, for example `shop-pg.data.svc:5432` or the RDS endpoint. Using the same host name lets xScaler join your applications' database spans to this database. |
| **Name** | How the database appears in xScaler: lowercase letters, digits and `-`. Suggested from the endpoint. |
| **TLS** | **Require** for RDS, Aurora, Cloud SQL and Azure, and for any server that has TLS ([turn on SSL](#1d-turn-on-ssl-for-managed-databases) first). **Off** only for a self-hosted or in-cluster server without TLS. |
| **Environment** | Under **More options**. Optional. Defaults to the agent's environment. |
| **Connect to database** | The database the agent logs in to, where you created `pg_stat_statements` in Step 1 |
| **Databases to monitor** | Under **More options**. Optional. Leave empty to monitor every database on the server. |
| **Other names** | Under **More options**. Optional. Other host names applications use for it (Service aliases, a cluster endpoint), comma-separated. |

**Kubernetes only:**

| Field | What to enter |
|---|---|
| **Namespace** | Where the database's pods run. Defaults to the endpoint's namespace. |
| **Pod name prefix** | The database's pods are named `<prefix>-…`. Used for their CPU and memory from the Kubernetes integration. Defaults to the Service name; operators such as CloudNativePG name pods after the cluster instead. |
| **Monitor every member** | On for an HA cluster with numbered pods (`<prefix>-1`, `<prefix>-2`, …): the agent finds each member, primary and replicas, as they come and go. Off monitors the endpoint alone, for a database whose pods aren't numbered (a Deployment). |

**Self-hosted, with a host agent:**

| Field | What to enter |
|---|---|
| **The agent runs on the database server** | On when the agent is installed on the database server itself, as a package or in a Docker container there. The database's page then shows the server's CPU and memory from the agent's host metrics. It turns itself on for an endpoint such as `localhost`, `host.docker.internal` or the agent's own host name. Off for an agent on another machine, whose CPU isn't the database's. |

**Self-hosted, RDS, Aurora, Cloud SQL and Azure:**

| Field | What to enter |
|---|---|
| **Readers** | Optional, up to 15. Each read replica's own endpoint. They are grouped with this database as one cluster, named `<name>-1` (this endpoint) to `<name>-N`, each with its role. On **Aurora**, enter each instance's endpoint, not the cluster's reader endpoint, and use the writer's instance endpoint too, so a failover doesn't count one instance twice. |

### Monitoring user

Enter the user you created in Step 1 and its password.

![Step 4: the monitoring user, its password and the setup SQL](/img/databases/04-monitoring-user.png)

| Field | What to enter |
|---|---|
| **User** | `xscaler_monitor`, or the name you chose |
| **Password** | **Store in xscaler**: stored encrypted as an agent secret and sent only to the agent that connects. Or **Kubernetes Secret** (database agent only): see [Keep the password in Kubernetes](#keep-the-password-in-kubernetes). |

If you haven't run the setup SQL yet, copy it from this step: it matches your
hosting and the database you entered.

### Review

Choose what to collect, check the summary, and select **Connect database**.

![Step 5: what to collect and the summary](/img/databases/05-review.png)

| Option | What it adds |
|---|---|
| **Query analytics** | The **Queries** tab: every statement's calls, latency, rows and I/O from `pg_stat_statements`, and session samples every 15 seconds. Needs the extension from Step 1. On by default. |
| **Server logs** | Self-hosted, with **The agent runs on the database server** on. The **Logs** tab gets PostgreSQL's own log, and the **Events** tab its failed logins, refused connections, deadlocks, crashes and more. On by default: see [Server logs](#server-logs-self-hosted). For a database in Kubernetes, this line says what the cluster's node agents do. |

Under **Advanced**:

| Option | What it adds |
|---|---|
| **Query plans** | Plans for the top queries, from `EXPLAIN` as the monitoring user. Needs an extra grant: see [Query plans](#query-plans-optional). |
| **Table and index metrics** | Size, scans and vacuum per table and index. The number of series grows with your schema. |
| **Keep values in the server log** | See [Server logs](#server-logs-self-hosted). |

**Collector configuration** expands the exact configuration the agent will run,
if you want to review it.

![The collector configuration, expanded](/img/databases/05b-review-config.png)

### Verify

The wizard assigns the configuration to the agent and waits for it. The agent
picks it up within a minute, and the first data follows about a minute later.
Until then the lines show **The agent is applying the configuration…** and
**Waiting for the first data…**.

You are done when all three lines are ticked:

1. **Configuration assigned** to the agent
2. **Applied** by the agent
3. **Receiving data**

![Step 6: connected and receiving data](/img/databases/06-verify.png)

Select **Open** to go to the database's page.

---

## Step 4: Check the data

The database is now in the **Databases** list.

![The Databases list with shop-pg connected](/img/databases/07-databases-list.png)

Its page opens on **Overview**:

![The shop-pg Overview tab](/img/databases/08-instance-overview.png)

**Queries** lists the data statements `pg_stat_statements` has recorded:
`SELECT`, `INSERT`, `UPDATE`, `DELETE` and `MERGE`. A statement appears after it
has run while the agent was collecting, so a quiet database may take a few
minutes to fill it.

`BEGIN`, `COMMIT` and other statements count in the database's calls but aren't
listed, because PostgreSQL keeps their text verbatim, passwords included. So
the rows can add up to less than the calls above them.

![The shop-pg Queries tab](/img/databases/09-instance-queries.png)

:::note[CPU and memory]
- **Kubernetes:** the Kubernetes integration's container metrics for the pods
  you named in **Pod name prefix**.
- **Self-hosted:** the server's, from the host agent's host metrics, when
  **The agent runs on the database server** is on.
- **RDS, Aurora, Cloud SQL and Azure:** they need a cloud integration, which
  isn't available yet, so those cards stay empty.
:::

---

## Options

### Server logs (self-hosted)

With the agent on the database server, it can read PostgreSQL's log files. The
database's **Logs** tab then shows the server's log, and its **Events** tab adds
what the log records, at the second the server logged it (or as the minute it
fell in, when a window holds more event lines than the tab reads):

| Event | From the log line |
|---|---|
| **AuthenticationFailed** | `password authentication failed`, `no pg_hba.conf entry`, a login as a role that doesn't exist |
| **ConnectionsRefused** | `sorry, too many clients already` |
| **Deadlock** | `deadlock detected`, on its database |
| **SlowLockWait** | `still waiting for … after … ms` (needs `log_lock_waits`) |
| **CheckpointsTooFrequent** | `checkpoints are occurring too frequently` |
| **BackendCrashed**, **CrashRecovery** | a server process killed, and the recovery after it |
| **OutOfMemory** | `out of memory` |
| **ShutdownRequested** | a smart, fast or immediate shutdown request |

Counts are every line in each minute. The events are matched on PostgreSQL's
English messages, so a server with `lc_messages` set to another language reports
none of them.

There is nothing to fill in for them. After the first data, **Verify** reads
PostgreSQL's own logging settings through the monitoring user (`log_destination`,
`logging_collector`, `log_directory`, `log_filename`, `log_line_prefix` and
`log_timezone`), and turns the reader on with what they say:

- **Format:** JSON when PostgreSQL writes `jsonlog` (PostgreSQL 15 or later), else
  its text log with the packages' line prefix (`%m [%p] ` upstream and on RHEL,
  `%m [%p] %q%u@%d ` on Debian and Ubuntu).
- **Files:** the logging collector's files, or on Debian and Ubuntu with the
  collector off, the file `pg_ctlcluster` writes, such as
  `/var/log/postgresql/postgresql-15-main.log`.
- **Time zone:** `log_timezone`. PostgreSQL writes each time with only the
  zone's abbreviation (`IST`, `EST`), which alone could mean more than one zone;
  read in the server's zone, every line is at its exact instant, across daylight
  saving changes too, and the portal shows it in whatever time zone you view it
  in. If the server's zone changes later, the **Logs** tab says so; connect the
  database again to pick it up.

Verify shows what it found, for example *Server logs on: text,
/var/log/postgresql/postgresql-15-main.log, times in Asia/Kolkata*. When the
setup is one the agent can't read (a `csvlog`-only server, a custom
`log_line_prefix`, or a log that goes to the journal), it says what to change.

**Keep values in the server log** (under **Advanced**) is off by default. The
agent then replaces string and number literals, bound parameters, and the
values PostgreSQL quotes in errors (`Key (email)=(…)`, `Failing row contains
(…)`) with `?` before anything leaves the server. Turn it on only if your
policy allows statement values in your logs.

**The agent must be able to read the files.** It runs as its own user, so
deploy it with **Database monitoring → A PostgreSQL server runs on this host**
ticked (the install command's `--read-logs`). For an agent already installed,
run its install command again with `--read-logs` and the directory:

```bash
curl -fsSL https://get.xscalerlabs.com/install.sh | sh -s -- \
  --token <enrollment-token> --read-logs /var/log/postgresql
```

On Linux the agent's user joins the group of the log files (`adm` on Debian and
Ubuntu); in Docker the directory is mounted read-only. If PostgreSQL itself runs
in a container, write its log to a directory mounted from the server, at the
same path in PostgreSQL's container (`logging_collector = on`, `log_directory`
on the mount), and give the agent that directory.

Worth having in PostgreSQL's own settings, for slow statements, lock waits and
checkpoints in the log:

```sql
ALTER SYSTEM SET log_min_duration_statement = '1s';
ALTER SYSTEM SET log_lock_waits = on;
ALTER SYSTEM SET log_checkpoints = on;
ALTER SYSTEM SET log_autovacuum_min_duration = '1min';
SELECT pg_reload_conf();
```

The agent starts at the end of the files, so lines from before you connected
aren't sent. It remembers where it was (in Docker, for as long as its
container exists), so the agent restarting or picking up new configuration
doesn't lose lines written meanwhile.

### Server logs in Kubernetes

A database in Kubernetes needs nothing in the wizard: the Kubernetes
integration's node agents read its pods' logs, as **Fleet → Deploy agent** sets
them under **Database monitoring**. With **Read PostgreSQL server logs from pods**
on (the default), they read PostgreSQL containers, those named `postgres` or
`postgresql` (the official image's usual name, CloudNativePG's, Zalando's and
Bitnami's), apart from the rest:

- It joins each entry's `DETAIL`, `HINT` and `STATEMENT` lines to the entry, and
  reads its level, session, user and database. CloudNativePG's JSON lines are
  read the same way.
- It replaces values with `?` before the lines leave the node, as above, unless
  **Keep values in the logs** is ticked.
- Each line keeps the time the container runtime gave it: exact, in UTC, to the
  nanosecond, so the server's `log_timezone` doesn't matter.

The database's **Logs** tab shows its pods' lines, and its **Events** tab adds
the events above from them.

The wizard's **Server logs** line says what the cluster's node agents do. A
cluster deployed before this option existed gets it when you run **Deploy
agent** for the cluster again, which updates the node agents' configuration.

:::note[Managed databases]
Logs from RDS, Aurora, Cloud SQL and Azure need a cloud integration, which
isn't available yet.
:::

### Query plans (optional)

**Query plans** runs `EXPLAIN` on the top queries as the monitoring user. That
needs read access to the tables the queries touch, so it is off unless you grant
it (PostgreSQL 14 or later):

```sql
GRANT pg_read_all_data TO xscaler_monitor;
-- Clears the statistics of xscaler_monitor's own queries (no one else's), so plans skip them.
SELECT pg_stat_statements_reset('xscaler_monitor'::regrole);
```

The agent never runs `EXPLAIN` on its own monitoring queries. On a database it
already monitored, though, `pg_stat_statements` still holds those queries from
before, and after each agent restart the agent would try them once, leaving
an `ERROR` in the server log. The reset clears only the monitoring user's
entries; Query analytics leaves that user's statements out anyway.

:::danger[This grant reads every table]
`pg_read_all_data` lets the monitoring user `SELECT` from every table, view and
sequence. xScaler only runs `EXPLAIN` with it, but grant it only if your security
policy allows a monitoring user that broad.
:::

### Keep the password in Kubernetes

With a cluster's database agent, the password can stay in your cluster instead
of in xScaler:

1. Create a Secret in the agent's namespace:

   ```bash
   kubectl create secret generic shop-pg-monitor \
     --namespace xscaler \
     --from-literal=password='<password>'
   ```

2. Mount it in the database agent. Add it to the chart's values:

   ```yaml
   dbAgent:
     enabled: true
     credentials:
       - name: shop-pg              # lowercase letters, digits and '-'
         secretName: shop-pg-monitor
         key: password              # optional, default "password"
   ```

   and upgrade the release with those values. The agent mounts the key read-only
   at `/etc/xscaler/db/shop-pg/password` and reports the credential's name.

3. In the wizard's **Monitoring user** step, choose **Kubernetes Secret** and pick
   the credential (`shop-pg`). xScaler never sees the password.

### Change a connected database

Run **Connect database** again with the same **Name**. The review warns that the
database is already connected, and **Update database** replaces its
configuration (and its password, if stored in xScaler).

---

## Troubleshooting

When the agent reports an error, **Verify** shows it with advice. The common ones:

| Error contains | Cause | Fix |
|---|---|---|
| `SSL is not enabled on the server` | **TLS** is **Require** but the server has no TLS | Turn on SSL on the server ([1d](#1d-turn-on-ssl-for-managed-databases) for managed databases), or for a self-hosted server without TLS, connect again with **TLS** set to **Off** |
| `certificate`, `x509` or `tls:` | The TLS handshake failed | Check the server's certificate, or set **TLS** to **Off** if the server doesn't use TLS |
| `password authentication failed` | The password was refused | Check the user exists with that password (Step 1b), or the password in the Kubernetes Secret |
| `no pg_hba.conf entry` | The server refuses the agent's address | Allow it in `pg_hba.conf`, or the managed service's network rules (Step 1c) |
| `database "…" does not exist` | Wrong **Connect to database** | Enter an existing database |
| `pg_stat_statements` … `does not exist` or `must be loaded` | The extension isn't loaded or created | Load it in `shared_preload_libraries` and run `CREATE EXTENSION` in the **Connect to database** (Step 1a, 1b) |
| `permission denied` | The monitoring user lacks a privilege | `GRANT pg_monitor TO xscaler_monitor;` |
| `no such host`, `connection refused`, `i/o timeout` | The agent can't reach the endpoint | Check the host and port, and the network rules between the agent and the database (Step 1c) |

**Location says "No database agent has connected from this cluster yet".** The
database agent isn't running in that cluster, or the cluster name differs from
the one the agent reports. Turn it on
([Step 2](#kubernetes-turn-on-the-database-agent)) and check its cluster in
**Fleet → Agents**.

**Verify stays on "Waiting for the agent to connect and pick up the
configuration".** The agent is offline. Check it in **Fleet → Agents**.

**Verify says "The agent rejected the configuration".** The message after it
says why. Fix the field it names and connect again with the same name.

**Verify says "No data after 10 minutes".** The agent applied the configuration
but can't collect. Check that it can reach the endpoint (Step 1c) and that the
monitoring user can log in, with the `psql` check from Step 1c.

**Connected, but Queries is empty.** Query analytics may be off (run Connect
again with it on), or the database hasn't run any statements yet. On Azure,
check that the `pg_stat_statements.track` server parameter is `TOP`
([Step 1a](#1a-load-pg_stat_statements)). Check as the
monitoring user, in the **Connect to database**:

```sql
SELECT count(*) FROM pg_stat_statements;
```
