# 音频 APO、摄像头与在席接口

本页记录音频 DSP/APO 本地 RPC 协议、Intel HSA 降噪 `PROPERTYKEY` 规范、Intel 摄像头扩展驱动 `CustomDevice` IOCTL，以及人类在席检测（HUP）管道与 ETW 触发机制。

---

## 1. Sound Research Audio APO RPC 协议

### 1.1 RPC 端点与接口标识
- **RPC Interface UUID**：`{a00e7603-27b5-4a1a-8452-d001f41188a9}` **v1.0**
- **协议序列**：`ncalrpc`（本地过程调用）
- **支持端点列表**：
  - `SECOMNRpcEndpoint.{2F0652D5-A8C1-4125-9DE2-115DFCD3504B}`
  - `SECOMNURpcEndpoint.{CCBDEF5B-9C8F-4201-BCC6-1BD65C658EB0}`
  - `SECOMNU1RpcEndpoint.{0B88B8D8-BCF8-4078-B8D3-BD8B53B4BE5F}`
  - `SECOMNU2RpcEndpoint.{8E1EDBD3-B9FB-4C95-BD61-28F049D3DB45}`
  - `SECOMNURRpcEndpoint.{9E662B02-9756-4D81-81A6-63BA063CEAEA}`
  - `SECOMNBRpcEndpoint.{01658F7C-8D44-4C40-987D-439EFF293F04}`

### 1.2 全部 62 个 RPC Opnum（`0..61`）映射表

| Opnum | 接口方法名 | Opnum | 接口方法名 |
|---|---|---|---|
| `0` | `ISEAPOCOMAPI_Initialize` | `31` | `ISEAPOCOMAPI_CancelReceiveDataChange` |
| `1` | `ISEAPOCOMAPI_Free` | `32` | `ISEAPOCOMAPI_GetEndpointFxPropertyValue` |
| `2` | `ISEAPOCOMAPI_GetEndpointIDs` | `33` | `ISEAPOCOMAPI_SetEndpointFxPropertyValue` |
| `3` | `ISEAPOCOMAPI_GetEndpoint` | `34` | `ISEAPOCOMAPI_SetUserProfileW` |
| `4` | `ISEAPOCOMAPI_FreeEndpoint` | `35` | `ISEAPOCOMAPI_GetUserProfileW` |
| `5` | `ISEAPOCOMAPI_GetEndpointPropertyValue` | `36` | `ISEAPOCOMAPI_GetUserProfiles` |
| `6` | `ISEAPOCOMAPI_SetAPOType` | `37` | `ISEAPOCOMAPI_CopyUserProfile` |
| `7` | `SetEndpointPropertyValue`（保留原生槽） | `38` | `ISEAPOCOMAPI_DeleteUserProfile` |
| `8` | `ISEAPOCOMAPI_GetEngineName` | `39` | `ISEAPOCOMAPI_SetUserProfileAlias` |
| `9` | `ISEAPOCOMAPI_SetIOConfig` | `40` | `ISEAPOCOMAPI_GetUserProfileAlias` |
| `10` | `ISEAPOCOMAPI_GetIOConfig` | `41` | `ISEAPOCOMAPI_GetEndpointFxPropertyValueEx` |
| `11` | `ISEAPOCOMAPI_SetUserProfile` | `42` | `ISEAPOCOMAPI_SetEndpointFxPropertyValueEx` |
| `12` | `ISEAPOCOMAPI_GetUserProfile` | `43` | `ISEAPOCOMAPI_GetEndpointIDsEx` |
| `13` | `ISEAPOCOMAPI_SetContentType` | `44` | `ISEMISCAPI_OpenBrowser` |
| `14` | `ISEAPOCOMAPI_GetContentType` | `45` | `ISEMISCAPI_IsBrowserExtensionInstalled` |
| `15` | `ISEAPOCOMAPI_SetUserParameter` | `46` | `ISEAPOCOMAPI_GetDetectedContentType` |
| `16` | `ISEAPOCOMAPI_GetUserParameter` | `47` | `ISEAPOCOMAPI_OutputDebugString` |
| `17` | `ISEAPOCOMAPI_ResetUserParameters` | `48` | `ISEMISCAPI_GetDefaultBrowser` |
| `18` | `ISEAPOCOMAPI_GetLastError` | `49` | `ISEAPOCOMAPI_ReceiveParamChangeEx` |
| `19` | `ISEAPOCOMAPI_GetLastWindowsError` | `50` | `ISEAPOCOMAPI_StartReceiveConfigChange` |
| `20` | `ISEAPOCOMAPI_SetUserParameterEx` | `51` | `ISEAPOCOMAPI_StartReceiveParamChange` |
| `21` | `ISEAPOCOMAPI_GetUserParameterEx` | `52` | `ISEAPOCOMAPI_StartReceiveDataChange` |
| `22` | `ISEAPOCOMAPI_ResetUserParameter` | `53` | `ISEAPOCOMAPI_GetEndpointVolume` |
| `23` | `ISEAPOCOMAPI_GetEndpointEx` | `54` | `ISEAPOCOMAPI_SetEndpointVolume` |
| `24` | `ISEAPOCOMAPI_ActivateEndpoint` | `55` | `ISEAPOCOMAPI_GetUserParamInfos` |
| `25` | `ISEAPOCOMAPI_DeactivateEndpoint` | `56` | `ISEAPOCOMAPI_GetAPIVersion` |
| `26` | `ISEAPOCOMAPI_ReceiveConfigChange` | `57` | `ISEAPOCOMAPI_GetEndpointFxPropertyValueEx2` |
| `27` | `ISEAPOCOMAPI_CancelReceiveConfigChange` | `58` | `ISEAPOCOMAPI_SetEndpointFxPropertyValueEx2` |
| `28` | `ISEAPOCOMAPI_ReceiveParamChange` | `59` | `ISEAPOCOMAPI_StartReceiveStateChange` |
| `29` | `ISEAPOCOMAPI_CancelReceiveParamChange` | `60` | `ISEAPOCOMAPI_ReceiveStateChange` |
| `30` | `ISEAPOCOMAPI_ReceiveDataChange` | `61` | `ISEAPOCOMAPI_CancelReceiveStateChange` |

### 1.3 音频用户参数 ID 与全局掩码
- `APOType` 取值：`AnyOutput`、`Headphones`；`ContentType` 取值：`AnyContent`、`Voice`、`Movie`、`Gaming`。
- 全局修改掩码：`GLOBAL_MASK = 0x8000`（`32768`），下发全局参数时使用 `0x8000 | ParamId`：
  - `0`: `POWER_ON`
  - `1`: `BASS_LEVEL`
  - `2`: `DETAIL_LEVEL`
  - `3`: `VOICE_LEVEL`
  - `4`: `SURROUND_LEVEL`
  - `5`: `ENABLE_EQ`
  - `6..15`: `EQ_BAND1_LEVEL..EQ_BAND10_LEVEL`
  - `16`: `ID_BYPASS_ALL`
  - `17..21`: `HAS_AUTO_PRESET`、`ENABLE_AUTO_PRESET`、`ENDPOINT_HAS_AUTO_PRESET`、`HAS_EARCAL`、`ENDPOINT_HAS_EARCAL`
- 默认场景 GUID：`{bca6155f-e5ad-4cc4-b4a-a998cdefa747}`。

---

## 2. Intel HSA APO RPC 与 `PROPERTYKEY`

### 2.1 `gHsaApoRpcEndpoint` 接口规范
- **RPC 通道**：`ncalrpc:[gHsaApoRpcEndpoint]`
- **RPC Interface UUID**：`{f69709c6-acfe-42a1-a889-6af17e350b29}` **v1.0**
- **Opnum 映射**：`0` = `GetEndpoints`，`1` = `GetList`，`2` = `GetFxProperty`，`3` = `SetFxProperty`。

### 2.2 音频降噪与会议模式 `PROPERTYKEY`
Windows 11（`Build >= 22000`）需使用 `Ex2` 接口并传入上下文 GUID `{9150BAF2-B024-47D1-913B-8586F8202AB8}`：

| 控制功能 | `fmtid` (GUID) | `pid` | 值域说明 |
|---|---|---|---|
| 禁用全部音效 (`DisableAllEffects`) | `{1da5d803-d492-4edd-8c23-e0c0ffee7f0e}` | `5` | `0 = 启用`，`1 = 全部禁用` |
| 智能降噪开关 (`DnsOnOff`) | `{cebecd49-7ebb-4dac-9e86-8a2572d4bfe5}` | `120` | `0 = 关闭`，`1 = 开启` |
| 会议通话模式 (`ConferenceCallProfile`) | `{cebecd49-7ebb-4dac-9e86-8a2572d4bfe5}` | `121` | `0 = Voice（单人语音）`，`1 = Conference（多人会议）` |

---

## 3. Intel 摄像头扩展驱动 CustomDevice IOCTL

通过 WinRT `CustomDevice` 以排他读写模式打开设备接口 GUID **`{E5323777-F976-4F5B-9B55-B94699C46E44}`**，下发设备类型 `0x9000` (`36864`) 的自定义 IOCTL（接口版本 `1.802` = `66338`）：

| Function 值 | 访问 / 缓冲模式 | 功能与数据结构说明 |
|---|---|---|
| `3840` (`0xF00`) | `Read / Buffered` | `GetIntfCaps`：返回 `ApiVer` 与能力位掩码 `Capabilities` |
| `3841` (`0xF01`) | `Write / Read / Buffered` | `SetECC` / `GetECC`：眼神接触校正（Eye Contact Correction） |
| `3842` (`0xF02`) | `Write / Read / Buffered` | `SetBlur` / `GetBlur`：背景虚化（`IACAM_BC_MODE_BLUR = 0`） |
| `3842` (`0xF02`) | `ReadWrite / DirectInput` | `SetVBG`：虚拟背景替换，传入 `1920×1080` NV12 `IACAM_BGN_IMAGE_BUFFER` |
| `3843` (`0xF03`) | `Write / Read / Buffered` | `SetFaceFraming` / `GetFaceFraming`：自动人脸框选（`Mode: Basic/SR`，`PaddingMode: Natural/Blur`） |
| `3845` (`0xF05`) | `Write / Buffered` | `SetPLC`：低光增强 / 隐私遮挡控制 |
| `3846` (`0xF06`) | `Write / Buffered` | `SetFaceEnhance`：面部增强强度（`Low=1, Medium=2, High=3`） |

---

## 4. 人类在席检测（HUP）IPC 与 ETW 触发器

1. **WCF 命名管道接口**：`net.pipe://localhost/v1/sensing/hup`（`ProtectionLevel.EncryptAndSign`），按 `LOCK (WOA)`、`WAKE (WAL)`、`NOLOCKONPRESENCE (NLOP)`、`ADAPTIVEDIMMING (AD)` 四通道订阅靠近/离开事件及毫米级距离遥测（`PROXIMITY`）。
2. **ETW 按需服务触发器（`IntelCst Service`）**：
   - 使用 `QueryServiceConfig2(SERVICE_CONFIG_TRIGGER_INFO = 8)` 查询触发器配置。
   - 通过 `EventRegister` / `EventWriteString` / `EventUnregister` 向 ETW Provider GUID **`{F8445F8F-18D5-4076-A2C0-9D1669782993}`** 写入 Unicode 字符串 **`"Start"`** 或 **`"Stop"`** 触发服务启停。
