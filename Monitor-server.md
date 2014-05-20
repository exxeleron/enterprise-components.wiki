1. Server monitoring tool
    - allows capturing various information about system state, inter-process communication state,
      system events (like initialization of each component, subscription, journal replay), OS
      resources usage
    - publishes data in `tickHF` protocol - can be stored in `rdb` and `hdb` for later analysis or
      processed in any `tickHF` protocol-compatible tool e.g. stream process
