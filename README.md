# Modbee Libraries

This repository contains a collection of Arduino libraries designed for Modbee devices. These libraries provide support for various components, including node-uio, MPPT chargers, and other peripherals.

## Installation

1. Download the repository as a ZIP file from the [GitHub releases](https://github.com/mod-bee/modbee-libraries/releases) or clone the repository.
2. Extract the contents.
3. Copy the individual library folders (e.g., `ADS1X15`, `ArduinoJson`, etc.) to your Arduino IDE's libraries directory (typically `~/Arduino/libraries/`).
4. Restart the Arduino IDE if necessary.

These libraries are essential for projects using OpenPLC with Modbee hardware or using the Arduino IDE. Additionally, they are integrated into the device repository's PlatformIO project, allowing for direct opening in PlatformIO and downloading to the device.

## Included Libraries

- ADS1X15
- ArduinoJson
- AsyncTCP
- bq25798
- ESP32_SoftWire
- ESPAsyncWebServer
- FastLED
- ModbeeGP8XXX
- ModbeeMPPT
- ModbeeNodeFW
- ModBeeProtocol
- ModbeeWebServer
- modbus-esp8266
- SoftI2C
- Timers

## License

The contents of this repository are licensed under the terms specified in the [LICENSE](LICENSE) file. Individual libraries may be subject to their own licensing terms, as detailed in their respective directories.

## Contributing

Contributions are welcome. Please open an issue or submit a pull request for any improvements or bug fixes.
