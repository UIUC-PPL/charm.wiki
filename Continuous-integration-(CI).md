This document lists the CI configurations currently used for testing Charm++ pull requests.

### Providers

| Provider | OS | Cores | Instances | Config file(s) |
| :--- | :--- | :--- | :--- | :--- |
| **Travis CI** | Linux, Darwin, Windows | 2 | 5 | `.travis.yml` |
| **CircleCI** | Linux, Darwin, Windows | 2 | 4 | `.circleci/config.yml` |
| **GitHub CI** | Linux, Darwin, Windows | 2 | 20 | `.github/workflow/*.yml` |

### Active configurations

| OS | Network  | Other options | Notes |
| :--- | :--- | :--- | :--- |
| **Travis CI:** |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | MPI | SMP | |
| ![](https://my.cdash.org/img/platform_mac.png) Darwin | NetLRTS  | | |
| ![](https://my.cdash.org/img/platform_windows.png) Windows | NetLRTS | | |
| **CircleCI:** |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | NetLRTS | | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | NetLRTS | SMP  | |
| **GitHub CI:** |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | Verbs | SMP | Build only |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | NetLRTS | buildold | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | NetLRTS+CUDA | buildold | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | UCX | ompipmix | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux | UTH | | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux+ChaNGa | NetLRTS | | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux+NAMD | NetLRTS | | |
| ![](https://my.cdash.org/img/platform_linux.png) Linux+Charm4Py | NetLRTS | TCP | |
| ![](https://my.cdash.org/img/platform_mac.png) Darwin | Multicore  | -tracemode projections | Also tests Projections.|
| ShellSheck | --- | | Tests shell scripts for errors |

### Configuration wish list

| OS | Network  | Other options | Notes |
| --- | --- | --- | --- |
| | | other tracemodes | |
| | | Randomized queues | |
| | | syncft | |
| | | Record/Replay | |