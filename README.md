# CH32V307 DS4 8K Gamepad — v0.2.0

[English](README.md) | [简体中文](README.zh-CN.md)

**An open-source PS4-compatible gamepad mainboard running up to 8000 Hz**: plug it in for driver-free DualShock 4 recognition, and open Chrome or Edge to remap buttons, record macros, calibrate sticks, and flash firmware — no desktop software required.

- **Web Configurator**: <https://p1nkdog.github.io/ds4-gamepad-configurator/> ([Configurator Repo](https://github.com/P1nkDog/ds4-gamepad-configurator))
- **Current Release**: Firmware `0.2.0` / Hardware `v0.2.0`

### Quick Navigation

| Role | Sections |
|---|---|
| **Gamepad Player** | [Section 1: Quick Start](#1-quick-start) · [Section 2: Features](#2-features) |
| **DIY Builder** | [Section 1: Quick Start](#1-quick-start) · [Online FAQ](https://p1nkdog.github.io/ds4-gamepad-configurator/) |
| **Developer** | [Section 3: Hardware & Pinout](#3-hardware--pinout) · [Section 4: Build & Flash](#4-build--flash) · [Section 5: Protocol & Storage](#5-configuration-protocol--storage) |

---

## 1. Quick Start

### Step 1: Order PCB & Components

v0.2.0 hardware files live in [`hardware/v0.2.0/`](hardware/v0.2.0/):
- **Gerber Archive**: [`panel-v0.2.0.zip`](hardware/v0.2.0/panel-v0.2.0.zip)
- **PCB Specs**: **4-layer** · **1.2 mm thickness** · **Controlled impedance** (`JLC04121H-7628` stackup)
- **BOM**: [`BOM_panel v0.2.0.xlsx`](hardware/v0.2.0/BOM_panel%20v0.2.0.xlsx) (**TMR sticks** recommended; always buy the **PS5 / DualSense** version for TMR/Hall sticks)
- **Button Flex Cable**: Supports **original PS4 flex**, **Huaminglou (花明楼) V2.1 / V3SU flex**, or [ProShock ps4 FPC Open-Source Flex Cable (OSHWHub)](https://oshwhub.com/helloworldztr/project_vedmiblb) by [helloworldztr](https://oshwhub.com/helloworldztr) (**Note: only Huaminglou V2.1 has been physically tested by the author; others are untested**)

### Step 2: Soldering & 1-Minute Safety Check

1. Solder with a hot plate and iron, then clean flux residue with **99% industrial alcohol** (especially **inside the Type-C port** to prevent intermittent disconnects).
2. Solder the **`BOOT1` 0Ω resistor** on the right side of the board to the **`0`** side.
3. **Before plugging in**: check with a multimeter in continuity mode that **`VCC` and `GND` are not shorted**.

### Step 3: Flash Firmware in Browser

1. Slide the **`BOOT0`** switch on the bottom of the board to **`1`**, then connect via USB.
2. *(Windows first time only)* Open [Zadig](https://zadig.akeo.ie/) → `Options` → `List All Devices` → select USB ID **`4348 55E0`** and install **WinUSB**.
3. Open the **[Web Configurator](https://p1nkdog.github.io/ds4-gamepad-configurator/)** in Chrome or Edge → **Firmware Flash** → **Connect** (pick the WinChipHead device) → select firmware and click **Flash**.
4. Unplug, **slide `BOOT0` back to `0`**, and plug back in to boot normally.

### Step 4: Play & Configure Online

- **Plug & Play**: Enumerates immediately as a DualShock 4 (`054C:09CC`) with no drivers.
- **Web Tuning**: Open the configurator and click **Connect**; after authorization, the board automatically reboots into config mode. Click **Save** to persist changes (and **Disconnect & Reboot** if you changed the polling rate).
- *(Fallback: if auto-switch fails, unplug, **hold `Share` while plugging back in**, then click Connect.)*

---

## 2. Features

| Feature | What It Does for You |
|---|---|
| **Up to 8000 Hz Polling** | Select `250 / 500 / 1000 / 2000 / 4000 / 8000 Hz` in the browser (default 1000 Hz); `125 µs` per report over High-Speed USB 2.0 (480 Mbps). |
| **JIT Late-Loading** | Optional per-profile digital PLL + TIM4 late-loading minimizes sample-to-USB latency; disable anytime for legacy hubs/hosts. |
| **Stick Axis Inversion & Calibration** | If a compatible stick's axis polarity is reversed, tick **Invert Axis** in the browser (**Note: TMR/Hall sticks must still be PS5/DualSense spec — PS4-spec sensors will burn out**); includes a 4-step calibration wizard and independent L/R deadzones. |
| **26-Input Remap & Debounce** | Remap all 18 standard buttons + 8 extended `BTN1–BTN8` inputs to single, chorded, or disabled outputs with `0–50 ms` debounce. |
| **8-Slot Macro Engine** | Record live from your gamepad or edit steps manually, with `BLOCK_TRIGGER` enabled by default. |
| **4 Profiles + Blind Switch** | Store 4 profiles onboard and switch in-game by holding **`Share + △/□/○/×` for 3s**. |

---

## 3. Hardware & Pinout

### 3.1 MCU & Architecture Summary

- **MCU**: CH32V307VCT6 (RISC-V QingKe V4F, RV32IMACXW @ 144 MHz, 288 KB Flash / 32 KB RAM)
- **USB**: High-Speed USB 2.0 (480 Mbps, internal PHY on `PB6` D− / `PB7` D+)
- **Clock Tree**: HSE 8 MHz → SYSCLK 144 MHz; `PCLK1 = 72 MHz`; `PCLK2 = 72 MHz` (`ADC = 72/6 = 12 MHz ≤ 14 MHz` limit)
- **Sticks**: Dual ADC1+ADC2 regular simultaneous + DMA1 Normal without IRQs (**4.33 µs** for 2 ranks, 50 µs timeout guard)
- **Storage**: `40 KB` (`0x08036000`–`0x0803FFFF`), 5 power-safe A/B sector pairs
- **Debug**: No user LED on v0.2.0; `PA13/PA14` SWD preserved (JTAG disabled); `PA2` = `USART2_TX` (115200 8N1)

### 3.2 Stick & Button Pinout (v0.2.0)

**Stick ADC Pins** (`LX` and `RX` inverted in firmware via `4095 - raw`):

| Axis | Pin | ADC Channel | Axis | Pin | ADC Channel |
|---|---|---|---|---|---|
| `LX` | `PC4` | `ADC1 / Ch14` | `RX` | `PA6` | `ADC2 / Ch6` |
| `LY` | `PC5` | `ADC1 / Ch15` | `RY` | `PA5` | `ADC2 / Ch5` |

**Button GPIO Pins** (`L1 (PE7)` and `R1 (PB10)` use internal pull-down, active-high; all others use internal pull-up, active-low):

| Button | Pin | Button | Pin | Button | Pin | Button | Pin |
|---|---|---|---|---|---|---|---|
| D-Pad Up | `PE9` | △ `Y` | `PE15` | **L1** (active-high) | **`PE7`** | `L3` | `PA7` |
| D-Pad Down | `PE11` | ○ `B` | `PE14` | **R1** (active-high) | **`PB10`** | `R3` | `PE1` |
| D-Pad Left | `PE10` | × `A` | `PE13` | `L2` (digital) | `PB0` | `PS` | `PE12` |
| D-Pad Right | `PE8` | □ `X` | `PB11` | `R2` (digital) | `PB1` | `Share` (boot mode) | `PB12` |
| `Options` | `PB14` | `Touchpad` | `PB13` | `BTN1–BTN7` | `PD1–PD7` | `BTN8` | `PB3` |

---

## 4. Build & Flash

- **Clone Repo (with Submodules)**:
  ```bash
  git clone --recursive https://github.com/P1nkDog/8khz-ds4-gamepad-ch32v307.git
  ```
- **IDE / Toolchain**: MounRiver Studio 2.5.0 / 3.x opening **`firmware/`** (`riscv-none-embed-gcc` 8.2.0, `-march=rv32imacxw -mabi=ilp32 -Os`).
- **CLI Rebuild**: `cd firmware/obj && make -B all`
- **WebUSB Flash**: Slide `BOOT0` to `1`, connect to PC, open **Firmware Flash** in the [Web Configurator](https://p1nkdog.github.io/ds4-gamepad-configurator/), flash your `.bin`/`.hex`/`.elf` (or pick an online release), then slide `BOOT0` back to `0`.
- **SWD Flash**: Connect **WCH-LinkE** to `PA13 (SWDIO)`, `PA14 (SWCLK)`, `GND`, `3V3`.

---

## 5. Configuration, Protocol & Storage

- **Dual-Mode Boot**: `usb_desc_init()` samples `PB12` (low = CDC `0331:0001`) or `BKP->DATAR1/DATAR2` soft-switch flags (set by Feature Report `0xF0` `"P1NKCDC!"`, cleared on boot).
- **MSP v1 Protocol (API `0.2`)**: 19 commands (`0x01–0x04` basic, `0x10–0x14` config groups, `0x15–0x1A` 5-step stick calibration, `0x1B` macro snapshot, `0x1C–0x1D` profile switch, `0x1E` JIT diagnostics) with 50 ms partial-frame timeout.
- **Dual-Layer A/B Flash**: Global layer (`0x08036000`–`0x08037FFF`) + 4 Profile slots (`0x08038000`–`0x0803FFFF`), byte-compared before erasing to preserve Flash endurance.
- **DS4 Report**: 64-byte Input Report `0x01` (`0x1B` battery/USB); Feature `0xF1` intentionally STALLed.

---

## 6. Directory Structure

```text
firmware/             CH32V307 firmware & MounRiver Studio root
  App/                main loop, TinyUSB config (tusb_config.h)
  Bsp/                board init, IRQs, clock tree, Link.ld
  Config/             dual-layer A/B Flash config engine
  Driver/             ds4 / gamepad / input / joystick / msp / cdc / usb / timer / stat
  TinyUSB/            TinyUSB 0.21 (git submodule)
hardware/             PCB & hardware releases (v0.1.0, v0.2.0)
configurator/         Web configurator (git submodule: ds4-gamepad-configurator)
tools/                Host utilities & latency benchmark suite (tools/latency_benchmark/)
docs/                 Project documentation
```

---

## 7. Attribution, License & Disclaimer

- **Attribution**: [TinyUSB](https://github.com/hathach/tinyusb) (MIT), WCH CH32V307 EVT, [GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE), [betaflight](https://github.com/betaflight/betaflight).
- **Software / Firmware**: [GPL-3.0](LICENSE). Derivative works must also be open-sourced under GPL-3.0.
- **Hardware / PCB / 3D Models**: [CERN-OHL-S v2](hardware/LICENSE).
- **Disclaimer**: For personal technical learning and research only; not affiliated with Sony Interactive Entertainment. DualShock and PlayStation are trademarks of their respective owners. No official private keys or copyrighted firmware files are included.

---

## 8. Performance Firmware: Options, Usage & Validation

This fork adds USB ACK phase capture, ADC DMA timeout recovery, and an optional low-latency joystick noise gate on top of the v0.2.0 architecture. **These changes are not a hardware performance certification**; latency, jitter, and long-term stability must be measured on the actual board.

### 8.1 Default behavior

| Item | Default / behavior | Notes |
|---|---|---|
| USB polling | Configurator-selectable, up to 8000 Hz | 8 kHz means a 125 µs USB interval, not an ADC sample rate |
| USB JIT | Existing per-profile JIT switch | Test on a direct high-speed host port first; disable JIT if a host/hub shows compatibility issues |
| ADC | ADC1 + ADC2 regular simultaneous, DMA1 Normal | Keeps the existing 12 MHz ADC clock and sample time; no paper-only speedup at the cost of accuracy |
| ADC timeout | 50 µs | On timeout, DMA requests are disabled, ADCs are restarted, the incomplete scan is discarded, and the last complete sample is retained |
| Stick noise gate | Enabled by default, 2 ADC counts | Suppresses only tiny changes within 2 counts of the current output; larger movement passes immediately; no moving average |
| Calibration | Uses unfiltered ADC samples | The noise gate is bypassed during calibration |

### 8.2 Disable adaptive stick filtering

The filter is a compile-time option. It does not change Flash configuration layout, MSP packet sizes, or compatibility with existing saved profiles. Open firmware/Driver/joystick/joystick.h and locate:

```c
#define JOYSTICK_FILTER_ENABLE 1
```

- Keep 1 to enable the low-latency adaptive noise gate (default).
- Set to 0 to bypass filtering and map raw ADC samples directly.
- JOYSTICK_FILTER_NOISE_GATE_COUNTS defaults to 2u. Only consider 1u or 3u after measuring the raw-mode baseline.

You may also define JOYSTICK_FILTER_ENABLE=0 in compiler preprocessor symbols to override the header default. Perform a clean rebuild and flash the resulting firmware. No web configurator change is required.

### 8.3 Build and flash this fork

```bash
git clone --recursive https://github.com/ez2009/8khz-ds4-gamepad-ch32v307.git
cd 8khz-ds4-gamepad-ch32v307/firmware/obj
make -B all
```

Alternatively, open firmware/ in MounRiver Studio, select the Release/obj configuration, run Clean, then Build. Make sure the firmware artifact was built from this fork's current master, not the upstream repository or an older online release.

The flashing sequence remains: BOOT0 to 1 → flash via WebUSB/WCH-Link → BOOT0 to 0 → power-cycle. Back up existing configuration before the first upgrade.

### 8.4 Recommended performance test sequence

1. Establish a baseline with JIT disabled at 1000 Hz and 8000 Hz.
2. Enable JIT and repeat with the same host, port, cable, and capture settings.
3. Compare filtering enabled and disabled. Capture at least 10 seconds per state; also run a 30-minute stability test.
4. Measure stick and button latency separately. Record average, P99, P99.9, maximum, USB ACK intervals, NAK/drop counts, and JIT late misses.
5. Do not judge by average latency alone. A lower average with worse P99.9, maximum latency, or dropped reports is not a successful optimization.

See the [latency benchmark guide](tools/latency_benchmark/README.md) for probe wiring, capture, and report commands. Enable LAT_PROBE_ENABLE only during measurement and restore it to 0 afterward so the probe does not reserve extended-button GPIO pins.

### 8.5 Next PCB revision

The published hardware remains v0.2.0; firmware changes do not modify the existing PCB. The analog-input, power-return, decoupling, USB high-speed routing, and impedance review checklist for the next revision is documented in [Hardware v0.3.0 engineering notes](hardware/v0.3.0/README.md).

**Important:** Do not label v0.2.0 Gerbers as “fully optimized” before schematic/PCB net review, DRC, impedance verification, fabrication, and physical measurements are complete. This repository does not claim latency or stability figures that have not been measured.