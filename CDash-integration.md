CDash (https://cdash.org), from the same developers as CMake and CTest, is a potential alternative for our autobuild system (https://github.com/UIUC-PPL/autobuild). Some reasons for the switch are mentioned in [#2571](https://github.com/UIUC-PPL/charm/issues/2571).

A proof-of-concept implementation is in [#2587](https://github.com/UIUC-PPL/charm/pull/2587), with the build results shown on the hosted CDash dashboard: [Charm++ CDash](https://my.cdash.org/index.php?project=Charm%2B%2B)

In contrast to autobuild, CDash works by pushing the results from regular (e.g. nightly) or occasional tests to the dashboard. These tests have to be started on the machine where they are intended to run, either manually or through cron.

CDash requires the CTest framework for submission of test results. The above patch works around that by wrapping our existing test system in CTest, creating 3 CTest tests, `tests/`, `examples/`, and `benchmarks/`. These tests can be regenerated with the `cdash/generate_ctest.py` script.