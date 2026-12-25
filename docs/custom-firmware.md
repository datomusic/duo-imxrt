# Make your own DUO firmware

This guide takes you from a clean computer to your own firmware on a Dato DUO,
and back again. You can do it by hand or let an AI coding agent do the work; the
agent reads `AGENTS.md` for the rules of this codebase.

It is for DUOs with serial number 4630 and up. Custom firmware is at your own
risk. Read [Going back](#going-back) before you flash anything.

## 1. Install the tools

- Git, CMake and Make
- [uv](https://docs.astral.sh/uv/#installation), which runs the updater
- [Arm GNU Toolchain](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)
  **12.3.rel1**, the `arm-none-eabi` variant. Newer versions do not work.

On a Mac, also run `brew install libusb`. On Linux, the updater needs the ALSA
headers (`libasound2-dev` on Debian and Ubuntu) and permission to use the USB
device.

## 2. Get the code

```bash
git clone https://github.com/datomusic/duo-imxrt.git
cd duo-imxrt
git submodule update --init --depth 1
```

## 3. Find out which board you have

Connect the DUO over USB, turn it on, and run:

```bash
cd tools/updater
uv sync
uv run firmware_info.py
```

Look at the `board` line. The steps below are for `DUO_BRAINS_2.1`. For
`DUO_BRAINS_2.3`, add `-DBOARD=DUO_BRAINS_2.3` to the build command. The 2.0
boards cannot be built at the moment; do not flash firmware for another board
on them.

## 4. Build it unchanged first

From the `duo-imxrt` directory, with the path to your own toolchain:

```bash
cd brains2/apps
export TOOLCHAIN_DIR=/Applications/ArmGNUToolchain/12.3.rel1/arm-none-eabi
../scripts/build.sh duo
```

`TOOLCHAIN_DIR` is the directory that contains `bin/arm-none-eabi-gcc`. The
firmware ends up in `duo/build/flexspi_nor_release/duo_firmware.bin`.

## 5. Change something small

Good first changes, in `brains2/apps/duo/duo-firmware/src/Synth.h`:

- `delay1.delay(0, 350)`: the delay time in milliseconds. Stay below 500.
- `mixer_delay.gain(1, 0.4f)`: how long the echoes last. Stay well below 1.
- `envelope1.attack(2)`: how fast a note fades in, in milliseconds.

Then build again. If you changed something in `shared/duo`, also run
`./run_tests.sh` in `shared/duo/test`.

## 6. Flash it

Close other programs that use MIDI and run, from `brains2/apps`:

```bash
../scripts/send_firmware.sh duo
```

Do not unplug the DUO until it is done.

## Going back

Download the latest `.bin` for your board from the
[releases](https://github.com/datomusic/duo-imxrt/releases) (`resistive` for
Brains 2.1 and 2.3, `capacitive` for 2.0) and flash it from `tools/updater`:

```bash
uv run update_firmware.py /path/to/firmware.bin
```

This only works while the firmware on the DUO still starts and answers over USB
MIDI. The DUO does not keep a spare copy of the old firmware. So start with
sound and light changes, and leave the MIDI, USB, clock and board code alone
until you know how to recover a DUO that does not start.
