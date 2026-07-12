# Automated Plant Watering System

A self-regulating irrigation system built on an Arduino Uno that replaces manual watering with automated, sensor-driven control. A calibrated capacitive soil moisture sensor feeds a closed-loop controller that triggers a relay-isolated water pump only when the soil actually needs it — eliminating both under- and overwatering.

## Features

- **Closed-loop moisture control** — continuously compares live sensor readings against a calibrated threshold and drives the pump only when needed.
- **Sensor calibration** — raw analog output is mapped to a repeatable 0–100% moisture scale using dry- and wet-soil reference points, rather than relying on an arbitrary raw threshold.
- **Hysteresis band** — separate low/high thresholds prevent the pump from rapidly cycling on and off at a single trigger point.
- **Electrical isolation** — a 5V relay stage isolates the high-current submersible pump from the microcontroller's logic circuit, protecting it from switching noise and back-EMF on every pump cycle.
- **Safety cutoffs** — a maximum per-cycle runtime and a cooldown period between cycles guard against a stuck sensor or wiring fault causing continuous pumping and flooding.
- **Serial diagnostics** — live raw value, moisture %, and pump state are printed for debugging and calibration.

## Hardware

| Component | Notes |
|---|---|
| Arduino Uno | Any 5V Uno-compatible board |
| Capacitive soil moisture sensor | Analog output preferred over resistive probes (corrode faster) |
| 5V single-channel relay module | Confirm active-HIGH vs active-LOW logic (see Configuration) |
| Submersible water pump | Powered independently — **not** from the Arduino's 5V rail |
| External power supply for pump | Sized to the pump's current draw |
| Jumper wires, breadboard/perfboard | |
| Flyback diode (if not built into relay module) | Protects against back-EMF |

## Wiring

```
Soil Sensor            Arduino Uno
-----------            -----------
AOUT      ------------>  A0
VCC       ------------>  5V
GND       ------------>  GND

Relay Module            Arduino Uno
------------            -----------
IN        ------------>  D7
VCC       ------------>  5V
GND       ------------>  GND

Relay Module            Pump Circuit
------------            ------------
COM       ------------>  Pump power supply (+)
NO        ------------>  Pump (+)
                          Pump (-) -> Pump power supply (-)
```

> **Isolation note:** The pump and its power supply share **no electrical connection** with the Arduino other than the relay's switching contacts. This keeps pump switching noise and back-EMF off the logic circuit. If your relay module doesn't already include a flyback diode across the relay coil/pump, add one.

## Getting Started

### 1. Install the Arduino IDE
Download from [arduino.cc](https://www.arduino.cc/en/software) if you don't already have it.

### 2. Wire the circuit
Follow the wiring diagram above. Double-check pump polarity and that the pump draws power from its own supply, not the Arduino.

### 3. Open the sketch
Open `src/PlantWateringSystem.ino` in the Arduino IDE, select **Tools > Board > Arduino Uno**, and select the correct COM port.

### 4. Calibrate the sensor
This is the step that makes the moisture percentage meaningful rather than arbitrary:

1. Upload the sketch with `Serial.begin(9600)` active and open the Serial Monitor.
2. **Dry reading:** Hold the sensor in open air (or fully dry soil) and record the raw value printed to Serial.
3. **Wet reading:** Submerge the sensor in water (or fully saturated soil) and record the raw value.
4. Update these two lines in the sketch with your measured values:
   ```cpp
   const int RAW_DRY_VALUE = 750;   // <- your dry reading
   const int RAW_WET_VALUE = 320;   // <- your wet reading
   ```
5. Re-upload. Capacitive sensors typically read *higher* when dry and *lower* when wet — if your readings run the opposite direction, the code still works since `map()` handles inverted ranges.

### 5. Set your thresholds
Adjust to suit your plant's needs:
```cpp
const float MOISTURE_LOW_THRESHOLD  = 30.0;  // pump turns ON at/below this
const float MOISTURE_HIGH_THRESHOLD = 45.0;  // pump turns OFF at/above this
```

### 6. Upload and run
Upload the sketch, open the Serial Monitor at 9600 baud, and watch live readings and pump state.

## Configuration Reference

| Constant | Purpose | Default |
|---|---|---|
| `RAW_DRY_VALUE` / `RAW_WET_VALUE` | Calibration endpoints | `750` / `320` |
| `MOISTURE_LOW_THRESHOLD` | Moisture % that triggers watering | `30.0` |
| `MOISTURE_HIGH_THRESHOLD` | Moisture % that stops watering | `45.0` |
| `SENSOR_READ_INTERVAL_MS` | How often the sensor is sampled | `5000` ms |
| `MAX_PUMP_RUNTIME_MS` | Safety cutoff per watering cycle | `15000` ms |
| `PUMP_COOLDOWN_MS` | Minimum time between pump cycles | `60000` ms |
| `SENSOR_SAMPLE_COUNT` | Samples averaged per reading | `10` |
| `RELAY_ACTIVE_LOW` | Set to match your relay module's logic level | `true` |

## Project Structure

```
plant-watering-system/
├── src/
│   └── PlantWateringSystem.ino   # Main firmware
├── docs/                         # Wiring diagrams / photos (optional)
├── README.md
├── LICENSE
└── .gitignore
```

## Future Improvements

- Log moisture history to an SD card or send readings over Wi-Fi (ESP8266/ESP32) for remote monitoring.
- Add a water-level float switch in the reservoir to prevent dry-running the pump.
- Power the moisture sensor from a digital pin instead of 5V continuously to reduce electrode corrosion over time.
- Add a low-power sleep mode between readings for battery-powered deployments.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
