This document lists the CI configurations currently used for testing Charm++ pull requests.

### Providers

| Provider | OS | Cores | Instances | Config file(s) |
| :--- | :--- | :--- | :--- | :--- |
| **Travis CI** | Linux, Darwin, Windows | 2 | 5 | `.travis.yml` |
| **CircleCI** | Linux, Darwin, Windows | 2 | 4 | `.circleci/config.yml` |
| **GitHub CI** | Linux, Darwin, Windows | 2 | 20 | `.github/workflow/*.yml` |

### Active configurations

| OS | Network  | Other options | Provider | Notes |
| :--- | :--- | :--- | :--- | :--- |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | MPI | SMP   | Travis CI | |
| ![](https://my.cdash.org/img/platform_mac.png) Darwin | NetLRTS  |   | Travis CI | |
| ![](https://my.cdash.org/img/platform_windows.png) Windows | NetLRTS | | Travis CI | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | NetLRTS | | CircleCI | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | NetLRTS | SMP | CircleCI | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | NetLRTS | BigSim | GitHub CI | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | Verbs | SMP | GitHub CI | Build only |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | NetLRTS | CMake | GitHub CI | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | UCX | | GitHub CI | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | UTH | | GitHub CI | |

### Configuration wish list

| OS | Network  | Other options | Notes |
| --- | --- | --- | --- |
| | | "-tracemode projections" and other tracemodes | |
| | | Randomized queues | |
| | | syncft | |
| | | Record/Replay | |