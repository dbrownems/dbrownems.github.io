---
title: Power BI Connecting to a SQL Server Read-Only Replica
date: 2026-06-12 12:55:00 -0500
categories: [SQL Server, Availability Groups]
tags: [power-bi, availability-groups, read-only-routing, application-intent, multisubnetfailover, power-query, on-prem-data-gateway, extended-events]
---

You have a SQL Server [Always On Availability Group][ag-overview], and
you'd like your Power BI model refreshes and DirectQuery to hit a readable secondary
instead of pounding the primary. The "right" thing to do is to connect
with `ApplicationIntent=ReadOnly` so the AG listener routes the
connection to a read-only replica via [read-only routing][ro-routing].
The question is: how do you actually get the Power BI / Power Query
stack to send `ApplicationIntent=ReadOnly` on its connection?

Short answer: **two options**, and neither of them is a property of the
Fabric/Power BI *connection* object. Both of them live in the **Power
Query (M) expression** of the model itself, which means the same shared
Fabric connection can be used by many models with different read/write
intents.

## Option 1 — Connect directly to the read-only replica

The simplest option is to just point `Sql.Database` at a instance hosting a readable replica. 
No special connection options needed:

```m
let
    Source = Sql.Databases("sql-secondary-01.contoso.com"),
    db     = Source{[Name="SalesDW"]}[Data],
    fact   = db{[Schema="dbo", Item="FactSales"]}[Data]
in
    fact
```

This works, but it bypasses the AG listener entirely. If that secondary
goes down  your model is broken until someone edits
the M. It also doesn't get you any of the niceties of `ApplicationIntent`
— SQL Server doesn't know this connection "wants" to be read-only, so
if the primary replica fails over to your target node you'll be connecting
to the primary instead of a readable replica.

## Option 2 — Use `MultiSubnetFailover=true` against the listener

This is the option most people actually want. Power Query's
[`Sql.Database` / `Sql.Databases`][sql-database-m] accepts a
`MultiSubnetFailover` option, and **enabling it causes Power Query to
add `ApplicationIntent=ReadOnly` to the underlying connection string as
well.** That triggers read-only routing on the AG listener and you land
on a secondary.

In Power BI Desktop you flip this with a toggle in the **SQL Server
database** connector's advanced options — the *Enable SQL Server
Failover support* checkbox:

![Enable SQL Server Failover support checkbox in the Power BI Desktop SQL Server database connector dialog](/assets/img/posts/power-bi-connecting-to-sql-server-read-only-replica/enable-sql-server-failover-support.png)

Toggling it produces an M expression like this:

```m
let
    Source = Sql.Databases("ag-listener.contoso.com", [MultiSubnetFailover=true]),
    db     = Source{[Name="SalesDW"]}[Data],
    fact   = db{[Schema="dbo", Item="FactSales"]}[Data]
in
    fact
```

Two things worth calling out:

1. **It's a Power Query setting, not a Fabric/Power BI connection
   setting.** A single shared Fabric connection (with credentials,
   gateway, privacy level, etc.) can be reused across many models, and
   each model independently chooses whether to ask for read-only intent
   by way of its M expression. You don't need a "read-only copy" of the
   connection.
2. **It only takes effect at the M level.** If your model has multiple
   queries hitting the same server, each `Sql.Database(s)` call decides
   for itself. Sharing a `Source` step (the typical pattern from the
   Desktop UI) keeps them consistent.

> If your AG listener isn't actually multi-subnet, that's fine —
> `MultiSubnetFailover=true` is harmless on a single-subnet listener.
> The reason you're flipping it here is the side-effect that it also
> sets `ApplicationIntent=ReadOnly`, not because you need the failover
> behavior itself.
{: .prompt-info }

> `ApplicationIntent=ReadOnly` on its own does nothing unless the AG
> has [read-only routing][ro-routing] configured. Each replica needs a
> `READ_ONLY_ROUTING_URL`, and the current primary needs a
> `READ_ONLY_ROUTING_LIST` that names the secondaries you want
> read-only traffic redirected to. If that's not set up, the connection
> just lands on the primary and your refresh runs there — silently,
> with no error. See [Configure read-only routing for an availability
> group][ro-routing-config] for the full procedure, then verify with
> the XE session below.
{: .prompt-warning }

A minimal routing setup looks like this — run on the primary, once per
replica:

```sql
ALTER AVAILABILITY GROUP [AG1]
MODIFY REPLICA ON 'NODE1'
WITH (SECONDARY_ROLE (READ_ONLY_ROUTING_URL = 'TCP://node1.contoso.com:1433'));

ALTER AVAILABILITY GROUP [AG1]
MODIFY REPLICA ON 'NODE2'
WITH (SECONDARY_ROLE (READ_ONLY_ROUTING_URL = 'TCP://node2.contoso.com:1433'));

-- Routing list on each replica, applied while it is primary:
ALTER AVAILABILITY GROUP [AG1]
MODIFY REPLICA ON 'NODE1'
WITH (PRIMARY_ROLE (READ_ONLY_ROUTING_LIST = ('NODE2','NODE1')));

ALTER AVAILABILITY GROUP [AG1]
MODIFY REPLICA ON 'NODE2'
WITH (PRIMARY_ROLE (READ_ONLY_ROUTING_LIST = ('NODE1','NODE2')));
```

## Verifying it actually worked

Trust but verify. SQL Server doesn't expose `ApplicationIntent` in any
of the obvious places — not in `sys.dm_exec_sessions`, not in
`sys.dm_exec_connections`, and not even in the `options_text` of the
`sqlserver.login` Extended Event (I checked — that field has the SET
options, not the login packet's app-intent flag).

What *does* expose it, reliably, on **every login — even on a standalone
non-AG instance** — is the `sqlserver.hadr_read_only_route_preconditions`
Extended Event, which has a `ReadOnlyIntent` boolean field. The engine
fires this event during login regardless of whether the instance is in
an AG, because the routing precondition check runs unconditionally.

Set up a tiny [ring-buffer][xe-targets] XE session:

```sql
CREATE EVENT SESSION [capture_appintent] ON SERVER
ADD EVENT sqlserver.hadr_read_only_route_preconditions
(
    ACTION (sqlserver.client_app_name,
            sqlserver.client_hostname,
            sqlserver.session_id,
            sqlserver.server_principal_name)
)
ADD TARGET package0.ring_buffer (SET max_memory = 4096)
WITH (STARTUP_STATE = ON, MAX_DISPATCH_LATENCY = 1 SECONDS);

ALTER EVENT SESSION [capture_appintent] ON SERVER STATE = START;
```

Then refresh your model and read the buffer:

```sql
SELECT
    n.value('(@timestamp)[1]','datetime2')                                AS ts,
    n.value('(action[@name="client_app_name"]/value)[1]','nvarchar(200)') AS app,
    n.value('(action[@name="session_id"]/value)[1]','int')                AS spid,
    n.value('(data[@name="ReadOnlyIntent"]/value)[1]','nvarchar(10)')     AS read_only_intent
FROM (
    SELECT CAST(xet.target_data AS xml) AS x
    FROM sys.dm_xe_session_targets xet
    JOIN sys.dm_xe_sessions xe ON xe.address = xet.event_session_address
    WHERE xe.name = 'capture_appintent'
) t
CROSS APPLY x.nodes('/RingBufferTarget/event') AS e(n)
ORDER BY ts DESC;
```

Refresh the model from Power BI Desktop, and refresh again from the
Power BI Service via an On-prem Data Gateway. Both refreshes show up in
the ring buffer. With `MultiSubnetFailover=true` set in the M, the
`read_only_intent` column reads **`true`** for both. Without it, both
read `false`.

![Extended Events query results showing Mashup Engine connections with read_only_intent = true alongside other client connections with false](/assets/img/posts/power-bi-connecting-to-sql-server-read-only-replica/xe-mashup-readonly-intent.png)

Note in the screenshot above how the Power Query / Mashup Engine rows
(SPIDs 70 and 77) come in with `read_only_intent = true`, while
SSMS, Report Server, and a non-readonly `RSPowerBI` connection on the
same server all show `false`. That's exactly what you want to see when
the M expression has `MultiSubnetFailover=true`.

Sanity check from PowerShell, using `SqlClient` directly:

```powershell
$cs = "Server=localhost;Integrated Security=SSPI;Encrypt=False;" +
      "Application Name=DavidTest_RO;ApplicationIntent=ReadOnly"
$c = New-Object System.Data.SqlClient.SqlConnection $cs
$c.Open()
$c.Close()
```

Then re-run the SELECT above — you'll see a row for `DavidTest_RO` with
`read_only_intent = true`.

## What I'd actually do

- For production reports that should never write: use Option 2
  (`MultiSubnetFailover=true` against the AG listener). It's stable
  across replica failovers, it gets you read-only routing for free, and
  it doesn't bake a specific server name into your model.
- Verify it once with the XE session above so you *know* the connection
  arrives at the engine with `ApplicationIntent=ReadOnly`. If the
  precondition check shows `false`, the M change didn't take effect
  (often because a copy/paste created two `Sql.Database` calls and only
  one has the option).
- Don't try to do this from the Fabric/Power BI shared connection —
  there is no UI knob there for read-only intent. It's an M-level
  decision per model.

[ro-routing]: https://learn.microsoft.com/sql/database-engine/availability-groups/windows/listeners-client-connectivity-application-failover#read-only-routing
[ro-routing-config]: https://learn.microsoft.com/sql/database-engine/availability-groups/windows/configure-read-only-routing-for-an-availability-group-sql-server
[ag-overview]: https://learn.microsoft.com/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server
[sql-database-m]: https://learn.microsoft.com/powerquery-m/sql-database
[xe-targets]: https://learn.microsoft.com/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server
