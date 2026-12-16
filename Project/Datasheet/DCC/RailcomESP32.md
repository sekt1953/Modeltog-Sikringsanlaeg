# Railcom med ESP32

## You can use an ESP32 for RailCom—either as part of a DIY DCC command station/booster that generates the cutout and reads back decoder replies, or as a feedback/monitoring node—as long as you pair it with proper analog front-end hardware.

### How RailCom fits on an ESP32

An ESP32 can't read RailCom directly from track voltage on its own. In practice, you need:

* Precision cutout timing: Hardware timers/interrupts to pause the DCC waveform cleanly, open Channel 1 and Channel 2 windows, and resume DCC.
* Gated H-bridge / track driver: Logic gating and a fast driver (such as a DRV8874 stage in DIY builds) so the rails can be shorted/cut out without fighting the MCU.
* Current-sense & comparator stage: Translates the decoder's microamp/milliamp RailCom current pulses into clean logic levels.
* UART capture + protocol parser: Samples the bytes during the cutout windows and decodes loco IDs, CVs, or block occupancy data.

### Notable ESP32 + RailCom projects & libraries

* DCC-esp32 on GitHub: A no_std Rust DCC command station with RailCom targeting the ESP32-C6 (using esp-hal, Embassy, and Z21-style Wi-Fi control), complete with PCB files.
* Hackaday write-up on ESP32-C6 Rust DCC + RailCom: Breaks down the 4-interrupt cutout/UART timing flow alongside the 74HC08/74HC14 gating and DRV8874 hardware.
* DCCxx-ESP32-WiFi-Railcom on GitHub: Locoduino's C++/Arduino-ecosystem DCC codebase for ESP32 covering Wi-Fi and RailCom integration.
* Zimo ESP Component Registry (zimo-elektronik/dcc): C++ DCC encoder/decoder component with RailCom block/logon CV support if you're building inside ESP-IDF.
* ESP32 Command Station PCB: Single-board reference design combining ESP32 modules with on-board RailCom detection on the ops track and booster feedback.

### Practical gotchas

* Noise & grounding: RailCom lives in a tiny window right after switching off high-voltage DCC—layout noise, slow optocouplers, or sloppy comparator biasing will turn valid frames into garbage.
* Scope vs. guessing: Before debugging firmware parsers, verify the cutout width and comparator output on an oscilloscope with a known RailCom-enabled decoder.
To point you at the right circuit and code, tell me:
* Your goal (command station, track-section detector, or decoder)
* Your ESP32 variant and preferred framework (ESP-IDF, Arduino, or Rust)
* Whether you're spinning a PCB or prototyping on existing boosters