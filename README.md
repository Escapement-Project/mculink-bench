# mculink-bench

This is how we measure Verge, our firmware for the MCU-Link, against NXP's own. It holds the tools,
the results, and the [measurements page](https://escapement-project.github.io/verge/measurements/)
that shows them.

If you're here to measure what your own board draws, you want
[verge](https://escapement-project.github.io/verge/docs/measure-current/) instead.

## What we found

Reading and writing a chip's memory over SWD, on one MCU-Link Pro, each firmware at the fastest
clock where its data comes back right:

| | Verge, at 50 MHz | NXP's V3.174, at 20 MHz | |
| --- | --- | --- | --- |
| Writes | 2,176 KiB/s | 667 KiB/s | 3.3 times as fast |
| Reads | 2,021 KiB/s | 656 KiB/s | 3.1 times as fast |

These are 4 KiB blocks to an MSPM0L1306, through our build of [probe-rs](https://probe.rs), which
sends the probe its next request before the last one is answered. At slower clocks the two are
closer: 1.4 to 1.5 times at 10 MHz, and nearly level at 1 MHz. We ran each firmware twice, and these
are the middle of the two. The [note on these runs](results/throughput/2026-11-04.md) has both, the
other clocks, and JTAG and cJTAG.

## Measure your own probe

You need a standalone MCU-Link or a Pro, and the board the tool is written for: an MSPM0L1306
LaunchPad. Wire the probe to its SWDIO, SWCLK, ground and 3.3 V, as in [Load and debug a
program](https://escapement-project.github.io/verge/docs/load-and-debug/), and take off the jumpers
that connect those two signals to the LaunchPad's own debugger.

With [uv](https://docs.astral.sh/uv/) and [Rust](https://rustup.rs) installed:

```
git clone https://github.com/Escapement-Project/verge-probe
git clone https://github.com/Escapement-Project/mculink-bench
cd mculink-bench
uv run tools/throughput.py run --label mine --serial <your probe's serial>
```

`verge list` shows the serial. This measures whatever firmware the probe runs now. It halts the chip
and writes to its RAM, and leaves its flash alone. The result is a file in `results/throughput/`,
and this sets two of them side by side:

```
uv run tools/throughput.py compare <one file> <another file>
```

[Retaking the measurements](RETAKING.md) has the whole procedure, with the images we compare and the
logic analyser.

## What's here

- `tools/throughput.py` measures SWD, JTAG and cJTAG throughput over a fixed set of cases: over SWD
  through its own CMSIS-DAP host (`tools/cmsis_dap.py`) and through probe-rs
  (`tools/swd-throughput/`), over JTAG and cJTAG through probe-rs alone. Results are in
  `results/throughput/`.
- `tools/wireclock.py` compares the SWD clock asked for with logic analyser recordings. Results are
  in `results/wireclock/`.
- `tools/wire/wire_chart.py` charts a set's SWD session clocks from what tickwave decodes in the
  recordings. The recordings are in the mculink-recordings repository.
- `tools/flash-timing/` times flash programming of a CC1312R1 through probe-rs, and through SEGGER's
  Flasher ARM for comparison. Results are in `results/flash-timing/`.
- `page/` builds the results page from the throughput and wire-clock results.
- `tools/i2c-eeprom/` is firmware that makes an LP-MSPM0L1306 an I2C EEPROM, the target for testing
  a probe's I2C bridge.
- `tools/dio-marker/` is firmware that makes an LP-MSPM0L1306 an edge source for the MCU-Link Pro's
  DIO edges.
- [`results/`](results/README.md) has every set of results, and which build each one measured.

`uv run tools/tools_test.py` checks the Python tools against a fake probe, analyser and probe-rs.

## Licence

Apache-2.0, in `LICENSE`. The page's copies of the Escapement Project's marks, the dial and Verge's
V, are under CC BY 4.0 in `page/CC-BY-4.0.txt`. Credit the Escapement Project. Use the marks to
refer to the project or its tools. Don't use them, changed or not, as another project's mark, or to
suggest that the project made or endorses something it didn't.
