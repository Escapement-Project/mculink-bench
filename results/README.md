# Results

Each set has a note beside its result files, which says what was measured and under what conditions.
The [measurements page](https://escapement-project.github.io/verge/measurements/) shows most of
them.

| date | what | note |
| --- | --- | --- |
| 2026-11-05 | flash programming of a CC1312R1, against SEGGER's Flasher ARM; not on the page | `flash-timing/2026-11-05.md` |
| 2026-11-04 | throughput over SWD, JTAG and cJTAG, GCC and Clang against NXP's firmware V3.174 | `throughput/2026-11-04.md` |
| 2026-10-25 | throughput, GCC and Clang against NXP's firmware V3.174 | `throughput/2026-10-25-RETAKE.md` |
| 2026-10-24 | throughput, against NXP's firmware V3.172; replaced by 2026-10-25 | `throughput/2026-10-24-RETAKE.md` |
| 2026-10-21 | throughput with reads at 50 MHz, a timer path removed the same day | `throughput/2026-10-21.md` |
| 2026-10-21 | throughput with CPU 0 staging commands, on and off in one image | `throughput/2026-10-21-staging.md` |
| 2026-10-21 | throughput and the wire, the MCU-Link Pro against the standalone MCU-Link | `throughput/2026-10-21-boards.md` |
| 2026-10-21 | the wire: the clock asked for against the clock delivered | `wireclock/2026-10-21.md` |
| 2026-10-20 | throughput, GCC and Clang against NXP's firmware V3.172 | `throughput/2026-10-20.md` |

The page keeps the older sets for comparison, with their original firmware versions and test
conditions.

## Builds in the result files

The result files name mculink-verge commits by their hashes from before the firmware's history was
published. Publishing rewrote that history and gave every commit a new hash. Each hash in the result
files, with its published commit:

| in the result files | published | sets |
| --- | --- | --- |
| `14d05d4` | `4a7ca13` | throughput 2026-10-20; wire clock 2026-10-20 and 2026-10-21 |
| `5f5e6bc` | `49633f3` | 2026-10-21, the MCU-Link Pro against the standalone MCU-Link |
| `3ff5b88` | `a93b60c` | 2026-10-21, staging on and off |
| `92a0748` | `34431f1` | throughput 2026-10-21 |
| `0dbc951` | `e7c7acf` | throughput 2026-10-24 |
| `115ab3f` | `2edfec6` | throughput 2026-10-25 |
| `a0e17c8` | `df11e14` | throughput 2026-11-04; flash programming 2026-11-05 |

## Where a result came from

Results identify the measuring code by path and hash, and the firmware by build. These identifiers
refer to private development history; they cannot be checked out from the published repositories.
The 2026-10-20 results predate the repository split. Their provenance includes paths from the
firmware repository, including `tools/dap.py`, `tools/coverage.py` and `tools/flash.py`.
