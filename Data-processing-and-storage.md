1. In-memory database (`rdb`)
    - allows configuration of subscription and end-of-day process
    - performs auto re-subscription and auto reconnection mechanism to `tickHF` and `tickLF`
1. Historical database (`hdb`)
1. End-of-day processing (`eodMng`):
    - provides mechanism for hdb data synchronization between different machines
    - allows hdb housekeeping via predefined plugins (deletion, compression, conflation)
    - exposes API for defining custom plugins
1. Stream-based data processing (`stream`):
    - allows on the fly data processing published via `tickHF`
    - provides access to derived data via `accessPoint`
    - allows storing derived data in `rdb`/`hdb`
    - facilitates quick recovery after restart
    - performs journal rollover at end-of-day