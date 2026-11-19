# ACPI 驱动与 IOCTL 协议

底层硬件寄存器、EC RAM、PCI 配置空间与物理内存 MMIO 均通过内核态 WDF 驱动暴露的符号链接设备 **`\\.\ACPIDriver`**（内核路径 `\DosDevices\ACPIDriver`）进行访问。

---

## 1. 驱动底层求值机制

内核驱动本身不硬编码主板寄存器偏移，而是将用户态 `DeviceIoControl` 请求转发给下游 ACPI 设备对象：
- 发送标准 Windows ACPI 请求 **`IOCTL_ACPI_EVAL_METHOD`（`0x32C004`）**。
- 统一调用 BIOS DSDT/SSDT 中的 4 字符 ACPI 控制方法 **`AeiC`**（输入缓冲区中按小端 32 位打包为 `0x43696541`）。
- 驱动内部按参数数量分派至 3 个求值分支：
  - **1 参数分支**：单参数读取或状态触发
  - **2 参数分支**：地址读取（如 EC/MMIO/PCI 读）或自定义指令（`CUSTOMCTL`）
  - **3 参数分支**：地址 + 数据写入（如 EC/MMIO/PCI 写）
- 对 EC 读写与 SMAPC 表查询分别封装了 `ECRE`、`ECWRITE` 与 `SMAPCTABLE` 调用。

---

## 2. 全部 IOCTL 控制码映射表

所有 IOCTL 均基于 `FILE_DEVICE_UNKNOWN` / 自定义设备类型 `40000` (`0x9C40`)、`METHOD_BUFFERED` (`0`) 构建：

| 十六进制 IOCTL | 十进制值 | 输入缓冲 (`DWORD[]`) | 输出宽度 | 功能说明 |
|---|---|---|---|---|
| `0x9C406400` | `2621465600` | `[Port]` | 1B | 传统 I/O 端口读（`UCHAR`） |
| `0x9C406404` | `2621465604` | `[Port]` | 2B | 传统 I/O 端口读（`USHORT`） |
| `0x9C406408` | `2621465608` | `[Port]` | 4B | 传统 I/O 端口读（`ULONG`） |
| `0x9C40A440` | `2621482048` | `[Port, Val]` | — | 传统 I/O 端口写（`UCHAR`） |
| `0x9C40A444` | `2621482052` | `[Port, Val]` | — | 传统 I/O 端口写（`USHORT`） |
| `0x9C40A448` | `2621482056` | `[Port, Val]` | — | 传统 I/O 端口写（`ULONG`） |
| `0x9C40A480` | `2621482112` | `[Addr]` | 4B | CMOS / 自定义空间读 |
| `0x9C40A484` | `2621482116` | `[Addr, Val]` | — | CMOS / 自定义空间写 |
| `0x9C40A488` | `2621482120` | `[EcAddr]` | 1B (低8位) | **EC RAM 字节读** |
| `0x9C40A48C` | `2621482124` | `[EcAddr, Val]` | — | **EC RAM 字节写** |
| `0x9C40A490` | `2621482128` | `[PhysAddr]` | 1B | 物理内存 MMIO 字节读 |
| `0x9C40A494` | `2621482132` | `[PhysAddr]` | 4B | **物理内存 MMIO DWORD 读（用于 MCHBAR）** |
| `0x9C40A498` | `2621482136` | `[PhysAddr, Val]` | — | 物理内存 MMIO 字节写 |
| `0x9C40A49C` | `2621482140` | `[PhysAddr, Val]` | — | 物理内存 MMIO DWORD 写 |
| `0x9C40A4A0` | `2621482144` | `[PciAddr]` | 1/2/4B | **PCI Express 配置空间读** |
| `0x9C40A4A4` | `2621482148` | `[PciAddr, Val]` | — | PCI Express 配置空间写 |
| `0x9C40A4C0` | `2621482176` | `[Addr]` | 4B | ACPI IO 读 |
| `0x9C40A4C4` | `2621482180` | `[Addr, Val]` | — | ACPI IO 写 |
| `0x9C40A4C8` | `2621482184` | `[Addr]` | 4B | Index/Data IO 读 |
| `0x9C40A4CC` | `2621482188` | `[Addr, Val]` | — | Index/Data IO 写 |
| `0x9C40A4D0` | `2621482192` | `[Addr]` | 4B | 临时扩展读通道 1 |
| `0x9C40A4D4` | `2621482196` | `[Addr]` | 4B | 临时扩展读通道 2 |
| `0x9C40A4D8` | `2621482200` | `[Addr]` | 4B | 临时扩展读通道 3 |
| `0x9C40A4DC` | `2621482204` | `[Addr, Val]` | — | 临时扩展写通道 1 |
| `0x9C40A4E0` | `2621482208` | `[Addr, Val]` | — | 临时扩展写通道 2 |
| `0x9C40A4E4` | `2621482212` | `[Addr, Val]` | — | 临时扩展写通道 3 |
| `0x9C40A500` | `2621482240` | `[Arg]` | 4B | SMAPC 表查询 |
| `0x9C40A504` | `2621482244` | `[4CC, Input]` | 1B | **自定义 ACPI 控制（Intel DTT 场景切换）** |

---

## 3. 地址打包规则与读写时序逻辑

### 3.1 打开设备与缓冲区格式
- 设备句柄打开参数：`CreateFile("\\\\.\\ACPIDriver", GENERIC_READ | GENERIC_WRITE, FILE_SHARE_READ | FILE_SHARE_WRITE, NULL, OPEN_EXISTING, 0, NULL)`。
- **读操作**：输入缓冲区为 `4` 字节 `int32`（目标地址）；输出缓冲区为 `4` 字节 `int32`（按位宽截取 `& 0xFF`、`& 0xFFFF` 或完整 `0xFFFFFFFF`）。
- **写操作**：输入缓冲区为 `8` 字节 `int32[2]`（`[0] = 地址/命令字`，`[1] = 写入值`）；输出缓冲区为 `4` 字节。

### 3.2 PCI 配置空间寻址打包
PCI 读写 IOCTL（`0x9C40A4A0` / `0x9C40A4A4`）的 32 位地址参数按大端字段顺序拼接：
```text
PciAddr = (bus << 24) | (device << 16) | (function << 8) | offset
```
> 注意：若分两次读取 32 位高/低字来拼装 64 位寄存器（如 `MCHBAR`），高 32 位需左移 `32` 位后按位或 `((uint64_t)high << 32) | low`；仅在 4GB 以下物理地址空间（高 32 位为 `0`）时直接相加才不会出错。

### 3.3 自定义控制码 `"TTTD"`（Intel DTT 切换）
调用 `0x9C40A504` 切换 Intel Dynamic Tuning Technology (DTT) 热/功耗策略时：
- 输入 `DWORD[0]`：字符串 `"TTTD"` 按 ASCII 字节序转小端 `0x44545454`。
- 输入 `DWORD[1]`：由 GPU 模式、CPU 模式与风扇模式打包的 8 位参数：
```text
Input = (gpumode << 6) + (cpumode << 4) + fanmode
```

### 3.4 EC 访问并发与节流要求
- 所有 EC RAM 读写事务必须全局串行加锁（建议锁超时 `2000 ms`）。
- 每次完成 `0x9C40A488`（EC 读）或 `0x9C40A48C`（EC 写）后需等待 **`6 ms`**，以避免 EC ACPI 通道发生命令拥塞或超时丢包。
