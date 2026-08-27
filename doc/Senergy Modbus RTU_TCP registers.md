# Exhaustive Modbus Register Map Specification: Senergytec Inverters

* **Physical Transport:** Half-Duplex RS485 (Modbus RTU) or TCP/IP encapsulation (Modbus TCP)
* **Standard Network Listening Port:** 502  
* **Default Hex Data Alignment:** Big-Endian (MSB first for single bytes, High Word first for multi-register 32-bit parameters)
* **Register Space Target Type:** Holding Registers (Accessed natively via Function Code `0x03` for Reading, `0x06` for Single Write, `0x10` for Preset Multiple Writes)

---

## 1. DEVICE PROFILE & FACTORY DATA BLOCK

* These registers serve as fixed hardware identifiers. 
* All string-encoded rows pull a sequence of adjacent 16-bit registers where each word packages two standalone ASCII character elements.

| Hex Address | Dec Address | Total Registers | Core Data Type | Scale Factor | Engineering Unit | Data Field Profile Description | Access |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`0x1A00`** | 6656 | 8 | STRING | — | ASCII | Complete Product Model Variant Designation | RO |
| **`0x1A10`** | 6672 | 8 | STRING | — | ASCII | Factory Manufacturing Production Serial Number | RO |
| **`0x1A18`** | 6680 | 1 | UINT16 | 0.01 | Raw Hex | Modbus Protocol Map Version ID (e.g., `0x0115` = V1.21) | RO |
| **`0x1A19`** | 6681 | 4 | STRING | — | ASCII | Internal Control Microcontroller Firmware Version | RO |
| **`0x1A46`** | 6726 | 1 | UINT16 | 1.0 | W | Factory Rated Nominal Apparent Power Capability | RO |
| **`0x1A47`** | 6727 | 1 | UINT16 | — | Discrete | Number of Independent Internal MPPT Channels | RO |

---

## 2. METRIC REAL-TIME TELEMETRY STREAM (BLOCK A)

* Registers pulling instantaneous AC grid side dynamics, tracking operational thresholds, frequency tracking, and core temperature performance loops.

| Hex Address | Dec Address | Total Registers | Core Data Type | Scale Factor | Engineering Unit | Data Field Profile Description | Access |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`0x1001`** | 4097 | 1 | UINT16 | 0.1 | V | AC Grid Inversion Phase A Root Mean Square Voltage | RO |
| **`0x1002`** | 4098 | 1 | UINT16 | 0.01 | A | AC Grid Inversion Phase A Generated Output Current | RO |
| **`0x1003`** | 4099 | 2 | INT32 | 0.1 | W | AC Phase A True Active Real Power Output | RO |
| **`0x1005`** | 4101 | 1 | UINT16 | 0.01 | Hz | Instanstaneous Synchronized Grid Frequency | RO |
| **`0x1006`** | 4102 | 1 | UINT16 | 0.1 | V | AC Grid Inversion Phase B Voltage *(Three-Phase Models)* | RO |
| **`0x1007`** | 4103 | 1 | UINT16 | 0.01 | A | AC Grid Inversion Phase B Current *(Three-Phase Models)* | RO |
| **`0x1008`** | 4104 | 2 | INT32 | 0.1 | W | AC Phase B True Active Real Power Output *(Three-Phase)* | RO |
| **`0x100A`** | 4106 | 1 | UINT16 | 0.01 | Hz | Phase B Local Frequency Delta Tracking | RO |
| **`0x100B`** | 4107 | 1 | UINT16 | 0.1 | V | AC Grid Inversion Phase C Voltage *(Three-Phase Models)* | RO |
| **`0x100C`** | 4108 | 1 | UINT16 | 0.01 | A | AC Grid Inversion Phase C Current *(Three-Phase Models)* | RO |
| **`0x100D`** | 4109 | 2 | INT32 | 0.1 | W | AC Phase C True Active Real Power Output *(Three-Phase)* | RO |
| **`0x101C`** | 4124 | 1 | INT16 | 1.0 | °C | Internal Semiconductor Bridge Heat-Sink Temperature | RO |
| **`0x101D`** | 4125 | 1 | UINT16 | — | Discrete | Core Inverter Operational Mode Status Code (See Section 6) | RO |
| **`0x101E`** | 4126 | 2 | UINT32 | — | Bitmask | Critical System Hardware Protection Fault Log Array | RO |

---

## 3. PHOTOVOLTAIC STRING DC BUS INPUT REGISTERS (BLOCK B)

* Dedicated to individual panel strings feeding power into the discrete maximum power point tracking processing blocks.

| Hex Address | Dec Address | Total Registers | Core Data Type | Scale Factor | Engineering Unit | Data Field Profile Description | Access |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`0x1010`** | 4112 | 1 | UINT16 | 0.1 | V | Raw DC Voltage string array measurement for PV1 | RO |
| **`0x1011`** | 4113 | 1 | UINT16 | 0.01 | A | Raw DC Current string array measurement for PV1 | RO |
| **`0x1012`** | 4114 | 2 | UINT32 | 0.1 | W | Mathematically Computed Total Input Power for MPPT1 | RO |
| **`0x1014`** | 4116 | 1 | UINT16 | 0.1 | V | Raw DC Voltage string array measurement for PV2 | RO |
| **`0x1015`** | 4117 | 1 | UINT16 | 0.01 | A | Raw DC Current string array measurement for PV2 | RO |
| **`0x1016`** | 4118 | 2 | UINT32 | 0.1 | W | Mathematically Computed Total Input Power for MPPT2 | RO |
| **`0x1018`** | 4120 | 1 | UINT16 | 0.1 | V | Raw DC Voltage string array measurement for PV3 | RO |
| **`0x1019`** | 4121 | 1 | UINT16 | 0.01 | A | Raw DC Current string array measurement for PV3 | RO |
| **`0x101A`** | 4122 | 2 | UINT32 | 0.1 | W | Mathematically Computed Total Input Power for MPPT3 | RO |

---

## 4. ACCUMULATIVE TOTALIZING ENERGY COUNTERS (BLOCK C)

* Long term generation profiling metrics. 
* Note the critical scale differences between lifetime gross tracking calculations (`kWh`) and localized daily profiling arrays (`Wh`).

| Hex Address | Dec Address | Total Registers | Core Data Type | Scale Factor | Engineering Unit | Data Field Profile Description | Access |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`0x1021`** | 4129 | 2 | UINT32 | 1.0 | kWh | Continuous Total Lifetime Active Energy Production | RO |
| **`0x1023`** | 4131 | 2 | UINT32 | 1.0 | Hours | Cumulative Aggregated Synchronized Grid Connection Hours | RO |
| **`0x1027`** | 4135 | 2 | UINT32 | 1.0 | Wh | Real-Time Isolated Today Daily Generation Running Counter | RO |
| **`0x1037`** | 4151 | 2 | INT32 | 0.1 | W | Net Aggregated Active Power Balancing Counter (All Phases) | RO |

---

## 5. REVENUE-GRADE EXTERNAL METER / CT CLAMP MIRROR ZONE (HYBRID MODELS)

* If a dedicated external power meter or current transformer is hardwired to the inverter's expansion ports, the mirrored net system telemetry updates into this registry array block.

| Hex Address | Dec Address | Total Registers | Core Data Type | Scale Factor | Engineering Unit | Data Field Profile Description | Access |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`0x1300`** | 4864 | 2 | INT32 | 0.1 | W | Total Meter Phase R Grid Flow (+ Exported / - Imported) | RO |
| **`0x1302`** | 4866 | 2 | INT32 | 0.1 | W | Total Meter Phase S Grid Flow (+ Exported / - Imported) | RO |
| **`0x1304`** | 4868 | 2 | INT32 | 0.1 | W | Total Meter Phase T Grid Flow (+ Exported / - Imported) | RO |
| **`0x130A`** | 4874 | 2 | INT32 | 0.1 | W | Consolidated Internal House Load Consumption Active Value | RO |
| **`0x1332`** | 4914 | 2 | UINT32 | 10.0 | Wh | Today's Diurnal Aggregated Purchased Grid Import Energy | RO |
| **`0x1334`** | 4916 | 2 | UINT32 | 10.0 | Wh | Today's Diurnal Aggregated Surfeited Grid Export Energy | RO |

---

## 6. DISCRETE STATUS LOOKUP REFERENCE ENUMS

### Core Inverter Operating State (`Address: 4125 / 0x101D`)
When parsing the raw 16-bit word extracted from address 4125, map the base integer directly to these defined system states:

* **`0`** -> **Initializing**: Structural boot checks, hardware diagnostic procedures running.
* **`1`** -> **Standby**: DC bus thresholds low, awaiting panel ionization to build tracking voltage.
* **`2`** -> **Grid-Connected Generation Active**: Synchronized in phase with utility infrastructure. Normal load generation.
* **`3`** -> **System Fault State**: Active hardware level error tripped protection circuitry. Stop transmission.
* **`4`** -> **Shutdown Command Forced**: Remote configuration manually locked or disabled via external protocol registers.
