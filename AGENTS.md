# AGENTS.md - DUO Firmware Development Guide

Firmware for the Dato DUO, a two-person synthesizer and sequencer. C++ on an
NXP i.MX RT1011 (Cortex-M7), using the NXP SDK, a port of the Teensy Audio
Library, FastLED and TinyUSB.

## Layout
- `brains2/`: current hardware (i.MX RT1011). Work here unless told otherwise.
  - `apps/duo/`: the DUO firmware. `main.cpp` has setup, main loop, keys and
    pots; `duo-firmware/src/Synth.h` has the audio graph and sound parameters;
    `DrumSynth.h` the drums; `Leds.h` the lights; `globals.h` settings.
  - `apps/demos/`, `apps/test_app/`: small hardware tests.
  - `core/`: board support, MIDI wrapper and drivers. `core/boards/<BOARD>/`
    and `apps/duo/boards/<BOARD>/` hold what differs per board revision.
  - `sdk/`, `libraries/`: vendor code. Do not edit or reformat.
- `shared/duo/`: sequencer, tempo and MIDI logic, written for both platforms.
- `brains1/`: old hardware (K20). Does not build at the moment (#150).
- `tools/updater/`: Python firmware updater, run with `uv`.

## Build
Needs Arm GNU Toolchain **12.3.rel1**. GCC 13 and 14 fail with "This header is
not available in freestanding mode".

```bash
git submodule update --init --depth 1
cd brains2/apps
export TOOLCHAIN_DIR=/path/to/toolchain   # the directory that contains bin/arm-none-eabi-gcc
../scripts/build.sh duo                   # default board: DUO_BRAINS_2.1
../scripts/build.sh duo -DBOARD=DUO_BRAINS_2.3
```

Output: `brains2/apps/duo/build/flexspi_nor_release/duo_firmware.bin`. Remove
`brains2/apps/duo/build` when you switch toolchain or board. `DUO_BRAINS_2.0`
and `DUO_BRAINS_2.0-beta1` do not link at the moment (`Audio::amp_init()` is
missing).

## Test
```bash
cd shared/duo/test && ./run_tests.sh
```
This covers the sequencer only. CI runs these tests but does not build the
firmware, so always build `duo` yourself before you call a change done.

## Flashing & Recovery
- Never flash a connected device unless the user asked for it.
- `../scripts/send_firmware.sh duo` (from `brains2/apps`) uploads the build.
- There is **no fallback image**. The updater erases the current firmware, and
  uses a MIDI SysEx message (`F0 7D 64 0B F7`) to enter the bootloader. Firmware
  that does not start, or has broken USB MIDI or SysEx, cannot be replaced that
  way. The user then has to open the DUO and short the two pads next to the
  headphone jack while plugging it in (see `docs/custom-firmware.md`).
- So take extra care with `midi_handle_sysex` and `enter_dfu`, USB setup,
  `core/lib/board*.c`, clock configuration and the linker scripts. Tell the user
  about this risk before they flash a change there.
- Build for the board the user has: `uv run firmware_info.py` in
  `tools/updater` reports it. Pins and amplifier control differ per board.

## Code
- Audio runs in interrupts. Wrap parameter changes that belong together in
  `AudioNoInterrupts()` / `AudioInterrupts()`, and keep that section short.
- Do not block the main loop: it scans keys and handles MIDI.
- No dynamic allocation in audio or sequencer code.
- RAM is tight. Check the memory usage printed at the end of the build.
- `AudioMemory(192)` in `Synth.h` limits the total delay time to about 550 ms.
- Follow the style of the file you are in. Keep changes small and preserve
  behavior you were not asked to change.
- Put logic that does not need hardware in `shared/duo/`, so it can be tested.
- Work on a branch, not on `main`.

Step-by-step guide for newcomers: `docs/custom-firmware.md`.
