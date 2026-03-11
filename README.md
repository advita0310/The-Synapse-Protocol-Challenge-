# Synapse Protocol Challenge: Industrial Edge Polling Simulation

This repository provides a Python-based solution for Edge computing, specifically designed to simulate data polling from industrial assets like BESS (Battery Energy Storage Systems) and Inverters. By utilizing the **Modbus RTU** protocol, the system captures raw register data, processes it through engineering scaling, and generates structured JSON payloads ready for cloud integration.

---

### Core Architecture

The simulation is built around three primary components:

* **`mainprj.py` (Edge Client/Master):** The central logic engine that manages serial connectivity, executes register polling, and handles data transformation.
* **`in.py` (Mock Server/Slave):** A testing utility that simulates a physical device. It generates fluctuating values for Voltage, Current, and Power to validate the client's parsing accuracy.
* **`socat` Utility:** Acts as a virtual null-modem bridge. It creates a communication link between `/tmp/ttyS0` and `/tmp/ttyS1`, allowing the Python scripts to interact as if they were connected via physical serial ports.

---

### Key Technical Features

#### 1. Data Processing & Scaling
To optimize bandwidth, industrial Modbus registers often store data as integers. This implementation includes:
* **Engineering Scaling:** A `0.1` multiplier is applied to raw integers to convert them into standard units (V, A, kW, kWh).
* **Signed Integer Support:** Register `40002` (System Current) utilizes 16-bit signed integer logic (Two's Complement). This is essential for tracking bi-directional current flow during battery charging and discharging cycles.
* **Standardized Output:** Data is formatted into flat JSON objects to ensure seamless ingestion by IoT telemetry engines.

#### 2. Resilience and Fault Recovery
Industrial environments often face physical disconnections or electromagnetic interference (EMI). This project addresses these challenges through:
* **Comprehensive Error Catching:** The client logic is protected by `try-except` blocks targeting `ModbusException` and `SerialException`.
* **Self-Healing Loops:** Rather than crashing on a "Timeout" or "Port Not Found" error, the system logs the incident and enters an auto-retry state. It automatically restores the handshake once the connection is regained.

---

### Getting Started

**Prerequisites:**
* Python 3.9+
* `pip install pymodbus pyserial`
* `sudo apt install socat`

**Execution Steps:**

1.  **Open Terminal 1** to establish the virtual serial bridge:
    ```bash
    socat -d -d PTY,link=/tmp/ttyS0,raw,echo=0 PTY,link=/tmp/ttyS1,raw,echo=0
    ```
2.  **Open Terminal 2** to start the Mock Inverter:
    ```bash
    python3 in.py
    ```
3.  **Open Terminal 3** to run the Edge Poller:
    ```bash
    python3 mainprj.py
    ```

---

### Sample Telemetry Output

Once active, the system generates JSON data similar to the following:

```json
{
    "system_voltage_V": 230.5,
    "system_current_A": 12.8,
    "active_power_kW": 2.95,
    "daily_energy_yield_kWh": 150.2
}