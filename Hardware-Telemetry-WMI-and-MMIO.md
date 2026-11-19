# 硬件遥测与显示控制

本页汇总 PCI/MCHBAR 物理内存遥测、WMI 热键事件 `OSD_CODE`、SMBIOS 内存与固件解析、显示色彩/亮度/Gamma 矩阵计算公式，以及系统级 CPU/GPU/磁盘/无线控制底层机制。

---

## 1. PCI 与 MCHBAR MMIO 核显遥测

### 1.1 北桥 PCI `(0, 0, 0)` 探测与基址掩码
通过 `\\.\ACPIDriver` IOCTL `0x9C40A4A0` 读取 PCI `Bus 0, Dev 0, Func 0`：
- `Offset 0x00`：`VendorID`（Intel 固定为 `0x8086 = 32902`）
- `Offset 0x02`：`DeviceID`（支持 Tiger Lake：`0x9A00/0x9A14/0x9A26/0x9A36`；Alder Lake：`0x4660/0x4668/0x4648/0x4670/0x4663/0x4650/0x4641/0x4621/0x4601/0x4629/0x4609/0x4602/0x460A`）
- `Offset 0x48` (`72`)：`MCHBAR` 物理基地址：
  - **BC / KC（Tiger Lake）**：`MCHBAR = PciRead32(0,0,0,72) & 0x7FFFFE0000`
  - **RC / AC（Alder Lake）**：`MCHBAR = PciRead32(0,0,0,72) & 0x3FFFFFE0000`

### 1.2 MCHBAR MMIO 寄存器映射（`IOCTL 0x9C40A494`）

| 相对偏移（Hex / Dec） | 寄存器名称 | 数值解析逻辑 |
|---|---|---|
| `+0x5948` (`22856`) | `GT_PERF_STATUS` | iGPU 当前核心频率倍频 |
| `+0x5998` (`22936`) | `RP_STATE_CAP` | `(val & 0xFF0000) >> 16` 为最大 RPn 倍频能力 |
| `+0x599C` (`22940`) | `TEMPERATURE_TARGET` | `(val & 0xFF0000) >> 16` 为 `TjMax`（°C） |
| `+0x59C0` (`22976`) | `THERM_STATUS_GT` | 核显实时温度 `TjMax - digitalOffset` |
| `+0x5F60` (`24416`) | `BCLK_FREQ` | 基准外频（`BCLK_BASE = 100000.0`，`slice_ratio_unit = 16.666`） |

---

## 2. WMI 事件、`OSD_CODE` 与 SMBIOS 解析

### 2.1 EC 热键与状态 WMI 事件（`\\.\Root\WMI`）
监听 WQL 事件查询 **`SELECT * FROM AcpiTest_EventULong`**，从事件属性 `ULong` 读取 16 位 `OSD_CODE`：

| `OSD_CODE`（Dec / Hex） | 事件含义 | `OSD_CODE`（Dec / Hex） | 事件含义 |
|---|---|---|---|
| `1` (`0x01`) | Caps Lock 状态变更 | `164` (`0xA4`) | 飞行模式热键 |
| `2` (`0x02`) | Num Lock 状态变更 | `167` (`0xA7`) | FanBoost 强冷开关 |
| `3` (`0x03`) | Scroll Lock 状态变更 | `176` (`0xB0`) | 性能模式切换热键 |
| `59..63` (`0x3B..0x3F`) | 单色键盘背光亮度 `0..4` 档 | `179` (`0xB3`) | 单白键盘背光更新 |
| `64` / `65` (`0x40/0x41`) | WinKey 锁定 / 解锁 | `183` (`0xB7`) | 麦克风静音热键 |
| `184` (`0xB8`) | Fn 锁状态切换 | `185` (`0xB9`) | 键盘背光模式循环 |
| `189` (`0xBD`) | 电源适配器状态变更 | `190` (`0xBE`) | 满充超 24 小时告警 (`CF24HR`) |
| `191` (`0xBF`) | ERM 电池阈值触发 | `192` (`0xC0`) | Benchmark 模式切换 |

### 2.2 SMBIOS 原始二进制表（`root\WMI`）
查询 `MSSMBios_RawSMBiosTables` 读取 `SMBiosData` 字节流：
- **Type 0 (`BIOSInformation`)**：偏移 `4`=Vendor, `5`=Version, `8`=Date。
- **Type 1 (`SystemInformation`)**：Manufacturer, ProductName, Version, SerialNumber, Family。
- **Type 17 (`MemoryDevice`)**：解析内存通道容量、速率（MHz）及模组厂商/料号。

---

## 3. 显示亮度、色温与全屏色彩矩阵

1. **屏幕亮度与关屏**：
   - WMI `root\WMI`：`WmiMonitorBrightness`（读取 `CurrentBrightness`）与 `WmiMonitorBrightnessMethods.WmiSetBrightness(uint.MaxValue, targetBrightness)`。
   - 关闭显示器：`SendMessageW(0xFFFF, 0x0112 /*WM_SYSCOMMAND*/, 0xF170 /*SC_MONITORPOWER*/, 2)`。
2. **归一化参数换算**：
   - 对比度矩阵系数：`c = 1.0 + (Contrast - 50.0) * 0.01`
   - 色彩亮度偏移：`setbrightness = 10.0 + ColorBrightness * 0.9`
3. **256 阶 Gamma Ramp（`SetDeviceGammaRamp`）**：
   - 先用 Tanner Helland 算法将色温 `kelvin`（`kelvin / 100`）换算为 `m_ColortempatueRGB[0..2]`。
   - 对每通道 `i ∈ {R, G, B}` 与每阶 `j ∈ [0..255]` 计算：
     - `delta = ((ColorAdj[i] / 2.0 - 127.0) + (TempRGB[i] / 2.0 - 127.0) + setbrightness) * 255`
     - `ramp[j] = clamp(pow(j / 256.0, 1.0 / gamma) * 65535.0 + delta, 0, 65535)`
4. **全屏色彩矩阵（`Magnification.dll` `MagSetFullscreenColorEffect`）**：
   - 下发 5×5 `MAGCOLOREFFECT` 对比度矩阵：主对角线前 3 项为 `c`，第 4、5 项为 `1.0`，第 5 行前 3 项平移量为 `(1.0 - c) / 2.0`；饱和度矩阵基于 Rec.601 权重 `(0.3086, 0.6094, 0.0820)`。

---

## 4. 系统传感器与无线开关底层接口

| 子系统 | 底层系统接口与读取机制 |
|---|---|
| **混合架构 CPU** | 调用 Win32 `GetLogicalProcessorInformationEx`（核心拓扑与 L1/L2/L3 缓存）、`GetSystemCpuSetInformation`（区分 `INTEL_CORE 0x40` P 核与 `INTEL_ATOM 0x20` E 核）及 `CallNtPowerInformation` |
| **SATA / NVMe 磁盘** | WMI 枚举 `Win32_DiskDrive` / `Win32_IDEController` / `Win32_SCSIController` / `MSStorageDriver_FailurePredictData`；打开 `\\.\PhysicalDrive%d` 与 `\\.\Scsi%d:`，分别走 `ATA_PASS_THROUGH` / `SMART_RCV_DRIVE_DATA` 与 `IOCTL_STORAGE_QUERY_PROPERTY`（含 Intel RST/Samsung/JMicron/ASMedia/Realtek NVMe 透传），最多支持 56 块盘 |
| **NVIDIA 独显** | 通过 `nvapi_QueryInterface`（核心接口 ID：`0x0d258bb5`, `0x34c0b13d`, `0x52b76d12`, `0x60ded2ed`, `0x891fa0ae`, `0x8c45954d`, `0xc181947a`, `0xd22bdd7e`, `0xd2561b69`, `0xd7c61344`, `0xdcb616c3`, `0xe3640a56`, `0xe543c540`, `0xe9c425a1`, `0xfa579a0f`, `0xfdfc7d49`）读写温度、负载、频率、P-State、显存与温控上限 |
| **Intel 显卡 / DXGI** | `CreateDXGIFactory1` 枚举适配器描述、VID/DID/SubSysID、显存与 LUID；Arc/DG2 独显通过 Intel Graphics Control Library (`ControlLib.dll` `ctl*` 接口) 读取温度与频率 |
| **Windows 飞行模式** | `CoCreateInstance(CLSID_RadioManager {581333f6-28db-41be-bc7a-ff201f12f3f6})` 获取 `IID_IRadioManager {db3afbfb-08e6-46c6-aa70-bf9a34c30ab7}`，通过虚表 `vtbl+0x28`（`GetSystemRadioState`）与 `vtbl+0x30`（`SetSystemRadioState`）翻转开关 |
