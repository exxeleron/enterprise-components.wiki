1. Process Management Tool (`yak`):
    - manages (starts/stops/restarts) different type of processes
    - manages group of processes (aligned with resolved dependency order)
    - provides convenient access to process status and detailed process information
    - offers robust configuration mechanism
    - delivers bootstrapping for managed processes
    - allows interrupting managed processes (UNIX only)
    - supports custom pager/viewer for log files, standard output, and standard error
    - provides top-like functionality
1. Housekeeping (`hk`)
    - performs system artifacts cleaning (compress and delete actions)
    - integrated into Enterprise Components deployment structure (no cron dependencies for execution
      scheduling)
