# esp32s3_ble_ibeacon_demo

> 基于 ESP-IDF 与 Bluedroid 的 iBeacon 收发演示工程。核心是一个可复用的 C++ 组件 `IBeaconManager`，把 BLE 控制器初始化、GAP 事件分发、iBeacon 报文拼装与解析都封装在类内部，应用层只需注册两个回调即可开始扫描或广播。

## 功能特性

- **接收模式（RECEIVER）**：以 `BLE_SCAN_TYPE_ACTIVE` 主动扫描，从 GAP 扫描结果中筛出 iBeacon 广播包，回调中直接给出 UUID、major、minor、measured power、RSSI 和原始广播数据。
- **发送模式（SENDER）**：按 iBeacon 标准拼接 30 字节 Manufacturer Specific Data，用 `esp_ble_gap_config_adv_data_raw()` 下发，以 `ADV_TYPE_NONCONN_IND` 不可连接广播持续发射。
- **一键初始化蓝牙**：构造函数内完成 `nvs_flash_init` → 释放经典蓝牙内存 → `esp_bt_controller_init/enable(ESP_BT_MODE_BLE)` → `esp_bluedroid_init/enable`。
- **严格报文校验**：`isIBeaconPacket()` 同时校验长度必须为 `0x1E`（30 字节）且前 9 字节与内置 iBeacon 头完全一致，避免误报。
- **状态回调**：扫描/广播的 start/stop 四个 GAP 完成事件统一转成 `status_callback(bool success, const char *event)`。
- 附带一个可直接 `idf.py build` 的独立示例工程 `components/IBeaconManager/example/iBeacon_scan`。

## 目录结构

```text
esp32s3_ble_ibeacon_demo/
├── CMakeLists.txt              # 顶层工程：project(ble_ibeacon_demo)
├── sdkconfig                   # 预置配置：ESP32-S3 + Bluedroid + BLE 4.2
├── main/
│   ├── CMakeLists.txt          # GLOB_RECURSE 收集源码，PRIV_REQUIRES bt IBeaconManager
│   └── main.cpp                # app_main：注册回调 → start()
└── components/IBeaconManager/
    ├── CMakeLists.txt          # REQUIRES bt nvs_flash
    ├── include/IBeaconManager.h    # 类声明、回调类型、iBeacon 帧结构体
    ├── src/IBeaconManager.cpp      # 初始化、GAP 回调、报文解析
    └── example/iBeacon_scan/       # 独立示例工程（含自己的 main/ 与 sdkconfig）
```

## iBeacon 广播帧格式

`IBeaconManager.h` 中用两个 `__attribute__((packed))` 结构体描述整帧，共 30 字节：

```cpp
typedef struct {                 // 9 字节
    uint8_t  flags[3];           // 02 01 06
    uint8_t  length;             // 0x1A（26）
    uint8_t  type;               // 0xFF（Manufacturer Specific Data）
    uint16_t company_id;         // 0x004C（Apple），空中字节 4C 00
    uint16_t beacon_type;        // 0x1502，空中字节 02 15
} IBeaconHead;
typedef struct {                 // 21 字节
    uint8_t proximity_uuid[16];
    uint16_t major;              // 大端
    uint16_t minor;              // 大端
    int8_t  measured_power;      // 1m 处校准 RSSI，如 0xC5 = -59
} IBeaconVendor;
typedef struct { IBeaconHead head; IBeaconVendor vendor; } IBeaconData;  // 30 字节
```

字节布局（偏移从广播数据第 0 字节算起）：

| 偏移 | 长度 | 字段 | 说明 |
| --- | --- | --- | --- |
| 0 | 3 | Flags | `02 01 06`：AD 长度 2、类型 0x01、值 0x06 |
| 3 | 1 | Length | `0x1A`，其后 AD 结构长度 26 |
| 4 | 1 | AD Type | `0xFF` |
| 5 | 2 | Company ID | `0x004C`（Apple Inc.） |
| 7 | 2 | Beacon Type | `0x1502`（iBeacon 标识） |
| 9 | 16 | Proximity UUID | 原样透传给回调 |
| 25 | 2 | Major | 大端，解析时经 `endianChangeU16()` 转主机序 |
| 27 | 2 | Minor | 大端，同上 |
| 29 | 1 | Measured Power | `int8_t`，回调中以 `measured_power` 给出 |

解析入口在 `handleScanResult()`：只处理 `ESP_GAP_SEARCH_INQ_RES_EVT`，校验通过后把 `ble_adv` 强转为 `IBeaconData*`，主/次编号用 `endianChangeU16()` 换成主机字节序再交给应用。

## IBeaconManager API

| 接口 | 说明 |
| --- | --- |
| `IBeaconManager(Mode mode)` | 构造函数，`mode` 取 `IBeaconManager::SENDER` 或 `RECEIVER`；构造时即完成 NVS 与 BT 协议栈初始化 |
| `esp_err_t start()` | 注册 GAP 回调，再按模式下发扫描参数或广播数据；未初始化时返回 `ESP_FAIL` |
| `setIBeaconFoundCallback(cb)` | 接收模式：每解析到一个 iBeacon 调用一次 |
| `setStatusCallback(cb)` | 通用：广播/扫描 start/stop 的结果通知 |
| `setBeaconParams(uuid, major, minor, measured_power)` | 仅发送模式生效，内部自动做大端转换 |

回调签名（见 `include/IBeaconManager.h`）：

```cpp
typedef void (*IBeaconFoundCallback)(uint8_t *adv_data, uint8_t adv_data_len,
    const esp_bd_addr_t addr,        // 发射端 MAC，即 param->scan_rst.bda
    const uint8_t uuid[16],          // UUID 原始字节
    uint16_t major, uint16_t minor, int8_t measured_power, int8_t rssi);

typedef void (*StatusCallback)(bool success, const char *event);  // "Scanning start" 等
```

## 扫描与广播参数

接收模式（`configureReceiver()`，BLE 时间单位 0.625 ms）：

| 参数 | 值 | 含义 |
| --- | --- | --- |
| `scan_type` | `BLE_SCAN_TYPE_ACTIVE` | 主动扫描，会发 SCAN_REQ |
| `own_addr_type` | `BLE_ADDR_TYPE_PUBLIC` | 使用公共地址 |
| `scan_filter_policy` | `BLE_SCAN_FILTER_ALLOW_ALL` | 不过滤 |
| `scan_interval` | `0x50` | 80 ms |
| `scan_window` | `0x30` | 48 ms（占空比 60%） |
| `scan_duplicate` | `BLE_SCAN_DUPLICATE_DISABLE` | 关闭去重，同一设备可持续上报 |

下发参数成功后由 `ESP_GAP_BLE_SCAN_PARAM_SET_COMPLETE_EVT` 触发 `esp_ble_gap_start_scanning(0)`，`0` 表示不设超时、持续扫描。

发送模式在 `ESP_GAP_BLE_ADV_DATA_RAW_SET_COMPLETE_EVT` 后启动广播：`adv_int_min` / `adv_int_max` = `0x20` / `0x40`（20 ms / 40 ms），`adv_type` = `ADV_TYPE_NONCONN_IND`，`channel_map` = `ADV_CHNL_ALL`（37/38/39 全信道）。

构造函数里预置的默认广播内容：UUID `FD A5 06 93 A4 E2 4F B1 AF CF C6 EB 07 64 78 25`，major `10167`，minor `61958`，measured power `0xC5`（-59 dBm）。

## 构建与运行

依赖 ESP-IDF（含 `bt`、`nvs_flash` 组件），仓库内未固定 IDF 版本号。

```bash
idf.py set-target esp32s3          # 仓库 sdkconfig 已是 esp32s3
idf.py build
idf.py -p PORT flash monitor       # 退出监视器：Ctrl-]
```

独立示例工程可直接：`cd components/IBeaconManager/example/iBeacon_scan && idf.py build flash monitor`。换用 ESP32 时执行 `idf.py set-target esp32`，并确认 menuconfig 中蓝牙仍为开启状态（`sdkconfig` 中 `CONFIG_IDF_TARGET="esp32s3"` 是提交时的目标）。

## 配置项

本组件**没有自带 Kconfig**，扫描参数、广播参数、默认 iBeacon 参数都是 `IBeaconManager.cpp` 中的硬编码值，修改后需重新编译。`idf.py menuconfig` 只能调整 ESP-IDF 通用蓝牙选项，`sdkconfig` 中已确认的关键项：

| 配置项 | 当前值 |
| --- | --- |
| `CONFIG_BT_ENABLED` | `y` |
| `CONFIG_BT_BLUEDROID_ENABLED` | `y`（非 NimBLE） |
| `CONFIG_BT_BLE_42_FEATURES_SUPPORTED` | `y` |
| `CONFIG_BT_CTRL_PINNED_TO_CORE` | `0`（控制器绑核 0） |
| `CONFIG_BT_CTRL_DFT_TX_POWER_LEVEL_P9` | `y`（默认 9 dBm） |

实际要改的通常是这三处：

- 扫描节奏 → `configureReceiver()` 的 `scan_interval` / `scan_window` / `scan_duplicate`
- 广播节奏与类型 → `gapCallback()` 中 `esp_ble_adv_params_t`
- 广播内容 → `setBeaconParams()`，或构造函数里的 `default_uuid` / `major` / `minor`

## 示例输出

```text
I (475) USER: Event: Scanning start, Success: Yes
I (475) IBEACON_MANAGER: Scanning start successfully
I (1165) USER: Adv data(30):
02 01 06 1a ff 4c 00 02 15 fd a5 06 93 a4 e2 4f b1 af cf 6e b0 76 47 82 05 01 00 02 00 d8
I (1165) USER: Found iBeacon:
I (1165) USER: UUID:
fd a5 06 93 a4 e2 4f b1 af cf 6e b0 76 47 82 05
I (1175) USER: Major: 256, Minor: 512, RSSI: -75
```

`main/main.cpp` 的回调还会逐字节打印发射端 MAC（`Addr: ...`）与原始 30 字节广播数据，便于核对 `measured_power` 等未单独打印的字段。

## 已知限制

- **单实例**：GAP 回调通过静态成员 `instance_` 回到对象，后构造的实例会覆盖前者，不支持同时开多路扫描/广播。
- **长度硬校验**：`isIBeaconPacket()` 要求 `adv_data_len == 0x1E`，广播包里若再拼接其它 AD 结构（或走 scan response）就会被丢弃。
- **参数不可配**：无 Kconfig、无运行时改参接口，改扫描窗口/周期必须改源码。
- **析构为空**：`~IBeaconManager()` 未停止扫描/广播、未释放 Bluetooth 资源，重复 `start()` 也会重复注册 GAP 回调。
- `handleStatusEvent()` 对四种事件统一读取 `param->adv_start_cmpl.status` 判别成功与否，该字段并非对所有事件都语义有效。
- 发送模式未校验 `setBeaconParams()` 传入全零 UUID（`configIBeaconData()` 会返回 `ESP_ERR_INVALID_ARG`，但错误仅打日志）；也未实现 RSSI 到距离的换算与 major/minor 白名单过滤。
- 根目录与示例目录各提交了一份 `sdkconfig`，修改其一不会同步另一份。
