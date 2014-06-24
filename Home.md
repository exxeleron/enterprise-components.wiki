## Enterprise Components

[**Download DemoSystem**](https://github.com/exxeleron/enterprise-components/releases)

## [Tutorial](../tree/master/tutorial)
- [Installation](../tree/master/tutorial/Installation.md)
- [Troubleshooting](../tree/master/tutorial/Troubleshooting_linux.md)
- [Lesson 1](../tree/master/tutorial/Lesson01/) - basic system
- [Lesson 2](../tree/master/tutorial/Lesson02/) - adding `quote` table 
- [Lesson 3](../tree/master/tutorial/Lesson03/) - storing data in `hdb`
- [Lesson 4](../tree/master/tutorial/Lesson04/) - user queries
- [Lesson 5](../tree/master/tutorial/Lesson05/) - authentication and authorization

## Code
- [Coding guidelines](../wiki/Exxeleron-q-coding-conventions) - brief introduction
- [API](../wiki/Documenting-q-code) - documenting q code

## Usage

- [Overview](../wiki/Overview)
- [High level system architecture](../wiki/High-level-system-architecture)
- [Functional Components](../wiki/Functional-Components)
  - [Data entry points](../wiki/Data-entry-points)
  - [Data distribution](../wiki/Data-distribution)
  - [Data processing and storage](../wiki/Data-processing-and-storage)
  - [Data access](../wiki/Data-access)
  - [System maintenance](../wiki/System-maintenance)
  - [Monitor server](../wiki/Monitor-server)
- [Common tasks](../wiki/Common-tasks)
  - [Configuration system for Enterprise Components](../wiki/Configuration-system-for-Enterprise-Components)
    - [Overview of the configuration concept](../wiki/Overview-of-the-configuration-concept)
    - [Understanding configuration file (`*.cfg`) and `qsd` file (`*.qsd`) correlation](../wiki/Understanding-configuration-file-(*.cfg)-and-qsd-file-(*.qsd)-correlation)
    - [Available data types](../wiki/Available-data-types)
  - [Managing system structure (system.cfg)](../wiki/Managing-system-structure-(system.cfg))
  - [Working with data models (dataflow.cfg)](../wiki/Working-with-data-models-(dataflow.cfg))
  - [User access and security settings (access.cfg)](../wiki/User-access-and-security-settings-(access.cfg))
    - [Security model description](../wiki/Security-model-description)
    - [Adding new user query](../wiki/Adding-new-user-query)
    - [Generating user password](../wiki/Generating-user-password)
    - [Configuring users and/or groups](../wiki/Configuring-users-and-or-groups)
    - [Refreshing permissions’ settings](../wiki/Refreshing-permissions%E2%80%99-settings)
  - [Historical data recovery from the journal files](../wiki/Historical-data-recovery-from-the-journal-files)
- [Best practices](../wiki/Best-practices)
  - [Setting up monitor services](../wiki/Setting-up-monitor-services)
  - [Logging in Enterprise Components](../wiki/Logging-in-Enterprise-Components)
  - [Artifact housekeeping](../wiki/Artifact-housekeeping)
  - [End of day procedure and eodMng configuration](../wiki/End-of-day-procedure-and-eodMng-configuration)
    - [Testing the end-of-day procedure](../wiki/Testing-the-end-of-day-procedure)
    - [hdb housekeeping](../wiki/hdb-housekeeping)
    - [hdb synchronization](../wiki/hdb-synchronization)
  - [Using sync.cfg](../wiki/Using-sync.cfg)
  - [Setup system in UTC or local time](../wiki/Setup-system-in-UTC-or-local-time)
