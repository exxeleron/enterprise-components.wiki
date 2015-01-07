### Setting up monitor services

`monitor` is simply capturing information about the system that is useful for the
administrators. Data provided by the `monitor` cannot be accessed directly, it is pushed to
subscribers. From interface point of view, `monitor` works in a similar way as `tickHF` component:

- It provides publish-subscribe functionality to allow subscription
- It keeps an empty data model to inform subscribers about the format of published tables
- It is journaling captured data to provide fallback after restart of subscribers

The recommended component for subscribing and storing this kind of information is `rdb` and `hdb`.

`monitor`, together with other components (`admin.rdb`, `admin.hdb`, and `admin.accessPoint`)
dedicated for technical (non-business) type of information, is usually located in the namespace
`admin` in `system.cfg` configuration file.

More information on the `monitor` process itself and internal table descriptions can be found in
Enterprise Components 3.0 Developers' Documentation (Monitor->monitor.q).

### Example monitoring setup (integration of monitor, rdb, hdb, and accessPoint components)

```cfg
# add to system.cfg

[group:admin]
  [[admin.monitor]]
    command = "q monitor.q"
    type = q:monitor/monitor
    port = ${basePort} + 60
    cfg.procMaskList = ALL
    cfg.monitorStatusPublishing = FALSE
    cfg.eventDir = ${KDB_ROOT_PATH}/data/shared/events/monitor_transfer/events/

  [[admin.rdb]]
    command = "q rdb.q"
    libs = queries/queries
    type = q:rdb/rdb
    port = ${basePort} + 61

  [[admin.hdb]]
    command = "q hdb.q"
    type = q:hdb/hdb
    port = ${basePort} + 62

  [[admin.ap]]
    command = "q accessPoint.q"
    type = q:accessPoint/accessPoint
    port = ${basePort} + 63
    cfg.serverAux = admin.rdb, admin.hdb, core.rdb, core.hdb
```

```cfg
# add to dataflow.cfg

[template:adminTable]
    modelSrc = admin.monitor

    [[admin.monitor]]
    frequency = 10000

    [[admin.rdb]]
    subSrc = admin.monitor
    hdbConn = admin.hdb

    [[admin.hdb]]

[template:adminStatsTable]
    modelSrc = admin.monitor

    [[admin.monitor]]

    [[admin.rdb]]
    subSrc = admin.monitor
    hdbConn = admin.hdb

    [[admin.hdb]]

[sysTable:sysStatus]
    template = adminTable

[sysTable:sysConnStatus]
    template = adminTable

[sysTable:sysLogStatus]
    template = adminTable

[sysTable:sysResUsageFromQ]
    template = adminTable

[sysTable:sysResUsageFromOs]
    template = adminTable

[sysTable:sysEvent]
    template = adminTable
  
[sysTable:sysHdbSummary]
    template = adminStatsTable
  
    [[admin.monitor]]
    execTime = 03:00:00
    hdbProcList = core.hdb,admin.hdb
  
[sysTable:sysHdbStats]
   template = adminStatsTable

    [[admin.monitor]]
    execTime = 03:00:00
    hdbProcList = core.hdb,admin.hdb
  
[sysTable:sysKdbLicSummary]
    template = adminStatsTable

    [[admin.monitor]]
    execTime = 03:00:00
  
[sysTable:sysFuncSummary]
    template = adminStatsTable

    [[admin.monitor]]
    execTime = 03:00:00
    procList = access.ap
    procNs = .demo
```

Having defined `sysTable` in `dataflow.cfg` file as presented above, `admin.accessPoint` must load
code querying admin components for `sysStatus` table. For example:

```
/F/ get current sysStatus
/E/ .admin.getSysStatus[]
.admin.getSysStatus:{[]
  .hnd.h[`admin.rdb]"select by sym from sysStatus"
  };
```

> **Note:**
> 
> `admin.accessPoint` has to be configured with proper connections in `cfg.serverAux` variable in
> `system.cfg` file. For more details please refer to proper `qsd` files’ in-code documentation.

