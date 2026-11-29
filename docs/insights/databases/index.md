---
id: databases
title: Database monitoring
sidebar_label: Overview
slug: /insights/databases
---

# Database monitoring

Database monitoring watches your PostgreSQL servers from the inside: their
connections, throughput, storage, replication and maintenance, and every
statement they run. Open **Insights → Databases**.

![The Databases list with one connected instance](/img/databases/07-databases-list.png)

---

## What you get

Each connected database has its own page with three tabs:

| Tab | What it shows |
|---|---|
| **Overview** | Calls, mean latency, execution time, connection saturation, replication lag and CPU; the top queries and the clients that call the database |
| **Infrastructure** | Database load (active sessions by wait), storage and WAL, connections, transactions and cache hit ratio, locks, replication and slots, checkpoints, vacuum and wraparound; CPU and memory for databases in Kubernetes |
| **Queries** | Every statement from `pg_stat_statements` with its calls, latency, rows and I/O, and a detail panel per query |

The Databases list ranks every instance by calls, execution time and latency, so
the one that needs attention is at the top.

---

## How it works

```mermaid
flowchart LR
  subgraph net["Your network"]
    DB[("PostgreSQL")]
    A["xscaler agent<br/>(database agent or host agent)"]
  end
  P["xScaler portal<br/>Connect database"]
  X["xScaler<br/>metrics and logs"]

  P -- "configuration over OpAMP" --> A
  A -- "reads statistics views<br/>as a read-only user" --> DB
  A -- "metrics and query statistics" --> X
```

1. An xscaler agent that can reach the database does the work. In Kubernetes it
   is the **database agent**, an optional part of the `xscaler-agent` chart. On a
   VM it is the **host agent** you already run there.
2. You describe the database once in **Connect database**. The portal turns it
   into a collector configuration and pushes it to that agent.
3. The agent logs in as a **read-only monitoring user**, reads PostgreSQL's
   statistics views, and sends metrics and query statistics to your tenant.

Nothing is installed on the database itself. The agent reads statistics, not
your table data, unless you turn on query plans (see
[Query plans](/insights/databases/connect#query-plans-optional)).

---

## Supported databases

| Engine | Hosting |
|---|---|
| PostgreSQL | Kubernetes (an operator, a StatefulSet or a chart), self-hosted VM or bare metal, AWS RDS, Amazon Aurora, Google Cloud SQL, Azure Database for PostgreSQL (Flexible Server) |

MySQL and other engines are listed in the wizard but not available yet.

---

## Next step

[Connect a database](/insights/databases/connect) walks through the whole setup,
from the database-side SQL to the first data.
