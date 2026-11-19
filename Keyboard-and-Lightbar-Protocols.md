# 键盘背光与灯带协议

本页详述 4 类硬件灯光控制底层协议：ITE USB HID 单键 RGB 键盘、ITE USB HID 17 灯珠灯带、EC 寄存器直控单色/单白键盘与灯带，以及 NUC WMI / USB-Serial 灯效协议。

---

## 1. ITE 单键 RGB 键盘 HID 协议（`VID 0x048D` / `PID 0x6006`）

### 1.1 设备匹配与布局读取
- **USB HID 标识**：`VID = 0x048D (1165)`，`PID = 0x6006 (24582)`，`Usage = 0x01`。
- **UsagePage**：`0xFF03 (65283)`（第二代多区/单键；部分四区设备为 `0xFF12 (65298)` 或 `0xFF02 (65282)`）。
- **物理键数识别**：读取 `EC 1852 (0x73C)`：
  - `25` -> 85 键；`17` -> 86 键；`73` -> 87 键；`65` -> 88 键。

### 1.2 9 字节 Feature Report 控制指令集
所有 Feature Report 固定长度为 `9` 字节，第 `0` 字节固定为 Report ID `0x00`，第 `1` 字节为命令码：

| 命令码 (`buf[1]`) | 完整 9 字节报文布局 | 字段说明 |
|---|---|---|
| `0x08` | `[0x00, 0x08, Control, Effect, Speed, Light, ColorIndex, Direction, Save]` | 设置灯效主控；`Control`: `1=Off, 2=Default, 3=Welcome, 4=Night`；`Save`: `0=临时, 1=写入NV` |
| `0x09` | `[0x00, 0x09, 0x02, Level, 0, 0, 0, 0, 0]` | 设置整体亮度等级 `Level` |
| `0x14` | `[0x00, 0x14, ColorLoop, Index, R, G, B, 0, 0]` | 写入色板颜色；`Index = 1..7`，`ColorLoop` 为色块总数（`<7` 时填入实际块数） |
| `0x16` | `[0x00, 0x16, 0x00, RowIndex, 0, 0, 0, 0, 0]` | 选定后续 Output Report 写入的矩阵行号 `RowIndex (0..5)` |
| `0x1A` | `[0x00, 0x1A, 0x00, Enable, Time, 0, 0, 0, Save]` | 设置背光空闲自动关闭使能与超时（开关电源时 `Time = 4`） |
| `0x80` | 写 `[0x00, 0x80, 0..]` 后读回 `GetFeature` | 读取固件版本：`buf[1]==0x80` 时 `buf[2..5]` 为 `Ver_High, Ver_Low, Ver_Test, Ver_Customer` |
| `0x88` | 写 `[0x00, 0x88, 0..]` 后读回 `GetFeature` | 读取当前灯效：`buf[2..7]` 为 `Control, Effect, Speed, Light, ColorIndex, Direction` |

### 1.3 内置灯效 ID 编码
- `1=Static`, `2=Breathing`, `3=Wave`, `4=Reactive`, `5=Rainbow`, `6=Ripple`, `8=Nomo`, `9=Marquee`, `10=Raindrop`, `12=Stack`, `13=Impact`, `14=Aurora`, `15=Neon`, `17=Spark`, `18=Flash`, `19=Mix`, `21=Gaming`, `22=RippleO`, `23=Alphabet`, `24=StarSpark`, `25=StarHitting`, `33=Thinking`, `34=Music`, `51=UserMode (0x33)`。
- **EC 按键触发联动**：当开启 `4(Reactive)`、`6(Ripple)`、`14(Aurora)` 或 `17(Spark)` 且 `Direction == 1` 时，需将 `EC 1857` 置位 `bit3`（`Data |= 0x08`）启用按键扫描触发。

### 1.4 126 键 UserMode（`Effect = 51`）矩阵帧格式
1. 下发 `0x08` 切换至 `Effect = 51`（`Control=2, ColorIndex=0`）。
2. 按 `row = 0..5` 遍历 6 行（每行 21 键，共 `126` 键）：
   - 先发送 `0x16` Feature Report 指定行索引 `row`。
   - 物理行索引反向映射为 `hwRow = 5 - row`（键索引 `keyIdx = hwRow * 21 + col`，`col = 0..20`）。
   - 通过 HID Output 管道写入 **65 字节** 平面帧，**按 B-G-R 分平面排列**：
     - `out[0] = 0x00`, `out[1] = 0x00`
     - `out[2..22]`：本行 21 键 `Blue` 分量
     - `out[23..43]`：本行 21 键 `Green` 分量
     - `out[44..64]`：本行 21 键 `Red` 分量

---

## 2. ITE 前灯带 HID 协议（`VID 0x048D` / `PID 0x6009`）

- **HID 标识**：`VID = 0x048D (1165)`，`PID = 0x6009 (24585)`，`Usage = 0x01`，`UsagePage = 0xFF03 (65283)`。
- **灯珠规模**：物理灯珠 `17` 颗（中心索引 `8`，半宽 `9`），帧对齐长度 `21` 颗（`2 + 21 * 3 = 65` 字节）。
- **灯效 ID**：`32=Static`, `33=Mix`, `34=Music`, `51=UserMode`, `52=MVA (语音助手)`, `65=CPUFreq`, `66=BatteryChargeState`。
- **帧推送差异**：
  - 使用 **`0x12`** 替代键盘的 `0x16`：`[0x00, 0x12, 0x02, startIndex, 0, 0, 0, 0, 0]`（默认 `startIndex = 2`）。
  - 65 字节 Output Report 采用 **交错 B-G-R 排列**：对每颗灯珠 `i = 0..20`，`out[2 + i*3] = B`, `out[3 + i*3] = G`, `out[4 + i*3] = R`。

---

## 3. EC 寄存器直控键盘背光与灯带

### 3.1 EC 单色 RGB / 单白光键盘（`EC 1897..1902`, `1991`, `2026..2030`）
- **颜色值缩放**：UI 取值 `0..100`（步进 `2`），写入 EC 前除以 `2`（有效范围 `0..50`）；读出时乘以 `2` 并上限截断为 `100`。
  - AC RGB 地址：`EC 1897 (R)`, `1898 (G)`, `1899 (B)`（默认出厂颜色 `1900..1902`）。
  - DC RGB 地址：`EC 2028 (R)`, `2029 (G)`, `2030 (B)`。
- **控制字节位域（AC：`EC 2026`；DC：`EC 2027`）**：
  - `bit[2:0]`：亮度档位 `0..4`（`1=001b`, `2=010b`, `3=011b`, `4=100b`）。
  - `bit3`：`syncToEC` 标志（主动下发置 `1`，响应 EC 热键回调同步置 `0`）。
  - `bit4`：背光总关闭位（`1 = Off`, `0 = On`）。
  - `bit5`：七彩/彩虹循环模式（`1 = Colorful`, `0 = Monocolor`）。
- **EC 休眠计时器**：`EC 1991` 的 `bit0` 控制 EC 硬件级背光自动熄灭定时器开关。

### 3.2 EC 前灯带（`EC 1864..1867`）
- `EC 1864` 控制位：
  - 开关：保留 `Data & 0xFA` 后写 `0x01`（开）或 `0x05`（关）。
  - 模式：保留 `Data & 0x72` 后，单色呼吸写 `0x01`、单色常亮写 `0x09`、彩虹呼吸写 `0x81`、彩虹常亮写 `0x89`。
- `EC 1865 / 1866 / 1867`：写入 `R_level * 2`, `G_level * 2`, `B_level * 2`。

---

## 4. 传统 NUC WMI LED 与 USB-Serial LED 协议

### 4.1 WMI LED 方法集
通过 WMI 调用以下方法控制多色/双色面板指示灯（返回码 `0x00=成功`, `0xE1=不支持`, `0xE2=未定义设备`, `0xE3=EC无响应`, `0xE4=参数无效`, `0xEF=未知错误`）：
- `QueryLed`：`[0, 0, 0, 0]` 获取 LED 类型；`[1, Led, 0, 0]` 查颜色类型；`[2, Led, 0, 0]` 查支持指示器；`[3, Led, Indicator, 0]` 查控制项。
- `NewGetLedStatus`：读取当前 LED 与指示器状态。
- `SetIndicatorOptionLedType`：参数 `[Led, Indicator, 0, 0]` 设置指示器类型（CPU/HDD/WiFi/Ethernet/PowerState/PowerLimit/Software/Disable）。
- `SetValueIndicatorOptionLedType`：参数 `[Led, Indicator, Index, Value]` 设置颜色、亮度、呼吸/闪烁频率。
- `AppNotify`：保存 BIOS 默认灯效配置。

### 4.2 USB-Serial 多区灯条（`VID 067B` / `PID 2323`）
- 基于 PL2303 USB 串口控制器（`VID=067B`, `PID=2323`），支持 4 个物理区域通道：`'A'`（Skull）、`'B'`（Bottom Left）、`'C'`（Bottom Right）、`'D'`（Front）。
- 支持文本命令：`"DISCONNECT"`、`"RESET_ALL_PATTERN"`、`"COMMAND_DELAY"`（命令间延时 `1000 ms`）、`"DISABLE_ALL"`、`"ENABLE_ALL"`；色彩使用 FastLED HSV 映射表换算 RGB。
