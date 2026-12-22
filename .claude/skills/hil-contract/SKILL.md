---
name: hil-contract
description: The Arduino ESP32 core HIL contract, under agentrc's `hil` rules. Use when running the core's HIL battery on rig boards (the Adafruit Metro ESP32-S3 on the ci.lan farm, a dev PC's ESP32-S3 board), when a HIL run fails, hangs or reports a board locked, when reading its report, or for a manual session (flash, GDB, console, a check, a command) on a rig board from hw-validator or hw-debugger.
---

# HIL contract

Read agentrc's `hil` skill first; this page supplies its contract sections. The mechanics are agentrc's `arduino`
skill (`arduino_hil.py`, `arduino_remote.py`), shared with the Adafruit SAMD core, Adafruit TinyUSB Arduino and
Adafruit SPIFlash, whose HIL contracts have the same commands, budgets and session rules; this page names what is this
core's. Manual runs only: no CI job runs this battery. Scripts, all in `scripts/`, each with its usage in its docstring:

- `hil_test.py`: the harness on the host with the boards (this core's profile; its tests are agentrc's shared core
  battery).
- `hil_remote.py`: drives the harness on ci.lan from the dev PC that built the firmware.
- `agentrc_pin.py`: which agentrc both load their shared scripts from (its docstring: dev PC, CI and rig differ), a
  verbatim copy of agentrc's `skills/arduino/scripts/agentrc_pin.py` configured by `test/hil/agentrc.json`; its
  `features` refuse an agentrc without core mode or the shared core battery.

```bash
H=.claude/skills/hil-contract/scripts
python3 $H/agentrc_pin.py check            # the agentrc a run would load, validated; its root
```

## Hosts/rosters

| Host     | How to tell                        | Roster                                                     |
|----------|------------------------------------|------------------------------------------------------------|
| ci.lan   | the HIL farm; reached over ssh     | `test/hil/ci.json` (tracked)                               |
| a dev PC | a board on this PC's USB           | `test/hil/local.json` (ignored; copy `local.example.json`) |

ci.lan has no arduino-cli and no checkout of this core: firmware is built on the dev PC and staged by
`hil_remote.py`. On a dev PC without `test/hil/local.json`, ask the user for one; an agent that cannot ask returns
each requested board not-run naming the missing file.

A roster entry is the `arduino` skill's (`name`, the board's name in agentrc's board registry and its lock; `uid`, the
DUT's USB serial under this core's TinyUSB stack, its only identity: no bus port; `probe`, its flasher's serial (the
Metro's FTDI JTAG adapter), whose registry entry supplies the `openocd_esp` flasher, or a dev PC's unregistered board's
own `flasher`; `debug`) plus `arduino.tests`: `["cdc", "timing"]`. A board's name must be a rig board of the build
profile (`adafruit_metro_esp32s3`; `espressif_p4_function_ev` builds only, Limits).

ci.lan's Metro ESP32-S3 is also on tinyusb's roster and Adafruit TinyUSB Arduino's. This contract performs no
rig-wide operation. **Farm check**: tinyusb's launcher,
`ssh ci.lan 'cd ~/code/tinyusb && python3 test/hil/helper/hil_farm_check.py -b <board>...'`.

## Selection

A fixed battery per board, the roster's `arduino.tests`, each over the DUT's USB-OTG CDC (TinyUSB, CDC on boot) with
a reply line carrying its command's random tag (a missing, stale or other reply fails the test at its deadline):

- `cdc` (`test/hil/core_cdc/`, also the restoration check): `INFO` must report `stack=tinyusb` and the board's chip;
  `ECHO` of 1, 63, 64, 65, 511, 512, 513 and 1000 random bytes (either side of a full- and a high-speed bulk packet)
  must return every byte as sent, then a `PASS` line with their length and crc32.
- `timing` (`test/hil/core_timing/`): `millis()` read twice 3 s apart must lie within the host's monotonic bracket of
  the two exchanges widened by 1% and by 1 ms (one `millis()` tick), `micros()` must agree with `millis()` within 2 ms,
  and `delay(1000)` measured by `micros()` must take 1000 to 1002 ms, widened the same way. A coarse functional bound,
  no clock accuracy claim; `INFO` reports `f_cpu` for the record.

`-b` narrows the boards. The PR-scoped selector is the build contract's:

```bash
python3 .claude/skills/build/scripts/check_build.py --select-only --base <A> --hil-config test/hil/ci.json
```

Its `hil.boards` are the roster boards to run, `hil.full` means the harness, a HIL sketch or a roster changed (every
board), and `hil.uncovered` names each chip family the change reaches with no board on that roster: report those
uncovered, never pass. A bundled library's change, or one of its example sketches', selects no board and names no
family: report it as not covered on hardware too.

## Build

Each run board needs a clean HIL record at HEAD (build skill, "A HIL record"):

```bash
python3 .claude/skills/build/scripts/check_build.py --board <board> --shared --record build/hil/<board>.build.json \
  --hil-config <roster>
```

The harness admits a record only for that board and the roster's sha256, built at this HEAD (on the rig, the staged
manifest's) on a clean tree with the same contract and agentrc files, every image hashing as recorded; rebuild a
refused one. A manual flash or GDB session also takes an experimental record (`--experimental`).

## Execution

Budgets, the remote run and the manual session commands are those of Adafruit TinyUSB Arduino's HIL contract,
with this core's names: the
attempt dir is `~/hil-remote/arduino-esp32/<id>`, local records and collections live under `build/.hil-remote/`
(upstream's `.gitignore` ignores `/build`), `check --test` takes `cdc` (default) or `timing`, `session close` restores
`core_cdc`. Read that contract's Execution and Results before a run or a session:

```bash
gh api -H 'Accept: application/vnd.github.raw' \
  repos/adafruit/Adafruit_TinyUSB_Arduino/contents/.claude/skills/hil-contract/SKILL.md
```

```bash
python3 $H/hil_remote.py run --run-id <id> [-b BOARD]...
python3 $H/hil_remote.py wait <id> --timeout 570    # repeat while it exits 3
python3 $H/hil_test.py report build/.hil-remote/<id>/hil-run
python3 $H/hil_remote.py session open --run-id <id> -b <board>     # then session exec/stage/close, as TinyUSB's
```

On the dev PC with the board: `python3 $H/hil_test.py run [-b BOARD]... test/hil/local.json`.

## Reservation

As the `arduino` skill's Locks, the lock and cleanup log shared with tinyusb, tinyuf2 and Adafruit TinyUSB Arduino.
A manual session holds the board under a reason unique to its attempt, `arduino-hil session <attempt dir> <token>`,
until `session close`: a failed session command keeps that hold. Cleanup state is `core_cdc` flashed and checked and
every child proven ended.

## Results

`hil_test.py run` writes `hil_report.json` (schema `arduino-esp32-core-hil`) with the same rows, verdicts and
delegated output (`hil_test.py report`) as Adafruit TinyUSB Arduino's contract, and the exits in `hil_test.py`'s
docstring; `firmware.fqbns` names each sketch's FQBN, and a row reports `previousCleanupFailure`. The caller retries
a fail once under a new run id, per the `hil` Caller rules.

## Recovery

Recovery needs a separate dispatch naming the board. It applies to a board's open cleanup failure (a run's exit 4, a
row's `previousCleanupFailure`, `hil_test.py lock status`), a `session close` that did not release, and an older
helper's cleanup holder (`role: cleanup-holder`). The dispatch carries the board, the
failed report (or session id) and the failure's receipts. Run each command on ci.lan in the failed run's attempt dir
(`ssh ci.lan 'cd ~/hil-remote/arduino-esp32/<id> && python3 .claude/skills/hil-contract/scripts/hil_test.py ...'`),
adding `--staged manifest.json` to `restore`; on a dev PC, from the checkout. When the failed tree's firmware or
harness is the defect, run the restore from a newly staged tree of the fixed commit, with `--report` naming the failed
run's report by absolute path.

1. `hil_test.py lock status` for the board's holder and open failures, and `hil_test.py report <run dir> -b <board>`
   for the row's receipts.
2. An older helper's cleanup holder: its project's `hil_test.py lock release --token <token>`, from that project's
   attempt dir; a refusal names the open receipt: stop and report it.
3. `hil_test.py lock hold <board> --reason recovery-<id>`, then `hil_test.py restore -b <board> --build-record
   build/hil/<board>.build.json --under-hold recovery-<id> --report <run dir>/hil_report.json --release <roster>`. It
   refuses while a child of the failed run is not proven ended: report that receipt. Report any exit but 0
   (`hil_test.py`'s docstring).

   After a session whose `session close` released the board but failed its restore (`restoreExit` 6), there is no
   report to give: leave out `--report` and add `--bundle bundles/restore`, with `--build-record` the session's
   `restoreRecord`. Without `--report` the restore does not check the session's children, so first read the
   `survivors` of each command's `build/hil-manual/<board>-<cmd>-<time>/result.json` in the attempt dir: if one still
   runs, or you cannot tell that it ended, report it and stop.

A `session close` that answers `closed: false`: once its pending children are proven ended, run `hil_remote.py
session close <id>` again; if it stays `closed: false`, keep the hold and report. The `openocd_esp` flasher writes the
build's `flash_args` images (bootloader, partition table, `boot_app0`, application) within the board's 16 MB span; the
battery keeps no state across sketches, so restoring `core_cdc` is the whole cleanup.

## Debug

A GDB session (`hil_test.py gdb`, or `session exec <id> gdb`) runs Espressif's OpenOCD (`openocd-esp32`) with
`xtensa-esp32s3-elf-gdb`. The Metro's route is its flasher's FTDI JTAG adapter, an ESP-Prog on the chip's JTAG pads
(`debug`: `tool` `openocd-esp32`, `openocd` `-f board/esp32s3-ftdi.cfg`, `uid` the adapter's serial, located by that
serial at launch). The pads carry JTAG only when the eFuses select them (`EFUSE_DIS_USB_JTAG`, or
`EFUSE_STRAP_JTAG_SEL` with GPIO3 low; the default is the USB-Serial-JTAG, TRM 8.5, Table 8.5-1); the source is set at
boot, not by the image's USB stack, so any record's sketch can be debugged; the USB-Serial-JTAG route, sharing the
OTG's PHY (TRM 33.4.1), is not on the roster.

## Limits

- **Coverage:** the ESP32-S3 (the Metro's board menu defaults, among them `PSRAM=opi` and `PartitionScheme=tinyuf2`,
  whose image carries the variant's TinyUF2 second-stage bootloader) under the TinyUSB stack: USB CDC enumeration and
  bulk data integrity, and the core's time base against the host. Not covered on hardware: every other chip,
  USB-Serial-JTAG CDC (`USBMode=hwcdc`), UART, Wi-Fi, BLE, I2C, SPI, ADC, PWM and every other peripheral (no fixture
  wired), PSRAM, the second-stage bootloader beyond booting the image, OTA, cold power-on, and every other variant;
  those build only.
- **Identity:** this core's TinyUSB stack reports the Metro's MAC lowercase with colons as its USB serial (its
  variant sets `USB_SERIAL` `""`, so `esp32-hal-tinyusb.c` `set_usb_serial_num()` formats it; a generic S3 variant's
  `__MAC__` gives 12 uppercase hex digits).
- **ESP32-P4:** `espressif_p4_function_ev` builds only, with no roster entry: this core's TinyUSB stack reports `0`
  as its USB serial (`USB.cpp` `USB_SERIAL`), which agentrc refuses as an identity.
- **CDC receive queue:** `core_cdc` sizes `Serial`'s receive queue to hold a whole echo. Under the default 256 bytes
  the P4 returned 896 of 1000 echoed bytes (run `esp32core-1`, 2026-11-06), presumably dropped by `USBCDC::_onRX`
  once the queue stayed full for 10 ticks (adafruit/arduino-esp32#26). The battery does not exercise that path.
