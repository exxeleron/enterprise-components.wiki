User queries are the main interfaces users can interact with. Those interfaces are defined using q
language on `accessPoint` components.

Simple definition of a user query is presented in the table below. 

> **Note:**
> 
> Please be aware that code below is only an example and is not optimized for execution time. For more
> implementation details, please see Q For Mortals: A Tutorial in Q Programming by Jeffry A. Borror.

```
+-------------------------------------------+----------------------------------------------------------------------------------------+
| Code                                      | Description                                                                            |
+-------------------------------------------+----------------------------------------------------------------------------------------+
| .demo.quoteAndTrade:{[date;stime;etime]   | Define a new function in namespace demo. Function accepts three arguments: date, and a |
|                                           | time range (stime; etime). This function fetches all entries from quotes and trades    |
|                                           | tables meeting given constraints                                                       |
|-------------------------------------------|----------------------------------------------------------------------------------------|
|   hnd:.hnd.h[`core.rdb];                  | Fetch connection handle to service named core.rdb
|
|-------------------------------------------|----------------------------------------------------------------------------------------|
|   w:(within ;`time;(,;stime;etime));      | Build helper where clause. If supplied function argument date is smaller than current  |
|   if[date<.z.d;                           | date, switch connection handle to service named core.hdb.                              |
|     w:((=;`date;date);w);                 |                                                                                        |
|     hnd:.hnd.h[`core.hdb]];               |                                                                                        |
|-------------------------------------------|----------------------------------------------------------------------------------------|
|   t:hnd(?;`trade;enlist w;0b;());         | Fetch table trade content                                                              |
|-------------------------------------------|----------------------------------------------------------------------------------------|
|   q:update `g#sym, `s#time from `time`sym | Fetch table quote content                                                              |
|      xasc hnd(?;`quote;enlist w;0b;());   |                                                                                        |
|-------------------------------------------|----------------------------------------------------------------------------------------|
|  :aj[`sym`time;t;q];                      | Return combined result                                                                 |
| };                                        |                                                                                        |
+-------------------------------------------+----------------------------------------------------------------------------------------+
```

After saving to a file (for example `demoQuery.q`), newly defined function can be loaded on
`accessPoint` instance when configured with proper `libs` value in `system.cfg`:

```
  libs = demoQuery
  command = "q accessPoint.q"
```

Access to the newly defined interface should be granted as described in section
[Configuring users and/or group](../wiki/Configuring-users-and-or-groups).

Next: [Generating user password](../wiki/Generating-user-password)
