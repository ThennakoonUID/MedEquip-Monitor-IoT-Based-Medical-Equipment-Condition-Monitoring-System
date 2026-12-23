# MedEquip Monitor

An ESP32-S3 condition-monitoring prototype for medical equipment maintenance research. A guarded 12 V PWM fan serves as a low-voltage test rig for monitoring vibration, current, voltage, temperature, speed and relative acoustic level.

## Features

- Multi-sensor acquisition and baseline-based condition assessment
- Local TFT dashboard with normal, warning and critical indicators
- Timestamped CSV logging to microSD using a DS3231 RTC
- Wi-Fi dashboard and RS485 communication planned for remote monitoring
- Adjustable fan speed using the HW-585 controller for repeatable tests

## Hardware

| Component | Purpose |
|---|---|
| ESP32-S3 DevKitC-1 | Data acquisition and processing |
| ADXL345 | Three-axis vibration measurement |
| INA226 | Current, bus voltage and power |
| 10k NTC B3950 probes | Surface and enclosure temperature |
| MCP6002 + ADS1115 | Temperature signal buffering and conversion |
| SHT31 | Ambient temperature and humidity |
| MAX4466 microphone module | Relative acoustic level |
| 12 V four-wire PWM fan | Test load and tachometer feedback |
| HW-585 | Fan speed control |
| ILI9341 TFT | Local display |
| microSD + DS3231 | Timestamped data logging |
| MAX3485 | RS485 interface |
| SN74LVC1G32 | Shared SPI protection for ADXL345 |
| 12 V adapter and regulators | Low-voltage power |

## Hardware architecture

```mermaid
flowchart TD
    F[12 V fan and HW-585] --> S[Sensor measurements]
    S --> E[ESP32-S3]
    E --> T[TFT and alarms]
    E --> D[microSD logging]
    E --> R[RS485 / Wi-Fi]
```

## Project files

- `Monitor_Schematic.pdf` — module wiring and pin mapping
- `Monitor_KiCad.zip` — editable KiCad schematic, connections and parts list
- `Medical_Equipment_Condition_Monitoring_Prototype_BOM.pdf` — prototype shopping list

## Getting started

1. Extract the KiCad archive and review the wiring index.
2. Verify the actual module pinouts and voltage ratings. Confirm the fan tachometer voltage before connecting it to GPIO2.
3. With power disconnected, wire the protected 12 V fan branch and regulated logic supply. Set the LM2596 output to 5.0 V before connecting the DevKit.
4. Connect the sensors using the schematic. Keep the HW-585 thermistor separate from the 10k monitoring probes.
5. Develop firmware in VS Code with PlatformIO using the Arduino framework for ESP32-S3.
6. Test each sensor individually, then record baseline readings at several fan speeds.

## GPIO assignments

| Function | GPIO |
|---|---|
| Microphone ADC | 1 |
| Fan tachometer | 2 |
| Status LEDs | 4, 5, 6 |
| Buzzer | 7 |
| I2C SDA / SCL | 8 / 9 |
| TFT CS | 10 |
| SPI MOSI / SCK / MISO | 11 / 12 / 13 |
| TFT DC / RESET | 14 / 15 |
| RS485 direction / TX / RX | 16 / 17 / 18 |
| microSD CS | 21 |
| ADXL345 CS | 39 |
| Menu / select / acknowledge | 40 / 41 / 42 |

I2C devices share the bus. SPI devices have separate chip-select lines. Initialise the SD card before other SPI traffic and use the appropriate SPI mode per device. See the schematic for the ADXL345 OR gate connection.

## Condition monitoring

Record normal vibration RMS, current, temperature and RPM at each speed. Compare subsequent readings against the baseline for the same operating speed. Log timestamps and status when thresholds are exceeded. Treat warnings as experimental indicators until validated.

## Testing

- Check supply rails and continuity before applying power.
- Confirm sensor readings and compare RPM with the fan specification.
- Adjust the fan speed on the HW-585 and observe changes.
- Verify CSV records, display updates and RS485 communication.
- Keep fan guards fitted during testing.

## Scope and limitations

This is an educational low-voltage test rig. The schematic has passed KiCad electrical rules checks and has not been bench-tested. Check module-specific pinouts before assembly. Clinical equipment connection, medical safety certification and validated fault prediction are outside the current scope.

## Roadmap

- [ ] Complete PlatformIO firmware and sensor tests
- [ ] Add TFT and web dashboards
- [ ] Implement CSV logging and RS485 protocol
- [ ] Collect baseline data and tune warnings
- [ ] Design and validate a custom four-layer KiCad PCB
