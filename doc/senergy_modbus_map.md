# Technical Specification: Senergy Modbus RTU/TCP Protocol Map

## 1. Physical Layer & Application Parameters
* **Target & Tested Hardware:** Polycab PSIS-3.6K-SM1 (Single-Phase 3.6kW Inverter) and Senergytec white-labeled solar inverters
* **Transmission Protocol:** Modbus TCP (Direct encapsulated encapsulation over Port 502) or Modbus RTU (RS485 half-duplex)
* **Byte/Word Ordering:** Big-Endian (High byte transmitted first, High word transmitted first for 32-bit entities)
* **Default Unit ID (Slave Address):** 1
* **Supported Function Codes:** `0x03` (Read Holding Registers), `0x06` (Write Single Register), `0x10` (Write Multiple Registers)

## 2. Register Layout Reference

### Hardware Profiles & Identification Zone (Read Only)
| Hex Address | Dec Address | Size (Words) | Data Type | Encoding / Scale | Parameter Name |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0x1A00` | 6656 | 8 | STRING | ASCII | Device Model Variant |
| `0x1A10` | 6672 | 8 | STRING | ASCII | Production Serial Number |
| `0x1A18` | 6680 | 1 | U16 | Raw (0x1234 = V12.34) | Protocol Revision Code |
| `0x1A46` | 6726 | 1 | U16 | 1 W | Nominal Output Power capacity |

### Environmental & Grid Telemetry Parameters (Read Only)
| Hex Address | Dec Address | Size (Words) | Data Type | Scale Factor | Engineering Unit | Parameter Name |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `0x1001` | 4097 | 1 | U16 | 0.1 | V | Phase A Grid Voltage |
| `0x1002` | 4098 | 1 | U16 | 0.01 | A | Phase A Grid Output Current |
| `0x1003` | 4099 | 2 | S32 | 0.1 | W | Phase A Active Power Component |
| `0x1005` | 4101 | 1 | U16 | 0.01 | Hz | Mains Grid Frequency |
| `0x1006` | 4102 | 1 | U16 | 0.1 | V | Phase B Grid Voltage (3-Phase) |
| `0x100B` | 4107 | 1 | U16 | 0.1 | V | Phase C Grid Voltage (3-Phase) |
| `0x1010` | 4112 | 1 | U16 | 0.1 | V | String DC Voltage Array 1 |
| `0x1011` | 4113 | 1 | U16 | 0.01 | A | String DC Current Array 1 |
| `0x1012` | 4114 | 2 | U32 | 0.1 | W | Computed MPPT 1 Input Power |
| `0x1014` | 4116 | 1 | U16 | 0.1 | V | String DC Voltage Array 2 |
| `0x101C` | 4124 | 1 | S16 | 1.0 | °C | Internal Power Stage Temperature |
| `0x101D` | 4125 | 1 | U16 | Discrete | Enum Map | Operational State Mode Indicator |
| `0x101E` | 4126 | 2 | U32 | Discrete | Bitmask | Hard Fault / Protection Code Registry |

### Cumulative Energy Counters (Read Only)
| Hex Address | Dec Address | Size (Words) | Data Type | Scale Factor | Engineering Unit | Parameter Name |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `0x1021` | 4129 | 2 | U32 | 1.0 | kWh | Total Lifetime Accumulative Yield |
| `0x1023` | 4131 | 2 | U32 | 1.0 | Hours | Cumulative Feed-in Active Hours |
| `0x1027` | 4135 | 2 | U32 | 1.0 | Wh | Today's Daily Energy Yield |
| `0x1037` | 4151 | 2 | S32 | 0.1 | W | Combined Grid Active Power |

### Inverter Operating Mode Discrete Mapping (`0x101D / 4125`)
* `0`: Initializing / Self-Test Routine
* `1`: Standby Wait Mode
* `2`: Grid-Tied Generation Active
* `3`: Fault Condition Triggered
* `4`: Remote Shutdown Command Active
