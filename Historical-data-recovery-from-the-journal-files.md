In case of end-of-day failure on the `rdb` component, data that is captured from `tickHF` and
`tickLF` can be recovered from the journal files and later stored in the `hdb`. Historical data can
be recovered manually using batch script `rdb/replay.q`. This script provides:

- Data replay from `tickHF` and `tickLF` journals according to the `dataflow.cfg` configuration for
  given `rdb` process and date – replay detects which tables and from which sources (`tickHF` or
  `tickLF`) should be recovered. Data will be replayed from `tickHF` journals for the date given to
  the replay process. Data from `tickLF` will be loaded from the journals that are matching or are
  closest to the input date. Please note that corrupted journal files’ data can be recovered only
  partially.
- Executing before-end-of-day plugins that are defined for given `rdb` instance – all plugins
  configured with `libs` field in `system.cfg` will be loaded into the replay process but only
  `.rdb.plug.beforeEod` will be executed before storing data on disk
- Storing replayed data to disk and reloading proper `hdb` process

> **Note:**
>
> Please note that restored data will be loaded first into memory and
> then stored to disk. There is no data appending to the existing
> partition, data is always overwritten.

Following steps are required to configured and run replay process:

1. Add replay batch process to the system.cfg:

    ```
    [[batch.admin_replay]]
      type = b:rdb/replay
      uFile = NULL
      uOpt = NULL
      port = 0
      command = "q replay.q".
    ```
1. Run manually `batch.admin_replay` with command line parameters:

    ```bash
    $ yak start batch.admin_replay -a "-date 2012.08.07 -rdb core.rdb"
    ```
  where:
  - date - date for which data should be recover
  - rdb - name of the rdb process for which dataflow.cfg configuration and plugins should be used
