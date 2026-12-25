This repository contains the firmware for the Dato DUO synthesizer serial numbers 4630 and up.

New to this? [docs/custom-firmware.md](docs/custom-firmware.md) walks through making, flashing and undoing your own firmware.

## Updating the firmware

Grab one of the binaries from https://github.com/datomusic/duo-imxrt/releases
In the commandline, go to the `tools/updater` directory, make sure uv [is installed](https://docs.astral.sh/uv/#installation)
and enter `uv sync`

use `uv run update_firmware.py [firmware-file-path]` to start firmware update.

If on Mac you get an error `usb.core.NoBackendError: No backend available`, please install libusb by running `brew install libusb`.

If the DUO no longer starts, see [If the DUO no longer starts](docs/custom-firmware.md#if-the-duo-no-longer-starts).

## Building the firmware
Make sure you have version 12.3.rel1 of the Arm GNU Toolchain for embedded installed: https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads . It has 'eabi' in the filename. Versions 13 and 14 do not work: the build stops with `This header is not available in freestanding mode`.

Git clone this repository including submodules
`git clone --recurse-submodules https://github.com/datomusic/duo-imxrt.git`

Go into the apps directory
`cd duo-imxrt/brains2/apps`

Tell the build script where the compiler is and run the build script
`export TOOLCHAIN_DIR=/Applications/ArmGNUToolchain/12.3.rel1/arm-none-eabi && ../scripts/build.sh duo`

If you get an error saying that `The CMAKE_C_COMPILER: /bin/arm-none-eabi-gcc is not a full path to an existing compiler tool.` make sure the path at `TOOLCHAIN_DIR` is valid and points to the `arm-none-eabi` dir

If you get an error along the lines of `Cannot find source file: /duo-imxrt/brains2/libraries/tinyusb/src/class/cdc/cdc_device.c` make sure all submodules are downloaded. You can make sure all submodules are fetched by running `git submodule update --init --recursive`

This builds for the Brains 2.1 board. For another board, add it to the command, for example `../scripts/build.sh duo -DBOARD=DUO_BRAINS_2.3`. With your DUO connected, `uv run firmware_info.py` in `tools/updater` shows which board its current firmware was built for. Brains 2.0 and 2.0-beta1 do not build at the moment, because their `audio.cpp` has no `Audio::amp_init()`.

If the build is successful you can upload it by running `../scripts/send_firmware.sh duo`. This uses `uv`, see "Updating the firmware".

## DUO Brains revisions
The main pcb of the Dato DUO is dubbed Brains. Up until mid 2022 the Brains 1 were based on the NXP K20DX256 microcontroller. Due to ongoing problems with availability of that chip family later Brains 2 are based on NXP iMX RT1010

The source code for the two platforms is in `brains1` and `brains2`; `shared` holds the code they have in common. Brains 1 does not build at the moment, see [#150](https://github.com/datomusic/duo-imxrt/issues/150).

## Credits
- Teensy Audio Library: https://github.com/PaulStoffregen/cores https://github.com/PaulStoffregen/Audio
- Seeeduino Arduino core for imxrt: https://github.com/Seeed-Studio/ArduinoCore-imxrt
- WS2812-Flexio driver: https://github.com/Finomnis/ws2812-flexio/
