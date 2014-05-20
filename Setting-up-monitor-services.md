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

```
+---------------------------------------------+----------------------------------------------|
| Configuration                               | Description                                  |
+---------------------------------------------+----------------------------------------------+
| [sysTable:sysStatus]                        | Table model is defined in the admin.monitor  |
|   modelSrc = admin.monitor                  | process                                      |
|---------------------------------------------|----------------------------------------------|
|   [[admin.monitor]]                         | Frequency of updates to the sysStatus table  |
|     frequency = 10000                       |                                              |
|---------------------------------------------|----------------------------------------------|
|   [[admin.rdb]]                             | Query/command checks are strict by default   |
|     serverSrc = admin.monitor               |                                              |
|     eodPath = ${EC_SYS_PATH}/data/admin.hdb |                                              |
|     hdbConn = admin.hdb                     |                                              |
|---------------------------------------------|----------------------------------------------|
| [technicalUser:tu]                          | Settings specific to admin.rdb service       |
|   pass = 0x54mp13P455                       | (like source of data, path for tables‘ data  |
|   usergroups = admin                        | storage, name of hdb service)                |
+---------------------------------------------+----------------------------------------------+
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
> `system.cfg` file. For more details please refer to proper `qsd` files’ documentation in
> Enterprise Components 3.0 Developers' Documentation (AccessPoint->accessPoint.qsd).  (**TODO -> 
> link it**)
