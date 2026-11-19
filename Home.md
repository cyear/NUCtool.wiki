# Gaming Laptop Hardware & Firmware Control Wiki

本 Wiki 系统整理了 Intel 移动游戏本及 NUC 平台底层硬件控制接口、ACPI/EC 寄存器映射、风扇曲线与功耗调优协议、电池充放电控制、RGB 键盘/灯带 HID 协议、硬件遥测（PCI/MCHBAR/WMI/SMBIOS）以及音频/视觉扩展控制接口的完整地址定义与读写逻辑。

---

## 快速导航

| 主题页面 | 内容概要 |
|---|---|
| [[ACPI 驱动与 IOCTL 协议\|ACPI-Driver-and-IOCTL-Protocol]] | `\\.\ACPIDriver` 22 个 IOCTL、ACPI `'AeiC'` 方法包、`'TTTD'` DTT 编码、PCI/MMIO 寻址与串行时序 |
| [[EC RAM 寄存器地址表\|EC-RAM-Register-Map]] | 电池、温度、风扇、CPU/GPU 功耗限值、键盘背光与灯带全量 EC 地址索引 |
| [[性能模式与风扇曲线控制\|Performance-Power-and-Fan-Curve]] | PL1/PL2/PL4、TCC、cTGP/Dynamic Boost、风扇模式字 `1873` 与 RAM 风扇曲线 `3840..3935` 握手协议 |
| [[电池充电与速率调度\|Battery-and-Charge-Scheduler]] | 充电上限 `EC 1977`、24 小时满充/ERM 保护 `EC 1990` 与分时充电速率 `EC 2012..2017` |
| [[键盘背光与灯带协议\|Keyboard-and-Lightbar-Protocols]] | ITE HID `0x048D:0x6006`/`0x6009` 报文格式、126 键 BGR 矩阵、EC 单色/单白光背光、WMI/串口 LED |
| [[硬件遥测与显示控制\|Hardware-Telemetry-WMI-and-MMIO]] | `MCHBAR` MMIO、WMI 事件 `OSD_CODE`、SMBIOS、Gamma Ramp/Magnification 矩阵与传感器接口 |
| [[音频 APO、摄像头与在席接口\|Audio-APO-Camera-and-Presence-Interfaces]] | 音频 APO `ncalrpc` 62 个 Opnum、`gHsaApoRpcEndpoint` 与 `PROPERTYKEY`、摄像头 IOCTL、HUP/ETW 接口 |

---

## 平台硬件识别矩阵（PCI `0:0:0` + `0x2C`）

通过读取 PCI Bus `0`, Device `0`, Function `0` 配置空间偏移 `0x2C`（十进制 `44`）的 32 位 SubSystem ID（SVID/SDID），区分各代硬件平台及特性支持：

| 平台代号 | PCI `(0,0,0,0x2C)` 十六进制 | 十进制值 | 典型硬件代际 | 关键硬件特性与差异 |
|---|---|---|---|---|
| **BC** | `0x20978086` / `0x20988086` | `546799750` / `546865286` | 早期移动平台 | 性能模式切换、Thermal Zone 温度、电池最大功率上限 `60W` |
| **KC** | `0x30178086` / `0x30188086` | `806846598` / `806912134` | 11th Gen (Tiger Lake) | DTT `TTTD`、EC 默认功耗/风扇表、dGPU cTGP/Dynamic Boost (`1859..1862`)、ITE Per-Key 键盘 (`0x6006`) + EC 灯带 (`1864..1867`) |
| **RC** | `0x30228086` / `0x30238086` | `807567494` / `807633030` | 12th Gen 轻薄平台 | 分时充电速率 (`2012..2017`)、ITE HID 灯带 (`0x6009`)、EC 单白光背光 (`2026..2027`)、MCHBAR iGPU、`60W` 电池上限 |
| **AC** | `0x30288086` / `0x30298086` | `807960710` / `808026246` | 12th Gen (Alder Lake) | EC 单色 RGB 背光 (`1897..1902`, `2026..2030`)、MCHBAR iGPU、Intel Arc/DG2 独显遥测 |

### 独显模块编码（`EC 2003` / `0x7D3`）

读取 `EC 2003` 获取板载 NVIDIA GPU 功耗规格等级（`GPU_MODULE`）：

| `EC 2003` 值 | 十六进制 | 硬件规格标识 |
|---|---|---|
| `48` | `0x30` | `GN20_E3` |
| `64` | `0x40` | `GN20_E4` |
| `80` | `0x50` | `GN20_E5` |
| `96` | `0x60` | `GN20_MAXQ` |
| `112` | `0x70` | `GN20_E7` |
| `128` | `0x80` | `GN20_P0` |
| `144` | `0x90` | `GN20_P1` |
| 其他 | — | `OTHERS` |
