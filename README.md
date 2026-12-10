# esp32-s3-synth

A real-time polyphonic synthesizer on an ESP32-S3 (dual-core Xtensa LX7 at 240 MHz), built on the [synth](https://github.com/jmaltar/synth) engine, which is included as a git submodule. It runs under FreeRTOS: one core is dedicated to the audio, the other to USB MIDI. The board appears as a USB MIDI device: send notes from a DAW or route a MIDI keyboard with `aconnect`, and the sound comes out of a PCM5102A DAC at 48 kHz.

The voice type, its envelope and the number of voices are compile-time settings (see [Configuration](#configuration)), and the board keeps up with up to 20 FM voices or 55 voices of the simple type (see [Measured](#measured)). The other units of the engine, i.e., the plucked-string voice, several voice types in one synthesizer, the delay and the reverberator, can be used in this firmware as well; the README of the engine shows how.

The same engine runs in [stm32f411-synth](https://github.com/jmaltar/stm32f411-synth) (Cortex-M4), [stm32h723-synth](https://github.com/jmaltar/stm32h723-synth) (Cortex-M7) and [desktop-synth](https://github.com/jmaltar/desktop-synth) (Linux).

## Hardware

- **Board**: ESP32-S3-DevKitC (N16R8 -- 16 MB flash, 8 MB PSRAM)
- **CPU**: Dual-core Xtensa LX7 @ 240 MHz
- **Audio**: PCM5102A DAC via I2S0 standard mode, 48 kHz stereo 16-bit
- **MIDI**: USB OTG (TinyUSB device, appears as USB MIDI)
- **Debug**: UART0 @ 115200 baud (via the USB-to-UART bridge of the board)

### I2S wiring (to PCM5102A)

![ESP32-S3 setup](imgs/esp32s3.JPEG)

| ESP32-S3 pin | Function | PCM5102A pin |
|--------------|----------|--------------|
| GPIO4 | BCK | BCK |
| GPIO5 | LRCK | LCK |
| GPIO6 | DOUT | DIN |

PCM5102A configuration pins:

| PCM5102A pin | Connect to |
|--------------|------------|
| FMT | GND |
| SCL | GND |
| DMP | GND |
| FLT | GND |
| GND | GND |
| VCC | 5V |
| XMT | 3.3V |

### USB

Connect the USB OTG port of the board to a computer; the port of the UART bridge is a separate connector. It enumerates as a USB MIDI device. Send notes from a DAW, or route a hardware MIDI keyboard through the PC with `aconnect`:

```bash
# list MIDI ports
aconnect -l

# route a MIDI keyboard (e.g. client 24) to the synth (e.g. client 28)
aconnect 24:0 28:0
```

### UART debug

Connect the USB port of the UART bridge (not the OTG port) to a computer. The name of the serial port depends on the bridge of the board: a CH340 or a CP2102 appears as `/dev/ttyUSB0`, while the CH343 of our board appears as `/dev/ttyACM0`. Opening the port resets the board.

Baud rate: 115200 8N1. The firmware prints the boot messages of ESP-IDF and one line each when the I2S output, the synthesizer and TinyUSB are ready.

## How it works

The firmware uses both ESP32-S3 cores with FreeRTOS:

| Core | Task | Priority | Stack |
|------|------|----------|-------|
| Core 1 | Audio (synth + I2S write) | 10 | 32 KB |
| Core 0 | USB/MIDI (TinyUSB poll) | 5 | 4 KB |

On boot, the I2S peripheral is started and the audio task constructs the synth engine, which is a static object of that task. The USB/MIDI task initializes TinyUSB and polls for incoming MIDI packets.

MIDI events flow between cores via a FreeRTOS queue (32 events max). The USB task decodes note on/off messages and enqueues them. The audio task drains the queue at the start of each block, then renders one block of audio (16 mono samples, written as 16 stereo frames = 32 int16 values) by summing all active voices and writes it to I2S.

## Toolchain

- ESP-IDF (Espressif IoT Development Framework), built with v5.4.1
- Follow the [ESP-IDF setup guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/)

## Build

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/jmaltar/esp32-s3-synth.git
```

Build (the first command sets the target and is needed only once on a fresh clone):

```bash
idf.py set-target esp32s3
idf.py build
```

The build compiles every source file with `-O2` (`CONFIG_COMPILER_OPTIMIZATION_PERF=y` in `sdkconfig.defaults`; the ESP-IDF default is `-Og`), without `-ffast-math` and without link-time optimization. The C++ sources of this project and of the engine are compiled with `-std=c++20`, without compiler extensions.

Note: `sdkconfig.defaults` is read only when the file `sdkconfig` is created. If a `sdkconfig` from an earlier build exists, delete it (and the `build` directory) before building, otherwise the earlier optimization level stays in effect.

To build against another checkout of the engine instead of the submodule:

```bash
idf.py -D SYNTH_DIR=/path/to/synth build
```

VS Code tasks: **Set Target** (once), **Build**, **Clean**.

## Flash

Connect the USB port of the UART bridge and give its serial port (see [UART debug](#uart-debug)):

```bash
idf.py flash -p /dev/ttyUSB0
```

To see the output of the firmware:

```bash
idf.py monitor -p /dev/ttyUSB0
```

VS Code tasks: **Flash**, **Monitor**, **Flash & Monitor**.

## Configuration

- `SYNTH_N_VOICES=9` -- the number of voices that can sound together (set in `main/CMakeLists.txt`)
- The voice type and the block length (16 mono samples per iteration of the audio task) are set at the top of `main/main.cpp`, e.g., `SimpleVoice<block_length>` instead of `FMVoice<block_length>`, or `FMVoice<block_length, ADSR_Ramp>` for the other envelope
- Tasks: the audio task on core 1 with priority 10, the USB/MIDI task on core 0 with priority 5 (set in `app_main`)
- CPU clock: 240 MHz
- FreeRTOS tick rate: 1000 Hz (for USB timing)

## Measured

With the measurement firmware in the directory `bench` of the [engine](https://github.com/jmaltar/synth), the build settings described above, `float` samples and blocks of 16 samples:

| Voice | Envelope | Cycles per voice and block | Share of the block period | Largest number of voices |
|-------|----------|---------------------------:|--------------------------:|-------------------------:|
| `FMVoice` | `ADSR_LI` | 4,163 | 5.20 % | 18 |
| `FMVoice` | `ADSR_Ramp` | 3,668 | 4.59 % | 20 |
| `SimpleVoice` | `ADSR_LI` | 1,509 | 1.89 % | 49 |
| `SimpleVoice` | `ADSR_Ramp` | 1,350 | 1.69 % | 55 |

The largest number of voices is the one up to which no block was missed, with notes added one at a time. These numbers hold while core 0 is idle: a block takes longer while the other core is busy, e.g., while it prints.
