End-of-day is a procedure – executed at midnight – responsible for journal files rollover and data
storing from real time database (`rdb`) to historical database (`hdb`).

`eodMng` is a service that performs housekeeping jobs on `hdb` and synchronizes databases across
multiple hosts. `eodMng` logic is executed after end-of-day process finishes. For a detailed
description please refer to Enterprise Components 3.0 Developers' Documentation
(EodMng->eodMng.q).

Following sections describe end-of-day procedure in more detail:

- [Testing the end-of-day procedure](../wiki/Testing-the-end-of-day-procedure)
- [hdb housekeeping](../wiki/hdb-housekeeping)
- [hdb synchronization](../wiki/hdb-synchronization)
