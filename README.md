# Digital IC Tester — STM32F446RE

Academic project · Microcontrollers and Interfacing (MCI) · Nirma University

[Download source ZIP](https://github.com/HerinMandora/Digital-ic-tester/archive/refs/heads/main.zip) · [Watch hardware demonstration](media/hardware-demo.mp4) · [Hardware setup](#hardware) · [Build instructions](#getting-started)

An STM32F446RE-based digital IC tester that automatically identifies common 74HC-series logic ICs by applying their truth-table input combinations and checking the resulting outputs.

## Prototype and demonstration

<p align="center">
  <img src="media/photos/01-prototype.jpg" width="360" alt="STM32 digital IC tester breadboard prototype">
  <img src="media/photos/04-and-pass.jpg" width="360" alt="OLED showing 74HC08 AND PASS">
</p>

[Watch the hardware demonstration (MP4)](media/hardware-demo.mp4) · [Full photo gallery](media/README.md)

## Observed prototype results

| Test | Displayed result | Evidence |
|---|---|---|
| 74HC04 NOT | PASS | [Photo](media/photos/03-not-pass.jpg) |
| 74HC08 AND | PASS | [Photo](media/photos/04-and-pass.jpg) |
| 74HC32 OR | PASS | [Photo](media/photos/05-or-pass.jpg) |
| Unknown IC / empty socket indication | FAIL | [Photo](media/photos/06-unknown-fail.jpg) |

These photographs document the displayed results, not exhaustive validation of all supported devices.

## Supported ICs

| IC | Logic |
|---|---|
| 74HC00 | NAND |
| 74HC02 | NOR |
| 74HC04 | NOT |
| 74HC08 | AND |
| 74HC32 | OR |
| 74HC86 | XOR |

## Features

- Automatic IC detection
- 14-pin ZIF socket
- Truth-table based testing
- STM32F446RE Nucleo-64
- Register-level GPIO control
- ARM Assembly routines for core testing
- 0.96" SSD1306 I²C OLED
- Push-button menu
- PASS/FAIL LEDs
- Buzzer indication
- Floating-output handling using GPIO pull-downs
- Repeated output sampling for improved reliability

## Hardware

- STM32F446RE Nucleo-64
- 14-pin ZIF socket
- 0.96" SSD1306 OLED
- Push buttons
- PASS LED
- FAIL LED
- Buzzer
- 1 kΩ series resistors
- 100 nF decoupling capacitor

## Pin Configuration

### ZIF Socket

| ZIF Pin | STM32 Pin |
|---:|---|
| 1 | PA0 |
| 2 | PA1 |
| 3 | PA2 |
| 4 | PA3 |
| 5 | PA4 |
| 6 | PA5 |
| 7 | GND |
| 8 | PA6 |
| 9 | PA7 |
| 10 | PA8 |
| 11 | PA9 |
| 12 | PA10 |
| 13 | PA11 |
| 14 | 3.3V |

### Controls

| Function | STM32 Pin |
|---|---|
| UP | PC0 |
| DOWN | PC1 |
| OK | PC2 |
| PASS LED | PC3 |
| FAIL LED | PC4 |
| Buzzer | PC5 |

### OLED

| OLED | STM32 |
|---|---|
| SCL | PB8 |
| SDA | PB9 |

## How It Works

The tester places the ZIF socket pins into safe states and then tests each supported IC candidate.

For two-input gates, all four combinations are applied:

```text
00
01
10
11
```

The output is sampled and compared with the expected truth table. For the NOT gate, both input states are tested.

The automatic detection routine compares the observed behavior against the supported ICs and selects the candidate with the highest valid match score. A strict majority of the expected test combinations is required before a result is accepted.

The output being tested is given a weak pull-down while sampling. This helps prevent an empty socket or floating output from producing a false detection. Outputs are also sampled more than once to detect unstable readings.

## Truth Table Signatures

| Logic | Signature |
|---|---|
| NAND | `1110` |
| NOR | `1000` |
| AND | `0001` |
| OR | `0111` |
| XOR | `0110` |
| NOT | `10` |

## Firmware architecture

```mermaid
flowchart TD
    A[Push-button menu] --> B[Application control in C]
    B --> C[ARM Assembly detection routines]
    C --> D[Register-level GPIO and ZIF socket]
    D --> C
    C --> B
    B --> E[I2C OLED display]
    C --> F[LED and buzzer feedback]
```

| Module | Responsibility |
|---|---|
| [main.c](Core/Src/main.c) | Application initialization and menu |
| [ic_tester.s](Core/Src/ic_tester.s) | Detection and GPIO routines |
| [Gate routines](Core/Src/) | Logic-specific tests |
| [i2c1_reg.c](Core/Src/i2c1_reg.c) | Register-level I2C |
| [oled.c](Core/Src/oled.c) | Display interface |

## Software

The firmware is written using C and ARM Assembly.

### C

Used for:

- System initialization
- Clock configuration
- SysTick
- OLED interface
- I²C configuration
- Application startup

### ARM Assembly

Used for core tester operations including:

- GPIO configuration
- GPIO read/write
- Safe GPIO states
- Gate testing
- IC detection
- Button handling
- LED and buzzer control

The project uses direct STM32 register access for GPIO and I²C rather than relying on the STM32 HAL peripheral drivers.

## Repository layout

```text
Core/Inc/       Application headers
Core/Src/       C firmware and ARM Thumb assembly test routines
Core/Startup/   Cortex-M4 startup code
Drivers/CMSIS/  Device and core headers
Makefile        Standalone GNU Arm build
*.ioc           CubeMX configuration reference
.project        CubeIDE project metadata
.cproject       CubeIDE build configuration
STM32F446RETX_FLASH.ld  Flash linker script
media/photos/   Prototype and test-result photographs
media/hardware-demo.mp4  Hardware demonstration
media/README.md  Full photo gallery
```

## Getting started

Clone the repository (or use the source ZIP link above and extract it):

```sh
git clone https://github.com/HerinMandora/Digital-ic-tester.git
cd Digital-ic-tester
```

### Option A — STM32CubeIDE (recommended)

1. Install [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html).
2. Open a workspace and choose **File → Import → General → Existing Projects into Workspace**.
3. Select the extracted or cloned repository root and import `DigitalIC_Tester`.
4. Select the Debug configuration and build the project (Project → Build Project).
5. Connect the Nucleo-F446RE via its ST-LINK USB port and select Run or Debug to program it.

Import the existing project rather than generating a new one from the `.ioc` file. CubeMX regeneration may overwrite custom register-level code or introduce HAL dependencies. CMSIS headers are included; the firmware does not require STM32 HAL peripheral drivers.

### Option B — GNU Arm command line

Install GNU Make, the Arm GNU embedded toolchain (`arm-none-eabi-gcc`, `objcopy`, `size`, with newlib/nano specs), and optionally `st-flash` from stlink-tools. Use a POSIX-compatible shell (Linux or WSL with suitable USB access for flashing).

```sh
make
make flash
```

Build artifacts are generated in `build/`: `DigitalIC_Tester.elf`, `.hex` and `.bin`. Alternatively, program the HEX file using STM32CubeProgrammer over ST-LINK. The binary flash base is `0x08000000`. Run `make clean` to remove generated outputs.

### Operating the tester

1. Assemble the circuit using the pin tables above. Use a common ground and 3.3 V logic.
2. With power disconnected, insert a supported DIP-14 IC in the correct orientation.
3. Power the board and select **AUTO DETECT** using the push buttons.
4. Observe the detected IC and PASS/FAIL indication on the OLED and LEDs. Disconnect power before changing ICs.

### Troubleshooting

- Build errors: verify that the full repository was extracted, including hidden CubeIDE metadata and CMSIS headers.
- ST-LINK not detected: check the USB data cable, drivers and target connection.
- Blank OLED: check power, common ground, PB8/PB9 wiring and module I²C compatibility.
- Unexpected detection: verify IC type, orientation, wiring and supply voltage; repeat with a known-good supported IC.

## Hardware Notes

- The supported ICs are operated at 3.3V.
- Check IC orientation before inserting it into the ZIF socket.
- Ensure the supply and ground connections are correct.
- Use the recommended series resistors between the STM32 GPIO pins and the ZIF socket.

Use series resistors on socket signal lines to limit contention current during candidate testing. Use suitable LED current-limiting resistors, I²C pull-ups to 3.3 V if not already present on the module, and a suitable driver for the buzzer if its current exceeds GPIO ratings. Place the decoupling capacitor across IC supply and ground.

## Limitations

This is an educational prototype, not a production IC qualification instrument. Detection uses best-match scoring with a majority threshold, so PASS is not proof that every gate is fault-free. Unsupported or damaged ICs may be misidentified. Do not connect 5 V signals or unsupported devices. Dedicated protection and per-gate diagnostics are future improvements.

## Future Improvements

- Support for additional logic ICs
- Faulty-gate identification
- Per-gate diagnostic results
- USB/PC result logging
- Larger IC database
- Dedicated PCB
- Improved hardware protection


## Usage and attribution

Educational and experimental project. No explicit license for the original application code has been selected; contact the author for redistribution or other permissions. Bundled third-party components retain their respective license notices.
