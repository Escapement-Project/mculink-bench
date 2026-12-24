# Retaking the measurements

Retake with the same matrices and commands. Compare results with the same matrix name (`swd-1`,
`wire-1`); rename the matrix if its cases change. Keep NXP's S-record fixed for a controlled
comparison. Record any change of its version separately.

1. Build gcc and clang from the tree to be measured. Copy both images of each build into one
   directory, `<dir>`: `mculink_cjtag.elf` as `gcc-<build>.elf`, and `mculink_cjtag_core1.elf`,
   which `wireclock.py model` needs, as `gcc-<build>-core1.elf`, and the same for clang. Put NXP's
   S-record beside them, with a `SHA256SUMS`.
2. With no analyser recording running, throughput for each image:
   `uv run tools/throughput.py run --label gcc --serial <serial> --image <dir>/gcc-<build>.elf`, the
   same for clang, and
   `--label stock --image <dir>/MCU-LINK_CMSIS-DAP_V3_174.s19 --note "LinkServer's ..."`.
3. With the analyser on D6 SWDIO and D7 SWCLK at the target, and Logic 2 running with its MCP server
   on (wireclock.py talks to `127.0.0.1:10530`; `--analyser` changes it):
   `uv run tools/wireclock.py run --label gcc --serial <serial> --image <dir>/gcc-<build>.elf --keep <recordings>/gcc`,
   the same with `--label stock` for NXP's firmware, and clang with
   `--clock 10 --clock 20 --clock 50`. A full sweep takes about a minute after the image is flashed.
4. Put the bench image back with `verge update --file <the image>`.
5. Set the dates side by side: `throughput.py compare` and `wireclock.py compare` take both dates'
   files, and label a repeated firmware with its date;
   `wireclock.py model --firmware <checkout> <dir>/gcc-<build>-core1.elf results/wireclock/<date>-gcc.json`
   checks the emulator again.
6. The results page: add the new date to `page/sets.json` with its result labels, then build and
   publish the page as `page/README.md` says. It opens on the newest date, and its set picker offers
   the others.

## The tools' options

`throughput.py run` builds `tools/swd-throughput/` itself. `--no-probe-rs` leaves that half out.

In `throughput.py run` and `wireclock.py run`, `--image` flashes Verge, or NXP's firmware as an
S-record, through `verge` before measuring. Put `verge` on the PATH or select it with `--verge`.
`wireclock.py model` also needs the firmware source: `--firmware` names a checkout of mculink-verge,
whose emulator it runs.
