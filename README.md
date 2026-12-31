# NextIoT Setup

[![CI](https://github.com/nextlabs-iot/nextiot-arduino-setup/actions/workflows/ci.yml/badge.svg)](https://github.com/nextlabs-iot/nextiot-arduino-setup/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/nextlabs-iot/nextiot-arduino-setup?sort=semver)](https://github.com/nextlabs-iot/nextiot-arduino-setup/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

One firmware for a whole fleet: each device is set up over the Serial Monitor
(`nextiot ...` commands) or from a phone on the device's own setup network,
and keeps its Wi-Fi, server, device ID, secret and CA across updates. Needs
**NextIoT Core**.

```cpp
#include <NextIoTCore.h>
#include <NextIoTSetup.h>

NextIoTCore iot("", "", "");      // everything comes from the device's memory
NextIoTSetup deviceSetup(iot);

void setup() {
  Serial.begin(115200);
  deviceSetup.serial(Serial);
  deviceSetup.portal("NextIoT-Setup");
  iot.begin();
}

void loop() {
  iot.loop();
}
```

## Install

1. Arduino IDE: **Tools > Manage Libraries...**, search for **NextIoT** and
   install NextIoTCore and NextIoTSetup. The Library Manager offers NextIoTCore along with any
   module that needs it.
2. Or download the zips, from **NextIoT > Libraries** or from each library's
   [releases](https://github.com/nextlabs-iot/nextiot-arduino-setup/releases), and add each with
   **Sketch > Include Library > Add .ZIP Library...**
3. Boards: *esp32* by Espressif 3.x, *esp8266* 3.1, *Raspberry Pi
   Pico/RP2040/RP2350* by Earle F. Philhower 6.5 or newer (Pico W, Pico 2 W), or
   *Arduino UNO R4 Boards* 1.6 or newer (UNO R4 WiFi).

No library from anyone else is needed: JSON, MQTT and the Ed25519 check are
part of the NextIoT libraries; the rest comes with the board package.

Install either the modules or the all-in-one **NextIoT** library (NextIoT for Arduino), not both:
they share file names, and Arduino would pick one of the two copies.

## What it does

| Call | |
|---|---|
| `serial(stream = Serial)` | `nextiot show`, `nextiot wifi ...`, `nextiot server ...`, `nextiot reset`, ... |
| `portal(name = "NextIoT-Setup", password = "")` | A setup page from a phone while the device is not set up, or after a minute without Wi-Fi |
| `portalOpen()` | Whether the setup network is open |

The setup network opens by itself when the device lacks Wi-Fi or server
settings, or cannot join its Wi-Fi for a minute; it closes once the device is
online. On a device online through the core's `setNetworkCheck()` (Ethernet)
Wi-Fi stays off: the phone page never opens and `nextiot wifi` is refused;
the rest of the Serial setup works.

## Examples

| Example | Shows |
|---|---|
| OneFirmwareManyDevices | One `.bin` for a fleet, set up over Serial or a phone |

The full guide (every option, the wire protocol, troubleshooting) is the README of **NextIoT for Arduino**, the all-in-one library; the calls are the same there.
