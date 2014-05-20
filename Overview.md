Enterprise Components consist of two main packages: the core components and the toolkit.

## Core Components

The Core Components support the efficient construction of kdb+ infrastructure by providing the
following functionality:
- contains components that cover full path of data flow
- data entry
- analytics
- data storage

**Extends functionality of native Kx components with:**
- logging
- status messages
- custom configuration
- self-contingency for failover
- auto-reconnection mechanisms
- allows to restart a single component without the need to restart the whole system which minimizes
  operational risk for the rest of the infrastructure
- provides 24/7 up time through recovery mechanisms and restart at any time preventing data
  inconsistency problems
- authentication and authorization measures against end users establish fully customizable access
  layer over the system
- all core components were designed and developed with the highest possible performance benchmarks
  in mind ensuring fast and proven data capture, analysis and storage

## Toolkit

Toolkit currently consists of yak process management tool, for more details please see [yak project](https://github.com/exxeleron/yak/wiki) on GitHub.
