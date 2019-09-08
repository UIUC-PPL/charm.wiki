## Travis CI

- 5 concurrent instances
- Linux, Mac, Windows
- Config: `.travis.yml`

| OS | Network  | Other options | 
| --- | --- | --- |
| Linux | MPI | SMP   |
| Darwin | NetLRTS  |   |

## CircleCI

- 4 concurrent instances
- Linux, Mac
- Config: `.circleci/config.yml`

| OS | Network  | Other options | 
| --- | --- | --- |
| Linux | NetLRTS | |
| Linux | NetLRTS | SMP   |

## GitHub CI

- 20 concurrent instances
- Linux, Mac, Windows
- Config: `.github/workflow/*`

**Not yet enabled for Charm++.**

Possible configurations:

| OS | Network  | Other options | 
| --- | --- | --- |
| Linux | NetLRTS |  CMake |
| Linux | NetLRTS | BigSim |