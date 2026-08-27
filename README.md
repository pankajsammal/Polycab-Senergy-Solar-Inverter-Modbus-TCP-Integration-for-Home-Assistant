# Senergy / Polycab Solar Inverter Modbus TCP Integration for Home Assistant

![Home Assistant Modbus](https://img.shields.io/badge/Home__Assistant-Modbus__TCP-blue.svg?style=flat-square)
![Protocol Modbus TCP](https://img.shields.io/badge/Protocol-Modbus__TCP-orange.svg?style=flat-square)
![Tested Model](https://img.shields.io/badge/Tested__Model-Polycab__PSIS--3.6K--SM1-green.svg?style=flat-square)
![License MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)

A production-ready local Modbus TCP integration configuration to bridge **Senergy (Senergytec)** and white-labeled string/hybrid solar inverters (such as **Polycab PV**) directly into Home Assistant using native `modbus:` declarations.

This integration avoids custom component overhead, ensuring maximum stability, low network latency, and seamless formatting for the Home Assistant Energy Dashboard.

---

## Key Features

* **Real-time Telemetry:** Polls line metrics including AC Voltage, Output Current, Active Power, Grid Frequency, Panel String DC tracking, and Inverter Core Temperature.
* **Energy Dashboard Native:** Properly scaled accumulative metrics (`kWh`) configured with `device_class: energy` and `state_class: total_increasing`.
* **Shared Connection Stability:** Optimized register grouping and scan intervals to prevent socket collisions with vendor logger sticks or gateways.
* **Nocturnal Power Governor:** Includes a sun-tracking automation that stops Modbus network requests overnight (`modbus.stop` / `modbus.reload`) when the inverter's comms board sleeps, eliminating network socket timeout error logs.
* **Modern Home Assistant Compatible:** Fully updated for Home Assistant 2024/2025+ using native 32-bit data types (`int32`, `uint32`) and modern `action:` automation syntax.

---

## Hardware & Prerequisites

1. **Tested Inverter:** Formally tested and confirmed fully operational on the **Polycab PSIS-3.6K-SM1** (Single-Phase 3.6kW Inverter). Maybe also compatible with other Polycab PSIS series models and Senergytec white-labeled string inverters.
2. **Inverter Connectivity:** The inverter must be connected via an RJ45 Ethernet module, a Modbus-enabled Wi-Fi logger stick, or an RS485-to-Ethernet gateway (e.g., Waveshare / USR-TCP232).
3. **Network Address Reservation:** Map a static IP address or DHCP reservation on your local router (e.g., `192.168.1.50`).
4. **Port Access:** Confirm local network port `502` is accessible.

---

## Repository Structure

```
polycab-senergy-modbus/
├── README.md                           # Quickstart & setup guide
├── LICENSE                             # MIT License
├── .gitignore                          # Standard git ignore rules
├── packages/
│   └── senergy_package.yaml            # Complete HA Package declaration (Recommended)
├── home-assistant/
│   ├── senergy_modbus.yaml             # Raw modbus sensor declarations
│   └── automation_polling.yaml         # Nightly polling pause/resume automation
└── doc/
    ├── senergy_modbus_map.md           # Protocol map overview
    └── Senergy Modbus RTU_TCP registers.md # Exhaustive Modbus register reference
```

---

## Setup Instructions

### Option 1: Home Assistant Package (Recommended)

Home Assistant packages allow you to bundle integrations, sensors, and configurations into a single drop-in YAML file.

1. **Create the `packages` folder** inside your Home Assistant config directory (the folder where `configuration.yaml` lives) if it does not already exist:
   * Create directory: `packages` (so path is `/config/packages/`).

2. **Enable packages in `configuration.yaml`**:
   Add this block to your `configuration.yaml` if you haven't enabled packages yet:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. **Add the package file**:
   Copy `packages/senergy_package.yaml` into your newly created `packages/` directory (e.g. `/config/packages/senergy_package.yaml`).

4. **Set your Inverter IP**:
   Open `senergy_package.yaml` and update the `host:` address to match your inverter's IP address:
   ```yaml
   modbus:
     - name: senergy_inverter
       type: tcp
       host: YOUR_INVERTER_IP # <-- Replace with your Inverter IP (e.g. 192.168.1.50)
       port: 502
   ```

5. **Restart / Reload**:
   Go to **Developer Tools** -> **YAML** -> **Reload Manually Configured Services** (or restart Home Assistant).

---

### Option 2: Core Configuration Insertion

If you prefer to maintain sensor declarations directly inside `configuration.yaml`:

1. Copy the contents of `home-assistant/senergy_modbus.yaml` into your `configuration.yaml`.
2. Update the `host:` parameter to point to your inverter's local IP address.
3. Restart Home Assistant.

---

### Nightly Polling Control Automation

When the solar inverter shuts down at night, its Modbus interface goes to sleep, causing connection timeout errors in Home Assistant's logs.

To prevent log spam and socket resource exhaustion:
1. Import `home-assistant/automation_polling.yaml` into your Home Assistant automations.
2. The automation uses Sun triggers:
   * **Sunset +1:30**: Calls `action: modbus.stop` on hub `senergy_inverter`.
   * **Sunrise -0:30**: Calls `action: modbus.reload`.

---

## Modbus Register Summary

| Address (Dec) | Data Type | Unit | Description |
| :--- | :--- | :--- | :--- |
| `4097` | `uint16` | V | Phase A Voltage |
| `4098` | `uint16` | A | Phase A Current |
| `4099` | `int32` | W | Phase A Active Power |
| `4101` | `uint16` | Hz | Grid Frequency |
| `4112` | `uint16` | V | PV String 1 Voltage |
| `4113` | `uint16` | A | PV String 1 Current |
| `4114` | `uint32` | W | MPPT 1 Input Power |
| `4124` | `int16` | °C | Inverter Internal Temperature |
| `4129` | `uint32` | kWh | Total Lifetime Generation |
| `4135` | `uint32` | kWh | Daily Energy Yield |

For full register specifications and hybrid meter registers, see [senergy_modbus_map.md](doc/senergy_modbus_map.md) and [Senergy Modbus RTU_TCP registers.md](doc/Senergy%20Modbus%20RTU_TCP%20registers.md).

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
