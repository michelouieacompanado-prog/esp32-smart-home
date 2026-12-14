# ESP32 Smart Home: Lab Report

**Course:** BCA152 - Microcontrollers

**Student(s):** Acompañado, Mendoza, Canayan

**Instructor:** Paul Rodolf Castor

**Date:** December 14, 2026

---

## Table of Contents

1. [Abstract](#1-abstract)
2. [Objectives](#2-objectives)
3. [Background](#3-background)
4. [System Overview](#4-system-overview)
5. [Hardware](#5-hardware)
6. [Firmware Design](#6-firmware-design)
7. [Cloud Integration (ESP RainMaker)](#7-cloud-integration-esp-rainmaker)
8. [Project Structure](#8-project-structure)
9. [Build, Flash and Setup Procedure](#9-build-flash-and-setup-procedure)
10. [Testing and Verification](#10-testing-and-verification)
11. [Results](#11-results)
12. [Problems Encountered and Solutions](#12-problems-encountered-and-solutions)
13. [Discussion](#13-discussion)
14. [Limitations](#14-limitations)
15. [Future Work](#15-future-work)
16. [Conclusion](#16-conclusion)
17. [References](#17-references)

---

## 1. Abstract

This project implements a small but complete Internet of Things (IoT) system using two ESP32 boards. The first board is a **Smart Plug**: a relay-controlled switch that can be operated from a phone app, by voice through Amazon Alexa, by a cloud automation, or by a physical button. The second board is an **Environmental Sensor** that measures temperature (BMP280) and ambient light (TSL2561) and shows the readings, the time and the connection status on an SSD1306 OLED display.

The two devices cooperate through the ESP RainMaker cloud. A pair of automations turns the plug on when the room gets dark and off when it is bright, which was demonstrated with an LED lamp connected through the relay. The firmware is written in C++17 with ESP-IDF 5.2.1 and FreeRTOS, built with PlatformIO, and verified with unit tests (Unity), static analysis (cppcheck) and testing on real hardware using the serial logs.

## 2. Objectives

- Build two networked embedded devices on the ESP32 platform using ESP-IDF and FreeRTOS.
- Read I2C sensors (temperature and light) and present the data locally on an OLED display.
- Control a relay from several sources (cloud app, voice assistant, automation, local button) while keeping the state consistent.
- Provision devices securely over Bluetooth Low Energy (BLE) and connect them to a cloud service.
- Create a cloud automation that links the sensor to the plug.
- Verify the software with unit tests and static analysis, and document the debugging process.

## 3. Background

**ESP32.** A dual-core microcontroller with built-in Wi-Fi and Bluetooth, widely used for IoT. Both boards in this project are ESP32 DevKit boards with 4 MB of flash.

**FreeRTOS.** A real-time operating system included in ESP-IDF. "Real-time" means that tasks meet their timing deadlines in a predictable way; it does not mean everything happens instantly. This project uses tasks, queues, software timers, a mutex and event groups.

**I2C.** A two-wire serial bus (SDA for data, SCL for the clock) on which several devices share the same wires and are selected by address. Three devices share the bus on the sensor board.

**ESP RainMaker.** Espressif's cloud platform for ESP32 devices. It provides device provisioning, a phone app, cloud automations, schedules, over-the-air (OTA) updates and an Alexa skill.

**Proof of possession (PoP).** A secret printed on the device's serial port that proves the person provisioning the board has physical access to it. This project uses the PoP with the Security 2 scheme during BLE provisioning.

The design follows Chapter 9 of *Developing IoT Projects with ESP32, 2nd Edition*.

## 4. System Overview

```mermaid
flowchart LR
    subgraph Sensor["Environmental Sensor (ESP32)"]
        BMP["BMP280 temperature"]
        TSL["TSL2561 light"]
        OLED["SSD1306 OLED"]
        ST["Sensor task"]
        DT["Display task"]
        BMP --> ST
        TSL --> ST
        ST --> DT
        DT --> OLED
    end
    subgraph Plug["Smart Plug (ESP32)"]
        BTN["BOOT button"]
        PT["Plug task"]
        RLY["Relay and LED"]
        BTN --> PT
        PT --> RLY
    end
    CLOUD["ESP RainMaker cloud"]
    APP["Phone app"]
    ALEXA["Amazon Alexa"]
    ST -->|"temperature and light"| CLOUD
    CLOUD -->|"power on/off"| PT
    APP <--> CLOUD
    ALEXA <--> CLOUD
```

**Data flow**

1. The sensor samples temperature and light every second and shows them on the OLED.
2. Readings are reported to RainMaker at a slower rate than they are sampled.
3. A cloud automation compares the light value with a threshold and sets the plug's `power` parameter.
4. The plug receives the new value and its task switches the relay and the status LED.
5. The same `power` parameter can be changed from the phone app, by Alexa, or by the BOOT button, and the app is updated to match.

## 5. Hardware

### 5.1 Components

| Component | Quantity | Purpose |
|---|---|---|
| ESP32 DevKit (4 MB flash) | 2 | One for the plug, one for the sensor |
| Relay module (single channel, active-low) | 1 | Switches the lamp circuit |
| BMP280 breakout | 1 | Temperature (and pressure) sensor, I2C |
| TSL2561 breakout | 1 | Ambient light sensor, I2C |
| SSD1306 OLED 128x64 | 1 | Local display, I2C |
| LED and 220 ohm resistor | 1 each | Demo lamp |
| Breadboard, jumper wires, USB cables | as needed | Wiring and power |

### 5.2 Smart Plug wiring

| ESP32 pin | Connected to | Notes |
|---|---|---|
| GPIO 19 | Relay module IN | Relay control signal |
| VIN (5 V) | Relay module VCC | The coil needs 5 V, not 3.3 V |
| GND | Relay module GND | Common ground is required |
| GPIO 2 | On-board LED | Mirrors the relay state |
| GPIO 0 | On-board BOOT button | Manual toggle |

**Demo lamp circuit (relay switch side):** 5 V (VIN) → 220 ohm resistor → LED anode; LED cathode → relay **NO** terminal; relay **COM** terminal → GND. The relay therefore opens and closes the LED circuit and is electrically isolated from the control wires.

### 5.3 Environmental Sensor wiring

| Device | I2C address | SDA | SCL | Power |
|---|---|---|---|---|
| BMP280 | 0x76 | GPIO 21 | GPIO 22 | 3.3 V |
| TSL2561 | 0x39 | GPIO 21 | GPIO 22 | 3.3 V |
| SSD1306 OLED | 0x3C | GPIO 21 | GPIO 22 | 3.3 V |

All three devices share the same two I2C lines, which is possible because each has its own address.

### 5.4 Sensor and actuator principles

- **BMP280:** contains a pressure element and a temperature element that are calibrated at the factory. The driver reads the raw values together with the stored calibration data and computes real units. Datasheet accuracy for temperature is about ±1 °C.
- **TSL2561:** has two photodiodes, one sensitive to visible plus infrared light and one to infrared only. Comparing the two channels gives an approximation of illuminance in lux.
- **SSD1306:** the firmware draws into a 1 KB frame buffer (128 x 64 pixels / 8) and sends the buffer to the display over I2C on each refresh.
- **Relay:** a coil-operated switch that lets a small logic signal control a separate circuit. The module used here is **active-low**: it energises when its input is driven low, which required inverting the relay level constant (see section 12).

### 5.5 Safety

The demonstration used a low-voltage LED. Switching mains voltage would require a properly rated, enclosed relay and qualified supervision and was not attempted.

## 6. Firmware Design

### 6.1 Software stack

| Layer | Technology |
|---|---|
| Language | C++17 |
| Framework | ESP-IDF 5.2.1 (platform `espressif32 @ 6.6.0`) |
| Build system | PlatformIO, two environments: `plug` and `sensor` |
| RTOS | FreeRTOS |
| Cloud | ESP RainMaker |
| Provisioning | BLE with NimBLE, Security 2 and PoP |
| Unit testing | Unity |
| Static analysis | cppcheck through `pio check` |

### 6.2 FreeRTOS design

| Mechanism | Where it is used | Why |
|---|---|---|
| Tasks | Plug task, sensor task, display task (all on core 1) | Independent jobs with their own timing; the Wi-Fi and Bluetooth stacks stay on core 0 |
| Queue | Plug event queue; latest reading between sensor and display | Thread-safe hand-over between tasks, timers and callbacks without shared-variable races |
| Software timers | 50 ms button debounce; 1 s display clock | Time-based events without blocking a task |
| Mutex | I2C bus | Three devices and more than one task share the bus, so transactions must not interleave |
| Event group | Wi-Fi connected and cloud connected bits | Lets tasks (and the OLED status line) learn the network state |
| `vTaskDelayUntil` | Sensor sampling loop | Fixed period without drift, measured from the previous wake-up |
| Interrupt (ISR) | BOOT button, falling edge | ISR only starts the debounce timer; real work happens in a task |

**Smart Plug flow:** BOOT button interrupt → 50 ms debounce timer → event queue → plug task → relay and LED update → state reported to RainMaker. Commands from the cloud enter the same queue as events, so every source follows the same path.

**Sensor flow:** the sensor task wakes every 1 s, takes the I2C mutex, reads the BMP280 and TSL2561, converts lux to a 0 to 100 % light intensity, and publishes the reading. The display task is woken by a 1 s timer, redraws the OLED (time, temperature, light and `W:` / `M:` status) and the reading is reported to the cloud on a separate, slower period (`kCloudReportPeriodMs`; 3 s in the demo build, 10 s in the original).

**Multi-rate design.** Sampling and display run once per second so the screen reacts quickly, while cloud reporting runs less often to limit network traffic. This also explains the apparent delay in the cloud automation: the OLED is local and fast, whereas the rule is evaluated in the cloud.

### 6.3 Lux to light-intensity conversion

The function `luxToLightIntensity()` in `include/sensor/logic.hpp` converts lux to a percentage by dividing by a configurable maximum (`kMaxLuxThreshold`) and capping the result at 100. It handles a maximum of zero safely. Because it has no hardware dependency, it is the part of the code covered by the unit tests.

### 6.4 Start-up sequence

1. Initialise the relay (plug) or the I2C bus, OLED, BMP280 and TSL2561 (sensor).
2. Initialise NVS, Wi-Fi and the network layer.
3. Create the RainMaker node, its device and parameters, OTA support and time synchronisation.
4. Start the application tasks and the button interrupt.
5. Start Wi-Fi / BLE provisioning (or connect with the stored credentials).

### 6.5 Flash layout (partition table)

| Name | Type | Offset | Size | Purpose |
|---|---|---|---|---|
| nvs | data / nvs | 0x9000 | 0x4000 | Wi-Fi and application settings |
| otadata | data / ota | 0xd000 | 0x2000 | Tracks the active OTA slot |
| phy_init | data / phy | 0xf000 | 0x1000 | Radio calibration data |
| ota_0 | app / ota_0 | 0x20000 | 0x1E0000 | Application slot 0 |
| ota_1 | app / ota_1 | 0x200000 | 0x1E0000 | Application slot 1 |
| nvs_key | data / nvs_keys | 0x3E0000 | 0x2000 | NVS encryption keys |
| fctry | data / nvs | 0x3E2000 | 0x6000 | Factory data used by RainMaker |

## 7. Cloud Integration (ESP RainMaker)

### 7.1 Device model

| Device | Parameter | Type | Description |
|---|---|---|---|
| Plug | `power` | boolean | Relay on / off |
| Sensor | `temperature` | float | Temperature in °C |
| Sensor | `light-intensity` | integer | Light level, 0 to 100 % |

### 7.2 Provisioning procedure

1. The board starts BLE provisioning and advertises as `PROV_xxxxxx`. A QR code and the PoP are printed on the serial port.
2. In the ESP RainMaker app, choose **Add Device**, select the board (or scan the QR code) and enter the PoP.
3. A secured session is established and **assisted claiming** retrieves the device's cloud credentials through the phone.
4. The phone sends the Wi-Fi credentials (a 2.4 GHz network is required) and the board joins the network and appears in the app.

Boards must be provisioned **one at a time**. Adding several at once makes the app report "Needs claiming: set it up on its own". The PoP is stored in flash, so it survives normal resets and re-flashing, but it changes after the flash is erased. PoP values are deliberately not listed in this repository.

### 7.3 Automations

RainMaker automations fire when their condition becomes true and do not reverse themselves, so two rules are used. A gap between the thresholds prevents flicker (hysteresis).

| Rule | Condition | Action |
|---|---|---|
| Lights on at night | `light-intensity` < 6 | Plug `power` = on |
| Lights off at day | `light-intensity` > 55 | Plug `power` = off |

The thresholds must lie between the measured "covered" and "flashlight" readings of the sensor. Because the value is a percentage from 0 to 100, a threshold of 100 can never be exceeded.

### 7.4 Voice control (Alexa)

The ESP RainMaker skill was enabled in the Alexa app and linked with the RainMaker account. After device discovery the plug can be switched with a spoken command such as "Alexa, turn on the lamp". The automations were switched off during the voice demonstration so that a rule did not override the spoken command.

### 7.5 Time and OTA

Time is synchronised with SNTP (`pool.ntp.org`) and the timezone is set to `Asia/Manila` (RainMaker rejects the name `UTC`). OTA updates are enabled, which is why the partition table contains two application slots.

## 8. Project Structure

```text
esp32-smart-home/
├── platformio.ini          # Two environments: plug and sensor
├── partitions.csv          # Flash layout (includes the fctry partition)
├── sdkconfig.defaults      # ESP-IDF configuration defaults
├── include/
│   ├── common/             # Shared headers (network, RainMaker node, ...)
│   ├── plug/               # Plug configuration, relay, button, task
│   └── sensor/             # Sensor config, I2C bus, OLED, sensors, logic
├── src/
│   ├── common/             # Network and RainMaker node implementation
│   ├── plug/               # Smart Plug firmware (main.cpp, relay, button, ...)
│   └── sensor/             # Sensor firmware (main.cpp, i2c_bus, oled_display, ...)
├── test/
│   └── test_sensor_logic.cpp   # Unity unit tests
└── docs/                   # Documentation
```

## 9. Build, Flash and Setup Procedure

**Prerequisites:** PlatformIO (VS Code extension or CLI), USB cables, and a 2.4 GHz Wi-Fi network (a phone hotspot also works).

```bat
:: Build and flash the Smart Plug (only the plug board connected)
pio run -e plug -t upload
pio device monitor -e plug

:: Build and flash the Environmental Sensor (only the sensor board connected)
pio run -e sensor -t upload
pio device monitor -e sensor
```

Notes:

- Always give `-e plug` or `-e sensor`; a plain `pio run -t upload` builds both environments.
- If the upload stalls at `Connecting......`, hold the **BOOT** button until writing starts.
- With two boards connected, name the port, e.g. `--upload-port COM3`.
- To wipe a board before provisioning again: `pio run -e plug -t erase`.

**Provisioning:** see section 7.2. **Cloud automations and Alexa:** see sections 7.3 and 7.4.

## 10. Testing and Verification

### 10.1 Unit tests (Unity)

The unit tests in `test/test_sensor_logic.cpp` run on the PC and cover the pure function `luxToLightIntensity()`.

| # | Test | What it checks |
|---|---|---|
| 1 | `testLuxToLightIntensityZero` | 0 lux gives 0 % |
| 2 | `testLuxToLightIntensityMidpoint` | Half of the maximum gives 50 % |
| 3 | `testLuxToLightIntensityFullScale` | The maximum gives 100 % |
| 4 | `testLuxToLightIntensitySaturation` | Values above the maximum are capped at 100 % |
| 5 | `testLuxToLightIntensityQuarterScale` | A quarter of the maximum gives 25 % |
| 6 | `testLuxToLightIntensityCustomMaxLux` | A custom maximum changes the scale correctly |
| 7 | `testLuxToLightIntensityZeroMaxLuxProtection` | A maximum of zero does not divide by zero |

Run from the project folder (adjust the Unity path to your PlatformIO installation):

```bat
g++ -Iinclude -I<path-to>/framework-espidf/components/unity/unity/src <path-to>/framework-espidf/components/unity/unity/src/unity.c test/test_sensor_logic.cpp -o test_sensor_logic
.\test_sensor_logic
```

**Result:** `7 Tests 0 Failures 0 Ignored`, status `OK`.

Only this function is unit-tested because it is the part with no hardware dependency. Testing the relay, I2C and cloud code would need hardware mocks or on-target tests.

### 10.2 Static analysis

Static analysis uses PlatformIO's built-in checker with cppcheck:

```bat
pio check -e plug
pio check -e sensor
```

The configuration is in `platformio.ini` (`check_tool`, `check_flags`, `check_severity`, `check_skip_packages`).

| Environment | Tool | Findings | Notes |
|---|---|---|---|
| plug | cppcheck | [fill in] | [fill in] |
| sensor | cppcheck | [fill in] | [fill in] |

### 10.3 Hardware testing

| Test | Procedure | Expected result | Observed |
|---|---|---|---|
| Boot and sensor init | Power the sensor, watch the serial log | OLED, BMP280 and TSL2561 report successful initialisation | Passed |
| OLED display | Observe the screen | Time, temperature, light and `W:` / `M:` status shown | Passed |
| Provisioning | Add each board in the app with its PoP | Device appears in the app and goes online | Passed |
| Cloud switch | Toggle the plug in the app | Relay clicks, LED follows | Passed |
| Local button | Press BOOT | Relay toggles and the app state updates | Passed |
| Automation (dark) | Cover the sensor | Plug turns on after a short delay | Passed |
| Automation (bright) | Flashlight on the sensor | Plug turns off after a short delay | Passed |
| Voice control | Alexa on / off command | Relay follows the command | Passed |

## 11. Results

**Sensor operation.** After the fixes in section 12 the sensor board starts without errors: the log reports successful initialisation of the I2C bus (SDA = 21, SCL = 22), the OLED at 0x3C, the BMP280 at 0x76 and the TSL2561 at 0x39, followed by the sensor task ("sampling period 1000 ms") and the display task. A typical indoor reading was about 32.6 to 32.8 °C with 2 to 3 lux in a dim, covered position, which converts to 0 % light intensity.

**Cloud behaviour.** Both devices provisioned over BLE with a secured session and assisted claiming, joined Wi-Fi and appeared online. The plug follows commands from the app, the BOOT button, Alexa and the automations, and the OLED shows `W:OK M:OK` when the network and cloud are connected.

**Timing.** The OLED updates within about one second of a change in light because it uses local data. The cloud automation reacts after the next cloud report and the rule evaluation, which takes a few seconds.

**Temperature offset.** The temperature was slightly higher than the room temperature because the sensor sits close to the ESP32, whose radio and processor warm the board.

**Stack usage.** The task stack high-water marks printed in the log (about 2300 words free for the sensor task and 2200 for the display task) show that the stacks are comfortably large enough.

> Add photographs and screenshots here, for example:
> `![Smart Plug wiring](docs/images/plug-wiring.jpg)`
> `![Sensor wiring and OLED](docs/images/sensor-oled.jpg)`
> `![RainMaker app with both devices](docs/images/app-devices.png)`
> `![Automations screen](docs/images/automations.png)`
> `![Unit test output](docs/images/unit-tests.png)`

## 12. Problems Encountered and Solutions

| # | Symptom | Cause found | Solution |
|---|---|---|---|
| 1 | Plug LED blinking by itself; OLED blank; serial log showed repeated boot banners | Firmware aborted at start-up (`ESP_ERROR_CHECK`) and the board rebooted in a loop | Read the serial log to find the failing call (items 2 to 4) |
| 2 | `i2c driver install error`, BMP280 "Sensor not found", reboot loop | The project and the `i2cdev` sensor library both installed the I2C driver on port 0 | Removed the duplicate installation from the I2C bus class and routed the OLED through `i2cdev` as well, so the library owns the driver |
| 3 | `esp_rmaker_fctry: NVS Flash init failed`, "Failed to initialise RainMaker node" | The RainMaker node was created before NVS and Wi-Fi were initialised | Moved the network initialisation before the node creation in both `main.cpp` files and registered the event handlers after `app_wifi_init()` |
| 4 | The same error after the order fix | The partition table had no `fctry` partition that RainMaker needs for factory data | Added `fctry, data, nvs, 0x3E2000, 0x6000` to `partitions.csv` |
| 5 | Relay red light and the on-board LED always opposite | The relay module is active-low | Set the relay active level constant to 0 so the relay and LED agree |
| 6 | `Invalid Timezone UTC specified` | RainMaker does not accept the name `UTC` | Set the timezone to `Asia/Manila` |
| 7 | OLED reacted up to 10 s after a light change | Sampling period equal to the cloud period | Sample every 1 s for the display, report to the cloud on a separate slower period |
| 8 | App showed "Needs claiming: set it up on its own" | Both boards were advertising and the app used its batch flow | Provision one board at a time |
| 9 | BLE "device disconnected" / "device not found" | Provisioning session dropped; BLE stack stuck after an error | Reset the board (EN), start from a clean erase and re-flash if needed, and scan once with the phone close by |
| 10 | Automation did not fire | Thresholds set to 100 (the value never exceeds 100) | Use thresholds between the measured dark and bright readings |
| 11 | Plug did not switch back off | RainMaker rules are one-way | Create two rules, one for dark and one for bright |
| 12 | Devices offline after changing network | Boards keep their stored Wi-Fi credentials | Create a 2.4 GHz hotspot with the same name and password as the original network |

The debugging process relied mainly on the serial monitor (`pio device monitor`), which printed the failing function, the error code and the backtrace for each crash.

## 13. Discussion

**Why FreeRTOS shows a delay on the display.** A real-time operating system guarantees that tasks run on schedule, not that they run instantly. The delay seen in the first build came from the configured 10-second sampling period, not from scheduling latency. Using `vTaskDelayUntil` keeps the 1-second period exact, and separating the sampling period from the cloud reporting period gives a responsive display without extra network traffic.

**Shared resources.** The I2C bus is the main shared resource. Protecting it with a mutex and letting a single library own the driver removed both the crash and the risk of corrupted transactions.

**Cloud automations.** Rules are evaluated in the cloud, so they need an internet connection and add a few seconds of delay. Two rules with different thresholds provide hysteresis in the absence of an "else" action.

**Security.** BLE provisioning is protected by the Security 2 scheme and a per-device PoP, and the cloud connection is encrypted using credentials obtained during claiming. PoP values and node IDs should not be published in a public repository.

## 14. Limitations

- Automations and app control depend on the internet; only the BOOT button and the OLED work offline.
- Cloud reaction time is a few seconds.
- The temperature reading is influenced by heat from the ESP32.
- The light percentage depends on the chosen maximum lux value and must be tuned for the room.
- The NVS partition is only 16 KB, which leaves little room for additional stored data.
- Unit tests cover only the hardware-independent conversion function.
- The demonstration used a low-voltage LED instead of a mains lamp.

## 15. Future Work

- Run the dark/bright logic on the device so the system works without internet, with hysteresis implemented in firmware.
- Show pressure on the OLED and report it to the cloud (the BMP280 already measures it).
- Add hardware mocks or on-target tests for the relay, I2C and network code, and extend the unit tests.
- Add a Wi-Fi hotspot (SoftAP) provisioning fallback.
- Design an enclosure and a proper power supply, and use a certified relay for mains loads.
- Add deep-sleep modes to reduce power consumption of the sensor node.

## 16. Conclusion

The project met its objectives: two ESP32 devices were built, provisioned and connected to the ESP RainMaker cloud, and they cooperate through a pair of automations so that a lamp turns on in the dark and off in the light. The same lamp can be controlled from the phone app, by voice with Alexa and by a local button. The firmware uses FreeRTOS tasks, queues, timers, a mutex and event groups, and the pure logic is covered by seven passing unit tests. Most of the learning came from debugging with serial logs: a duplicate I2C driver installation, a wrong initialisation order, a missing flash partition and an active-low relay were each identified and fixed.

## 17. References

1. *Developing IoT Projects with ESP32, 2nd Edition*, Chapter 9.
2. Espressif Systems, *ESP-IDF Programming Guide* (version 5.2.1), https://docs.espressif.com/projects/esp-idf/
3. Espressif Systems, *ESP RainMaker documentation*, https://rainmaker.espressif.com/docs/
4. Espressif Systems, *Provisioning and protocomm documentation* (BLE, Security 2, proof of possession), ESP-IDF Programming Guide.
5. FreeRTOS, *Kernel documentation*, https://www.freertos.org/
6. Bosch Sensortec, *BMP280 datasheet*.
7. ams OSRAM, *TSL2561 datasheet*.
8. Solomon Systech, *SSD1306 datasheet*.
9. ThrowTheSwitch, *Unity test framework*, https://github.com/ThrowTheSwitch/Unity
10. Cppcheck, *Static analysis for C/C++*, https://cppcheck.sourceforge.io/
11. PlatformIO, *Documentation*, https://docs.platformio.org/
