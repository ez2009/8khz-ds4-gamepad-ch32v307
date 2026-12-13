# CH32V307 DS4 8K 手柄 — v0.2.0

[English](README.md) | [简体中文](README.zh-CN.md)

**一块支持原生 8000 Hz 超低延迟的 PS4 开源手柄主板**：插上电脑直接免驱识别为 DualShock 4，打开 Chrome / Edge 网页就能改键、录宏、校准摇杆和刷固件，无需安装任何桌面软件。

- **在线网页配置器**：<https://p1nkdog.github.io/ds4-gamepad-configurator/> （[配置器仓库](https://github.com/P1nkDog/ds4-gamepad-configurator)）
- **当前版本**：固件 `0.2.0` / 硬件 `v0.2.0`

### 快速导航

| 角色 | 阅读范围 |
|---|---|
| **手柄玩家** | [第 1 节：快速上手](#1-快速上手) · [第 2 节：核心功能](#2-核心功能) |
| **DIY 焊接** | [第 1 节：快速上手](#1-快速上手) · [在线常见问题](https://p1nkdog.github.io/ds4-gamepad-configurator/) |
| **开发者** | [第 3 节：硬件与引脚](#3-硬件规格与引脚) · [第 4 节：编译与烧录](#4-编译与烧录) · [第 5 节：通信与存储](#5-配置通信与存储协议) |

---

## 1. 快速上手

### 第一步：PCB 打样与买料

v0.2.0 硬件设计文件位于 [`hardware/v0.2.0/`](hardware/v0.2.0/)：
- **Gerber 打样文件**：[`panel-v0.2.0.zip`](hardware/v0.2.0/panel-v0.2.0.zip)（推荐嘉立创，下单前可领免费打样券）
- **下单核心参数**：**4 层板** · **1.2 mm 板厚** · 勾选**需要阻抗**，叠层选 **`JLC04121H-7628`**
- **BOM 物料表**：[`BOM_panel v0.2.0.xlsx`](hardware/v0.2.0/BOM_panel%20v0.2.0.xlsx)（摇杆优先推荐 **TMR 摇杆**，务必买适配 **PS5 / DualSense** 的版本）
- **按键排线**：主板需搭配排线使用，支持 **PS4 原装排线**、**花明楼 V2.1 / V3SU 排线**，或 [helloworldztr](https://oshwhub.com/helloworldztr) 开源的 [ProShock ps4 FPC开源排线 - 立创开源硬件平台](https://oshwhub.com/helloworldztr/project_vedmiblb)（**注：作者仅实际测试过花明楼 V2.1 排线，其余排线未实测**）

### 第二步：焊接与上电前 1 分钟检查

1. 推荐使用加热台配合电烙铁焊接，完成后用 **99% 工业酒精 + 海绵块**清理助焊剂残留（特别是 **Type-C 接口内部**，残留焊油会导致反复断连）。
2. 主板右侧的 **`BOOT1` 0Ω 电阻**请焊接连接到 **`0`** 侧。
3. **上电前必测**：用万用表蜂鸣档确认 **`VCC` 与 `GND` 之间没有短路**，再插线通电。

### 第三步：浏览器烧录固件

1. 把主板底部的 **`BOOT0`** 滑动开关拨到 **`1`**，再用数据线连到电脑。
2. *（仅 Windows 首次）* 下载打开 [Zadig](https://zadig.akeo.ie/) → `Options` → `List All Devices` → 找到 USB ID 为 **`4348 55E0`** 的设备，安装 **WinUSB** 驱动。
3. 用 Chrome / Edge 打开 **[在线网页配置器](https://p1nkdog.github.io/ds4-gamepad-configurator/)** → 左侧进入 **「固件烧录」** → 点右上角 **「连接」** 选中 WinChipHead 设备 → 选最新固件点 **「烧录」**。
4. 烧录完成后拔线，**把 `BOOT0` 拨回 `0`** 再重新插线，主板就会以手柄模式启动。

### 第四步：插上玩 & 网页改键调参

- **直接插线即玩**：系统免驱识别为 PS4 DualShock 4 手柄（`054C:09CC`）。
- **打开网页调参**：打开在线配置器点右上角 **「连接」**，授权后网页会自动把主板切到配置模式；改完参数点顶部 **「保存」**，改了回报率再点一次 **「断开并重启」** 即可。
- *（如自动切换未响应，拔线后按住 **`Share` 键不放再插回电脑**即可手动进入配置模式。）*

---

## 2. 核心功能

| 功能 | 实际体验与用法 |
|---|---|
| **最高 8000 Hz 回报率** | 支持 `250 / 500 / 1000 / 2000 / 4000 / 8000 Hz` 六档网页切换（默认 1000 Hz）。8 kHz 下每 **125 µs** 上报一帧（原生 USB 2.0 高速 480 Mbps）。 |
| **极速晚装填 (JIT)** | 在配置器「主板」页可按配置开启 JIT（数字 PLL + TIM4 踩点晚装填），压低采样到发包的端到端延迟；接老旧扩展坞若遇兼容问题可随时关闭。 |
| **摇杆轴向反转 & 精细校准** | 若兼容摇杆输出方向相反，直接在网页勾选 **「轴向反转」** 即可（**注意：TMR / 霍尔摇杆仍须购买 PS5/DualSense 规格，装错 PS4 规格会烧毁传感器**）；支持 4 步校准向导与左右独立 12-bit 死区。 |
| **26 路自由改键 & 独立消抖** | 18 个标准按键 + 8 个扩展背键 `BTN1~BTN8` 全部支持单键、多键同时触发（组合键）与禁用，支持 `0~50 ms` 恒定毫秒消抖。 |
| **8 组宏录制** | 支持直接用手柄在线录制或手动编辑动作序列，默认触发时屏蔽原按键防冲突。 |
| **4 套配置 + 游戏内盲切** | 主板内置 4 套独立配置，开启盲切后在游戏模式下长按 **`Share + △/□/○/×` 满 3 秒**即可切换，断电记忆。 |

---

## 3. 硬件规格与引脚

### 3.1 MCU 与关键参数

| 项目 | 参数 |
|---|---|
| **MCU** | CH32V307VCT6（RISC-V 青稞 V4F，RV32IMACXW，144 MHz，288 KB Flash / 32 KB RAM，LQFP-100） |
| **USB** | USB 2.0 高速设备（480 Mbps），片内高速 PHY（`PB6` D- / `PB7` D+） |
| **时钟树** | HSE 8 MHz → SYSCLK 144 MHz；`PCLK1 = 72 MHz`；`PCLK2 = 72 MHz`（使 `ADC = 72/6 = 12 MHz ≤ 14 MHz` 手册上限） |
| **摇杆采样** | 双 ADC1 + ADC2 规则同步 + DMA1 Normal 无中断搬运（2-Rank 共 **4.33 µs**，50 µs 超时兜底） |
| **板载存储** | 片内 Flash 末尾 `40 KB`（`0x08036000`–`0x0803FFFF`），5 组 A/B 双扇区掉电保护 |
| **LED / 调试口** | v0.2.0 无板载用户 LED；`PA13/PA14` 为 SWD（已关闭 JTAG 释放 `PB3`）；`PA2` 为 `USART2_TX` 调试串口（115200 8N1） |

### 3.2 摇杆与按键引脚总表（v0.2.0）

**摇杆 ADC 引脚**（`LX` / `RX` 在固件中执行 `4095 - raw` 取反）：

| 轴 | 引脚 | ADC 通道 | 轴 | 引脚 | ADC 通道 |
|---|---|---|---|---|---|
| `LX` | `PC4` | `ADC1 / Ch14` | `RX` | `PA6` | `ADC2 / Ch6` |
| `LY` | `PC5` | `ADC1 / Ch15` | `RY` | `PA5` | `ADC2 / Ch5` |

**按键 GPIO 引脚**（除 `L1(PE7)`、`R1(PB10)` 为**内部下拉高电平有效**外，其余均为**内部上拉低电平有效**）：

| 功能 | 引脚 | 功能 | 引脚 | 功能 | 引脚 | 功能 | 引脚 |
|---|---|---|---|---|---|---|---|
| 十字上 `UP` | `PE9` | △ `Y` | `PE15` | **L1**（高有效） | **`PE7`** | `L3` | `PA7` |
| 十字下 `DOWN` | `PE11` | ○ `B` | `PE14` | **R1**（高有效） | **`PB10`** | `R3` | `PE1` |
| 十字左 `LEFT` | `PE10` | × `A` | `PE13` | `L2`（数字） | `PB0` | `PS` | `PE12` |
| 十字右 `RIGHT` | `PE8` | □ `X` | `PB11` | `R2`（数字） | `PB1` | `Share`（兼模式脚） | `PB12` |
| `Options` | `PB14` | `Touchpad` | `PB13` | `BTN1~BTN7` | `PD1~PD7` | `BTN8` | `PB3` |

---

## 4. 编译与烧录

- **克隆仓库（含子模块）**：
  ```bash
  git clone --recursive https://github.com/P1nkDog/8khz-ds4-gamepad-ch32v307.git
  ```
- **IDE / 编译器**：MounRiver Studio 2.5.0 / 3.x 打开 **`firmware/`** 目录（自带 `riscv-none-embed-gcc` 8.2.0，`-march=rv32imacxw -mabi=ilp32 -Os`）。
- **命令行重编**：
  ```bash
  cd firmware/obj
  make -B all
  ```
- **网页烧录（WebUSB）**：将 `BOOT0` 拨到 `1` 后连接电脑，打开[在线网页配置器](https://p1nkdog.github.io/ds4-gamepad-configurator/)「固件烧录」页，使用「本地烧录」选择编译产物 `.bin`/`.hex`/`.elf`（或使用「在线烧录」），烧录完成后将 `BOOT0` 拨回 `0` 重新上电。
- **SWD 烧录**：使用 **WCH-LinkE** 连接 `PA13 (SWDIO)`、`PA14 (SWCLK)`、`GND`、`3V3`，在 MRS 中点击 *Download* 或用 WCH-LinkUtility 烧录 `.hex` / `.bin`。

---

## 5. 配置通信与存储协议

- **双模式启动**：`usb_desc_init()` 上电采样 `PB12`（低电平 = CDC 模式 `0331:0001`）或命中 `BKP->DATAR1/DATAR2` 软切标志（由 DS4 Feature Report `0xF0` `"P1NKCDC!"` 触发，启动后即清零）。
- **MSP v1 协议（API `0.2`）**：共 19 条命令（`0x01~0x04` 基础控制、`0x10~0x14` 配置组、`0x15~0x1A` 五步校准、`0x1B` 宏快照、`0x1C~0x1D` 多配置切换、`0x1E` JIT 诊断），带 50 ms 半包超时复位。
- **Flash 双层 A/B 扇区**：全局硬件层（`0x08036000`–`0x08037FFF`）+ 4 套配置槽位（`0x08038000`–`0x0803FFFF`），写入前对比主扇区内容，完全一致则跳过擦写以保护 Flash 寿命。
- **DS4 报告**：64 字节输入报告 `0x01`（含 `0x1B` 满电 USB 状态），Feature `0xF1` 故意 STALL。

---

## 6. 目录结构

```text
firmware/             CH32V307 固件与 MounRiver Studio 工程根目录
  App/                主循环、TinyUSB 配置（tusb_config.h）
  Bsp/                板级初始化、中断向量、时钟树、Link.ld
  Config/             双层 A/B 扇区配置存储引擎
  Driver/             ds4 / gamepad / input / joystick / msp / cdc / usb / timer / stat
  TinyUSB/            TinyUSB 0.21（git 子模块）
hardware/             PCB 与硬件发布（v0.1.0、v0.2.0）
configurator/         网页配置器（git 子模块：ds4-gamepad-configurator）
tools/                逻辑分析仪延迟基准测试工具集（tools/latency_benchmark/）
docs/                 项目文档
```

---

## 7. 开源致谢、协议与免责声明

- **致谢**：[TinyUSB](https://github.com/hathach/tinyusb)（MIT）、WCH CH32V307 EVT、 [GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE)、[betaflight](https://github.com/betaflight/betaflight)。
- **软件与固件（Software / Firmware）**：采用 [GPL-3.0](LICENSE) 协议开源。衍生作品必须同样以 GPL-3.0 协议开源。
- **硬件与结构（Hardware / PCB / 3D Models）**：采用 [CERN-OHL-S v2](hardware/LICENSE) 协议开源。
- **免责声明**：本项目仅供个人技术学习与研究使用，与 Sony Interactive Entertainment 无任何关联。DualShock、PlayStation 等商标归其各自所有者所有。本项目不包含任何官方提取的私有密钥或受版权保护的固件文件。

---

## 8. 极限性能固件：编译选项、使用与验证

本 fork 在原有 v0.2.0 架构上增加了 USB ACK 相位捕获、ADC DMA 超时恢复，以及可关闭的低延迟摇杆噪声门。**这不是已完成硬件实测的性能认证**；最终延迟、抖动和稳定性必须按本节方法在实际板卡上验证。

### 8.1 当前默认行为

| 项目 | 默认值 / 行为 | 说明 |
|---|---|---|
| USB 回报率 | 配置器选择，最高 8000 Hz | 8 kHz 的 USB 帧间隔为 125 µs，不等于 ADC 采样率 |
| USB JIT | 沿用每配置槽位的 JIT 开关 | 建议先在直连主板的 USB 高速主机口测试；兼容性异常时关闭 JIT |
| ADC | ADC1 + ADC2 规则同步、DMA1 Normal | 保留 12 MHz ADCCLK 与当前采样时间，不以牺牲精度换取纸面速度 |
| ADC 超时 | 50 µs | 超时后禁用 DMA 请求、停止并重新使能 ADC，丢弃异常扫描，沿用上一组完整有效样本 |
| 摇杆噪声门 | 默认开启，门限 2 ADC counts | 仅压制相对当前输出不超过 2 counts 的微小变化；超过门限立即通过，不做移动平均 |
| 校准 | 使用未滤波 ADC 样本 | 校准期间噪声门旁路，避免改变校准极值与中心值 |

### 8.2 网页端切换滤波

日常使用不需要修改宏或重新编译。打开 `web-configurator/index.html` 所在的 HTTPS 网页，点击“连接手柄”，授权 DS4 HID 与 CDC 串口设备，即可：

- 开启 / 关闭低延迟自适应滤波；
- 将噪声门限调整为 0–32 ADC counts；
- 点击“应用并保存”，立即生效并写入板载 Flash；
- 点击“重启回游戏模式”，返回 DS4 HID 模式。

`JOYSTICK_FILTER_ENABLE` 和 `JOYSTICK_FILTER_NOISE_GATE_COUNTS` 现在只作为首次启动默认值，不再是日常切换入口。

### 8.3 编译与烧录本 fork

```bash
git clone --recursive https://github.com/ez2009/8khz-ds4-gamepad-ch32v307.git
cd 8khz-ds4-gamepad-ch32v307/firmware/obj
make -B all
```

也可以用 MounRiver Studio 打开 firmware/ 工程，选择 Release/obj 配置并执行 Clean，再 Build。烧录前确认产物来自本 fork 的当前 master，不要误用原作者仓库或旧版在线固件。

烧录流程仍与第 1、4 节相同：BOOT0 拨到 1 → WebUSB/WCH-Link 烧录 → BOOT0 拨回 0 → 重新上电。首次升级建议保留原配置备份。

### 8.4 推荐的性能测试顺序

1. 先用默认固件，关闭 JIT，记录 1000 Hz、8000 Hz 两组基线。
2. 开启 JIT，使用同一 USB 端口、线材、主机和采样参数重复测试。
3. 分别测试滤波开启与关闭；每种状态至少采集 10 秒，建议再做 30 分钟连续运行。
4. 摇杆与按键分开测量，记录平均值、P99、P99.9、最大值、USB ACK 间隔、NAK/丢帧和 JIT late-miss。
5. 不要只比较平均延迟：如果平均值下降但 P99.9、最大值或丢帧恶化，不应视为优化成功。

逻辑分析仪脚本、接线、采集和报告命令见 [延迟基准测试工具说明](tools/latency_benchmark/README.md)。测试时按该文档配置 LAT_PROBE_ENABLE；测试完成后务必恢复为 0，避免探针占用扩展按键 GPIO。

### 8.5 BL 一键烧录按键（v0.3.0 硬件要求）

下一版主板增加独立 **BL** 瞬时按键：拔掉 USB，按住 BL 后插入 USB，即进入 CH32V307 ROM ISP；网页配置器通过 WebUSB 连接并完成擦除、烧录、校验。烧录完成后拔线、松开 BL，再插入即可正常启动。该按键是 v0.3.0 的硬件改版要求，**当前 v0.2.0 板卡尚未具备此按键**；在完成可编辑 EDA 工程改版和实测前，不要把它当作现有板卡功能。

### 8.6 PCB 下一版优化说明

当前公开硬件仍是 v0.2.0。固件优化不会自动改变现有 PCB。下一版 PCB 的模拟输入、电源回流、去耦、USB 高速差分线与阻抗规则检查清单见 [硬件 v0.3.0 工程变更说明](hardware/v0.3.0/README.md)。

**重要：** 在没有完成原理图/PCB 工程逐网检查、DRC、阻抗计算、打样和实测前，不应把 v0.2.0 Gerber 标注为“已完成极限优化”。本仓库不会通过 README 宣称未经测量的延迟数字或稳定性指标。



## 9. 网页端摇杆滤波控制（Group 16）

固件新增全局配置组 **16（Joystick Filter）**，通过现有 MSP/CDC 配置协议读写：

- `enable`：`0` 关闭、`1` 开启；运行时立即生效，无需重新编译或重启。
- `noise_gate_counts`：`0..32` ADC counts；变化超过门限立即通过，不使用 EMA 平滑。
- `reserved[2]`：固定为 0。
- 修改后调用 `MSP_CMD_CONFIG_SAVE (0x12)` 保存到全局 A/B Flash 区，断电保留。

轻量网页面板已接入配置组 16，可读取、修改并保存参数。首次使用仍需先烧录包含 Group 16 的新固件。


## 10. 轻量网页控制面板

新增 `web-configurator/index.html`，提供独立的摇杆滤波开关、0–32 counts 门限、立即应用、Flash 保存和重启回游戏模式。页面使用 WebHID 发送项目已有的 `P1NKCDC!` 软切命令，再通过 Web Serial 与 CDC/MSP 通信；无需 CMD。

使用条件：桌面 Chrome/Edge、HTTPS 页面、固件已包含 Group 16。若部署到 GitHub Pages，请在仓库 Settings → Pages 中选择部署源后访问 `/web-configurator/`。首次连接分两步：第一次点击授权 DS4 HID 并切换到 CDC 模式；设备重新枚举后，再点击一次按钮并在串口窗口选择 `DS4 Configurator (0331:0001)`。这样可避免连续弹出两种 USB 权限窗口时浏览器丢失用户手势。

完整配置器（宏、按键映射、配置槽、固件升级）仍使用项目原有 configurator 子模块；轻量页面只负责本次新增的滤波功能。网页固件升级需设备进入 WCH ROM ISP，v0.3.0 新板计划使用 BL 键进入。

