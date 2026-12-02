# DD-Clock-By-M2Automations
Desk/Dash Clock, Smart IOT Clock

# DD Clock — Smart LED Matrix Clock (ESP-12F + MAX7219)

**DD Clock** is a modular, Wi-Fi-enabled 4-module LED Matrix smart clock built on the **ESP-12F (ESP8266)**. It features automatic NTP & Google Time synchronization, offline DS3231 RTC fallback, IP-based geolocation, live Open-Meteo weather updates, LDR auto-brightness, capacitive touch controls, 5 multi-tone alarms, a glassmorphic web configuration portal, and wireless GitHub OTA firmware updates.

---

## Features

* **Dual Online / Offline Timekeeping:**
  * Syncs automatically with `pool.ntp.org` and `://google.com`.
  * Automatically falls back to the **DS3231 RTC** (or ESP internal timer) if Wi-Fi is unavailable within 60 seconds of boot.
  * Supports **24-Hour** and **12-Hour** display modes (with a top-right corner LED dot indicating **PM**).
* **Auto-Location & Live Weather:**
  * Fetches City, Latitude, Longitude, and Timezone automatically via `ip-api.com`.
  * Pulls live temperature (°C) and relative humidity (%) from **Open-Meteo** over HTTPS.
* **Smart Scrolling Banners:**
  * **30-Second Info Banner:** Scrolls `DD-MMM-YYYY   City Temp°C   Hum %` every 30 seconds (toggleable).
  * **9-Second Custom Banner:** Enter any custom message via the web UI to scroll every 9 seconds; clear the text to stop.
* **Adaptive LDR Brightness:** Automatically adjusts LED matrix intensity (`0–15`) based on ambient room lighting, or lets you lock a manual brightness level.
* **Offline Capacitive Touch Control (TTP223):** Set Hours, Minutes, Day, Month, and Year physically without a phone or Wi-Fi, and silence active alarms with a single tap.
* **5 Configurable Alarms:** Set up to 5 independent alarms with 5 distinct melodies and instant web-based tone previews.
* **Always-Accessible Web Portal (`WIFI_AP_STA`):** Runs simultaneous Station + Access Point modes so you can always connect to `DD-Clock-Setup` at **`http://192.168.4.1`**, even on networks with router client isolation.
* **GitHub OTA Firmware Updates:** Check `version.txt` and flash `firmware.bin` directly from a GitHub repository over HTTPS.

---

## Hardware Wiring & Pinout

| Component | Pin | ESP-12F GPIO | NodeMCU / D1 Label | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **MAX7219 (4-in-1)** | `DIN` (MOSI) | `GPIO 13` | `D7` | Hardware SPI Data |
| **MAX7219 (4-in-1)** | `CLK` (SCK) | `GPIO 14` | `D5` | Hardware SPI Clock |
| **MAX7219 (4-in-1)** | `CS` (LOAD) | `GPIO 15` | `D8` | Requires 10kΩ pull-down to GND |
| **DS3231 RTC** | `SDA` | `GPIO 4` | `D2` | I2C Data (3.3V logic) |
| **DS3231 RTC** | `SCL` | `GPIO 5` | `D1` | I2C Clock (3.3V logic) |
| **TTP223 Touch** | `SIG` (`I/O`) | `GPIO 16` | `D0` | Power TTP223 strictly at **3.3V** |
| **Passive Buzzer** | `+` (Signal) | `GPIO 2` | `D4` | Wire via **series resistor** (`100Ω–220Ω`) to allow USB flashing |
| **LDR Sensor** | `AO` (Analog) | `ADC0` | `A0` | Inverted analog output (`950` dark → `50` bright) |

> **Power Supply Note:** Power the 4-module MAX7219 matrix directly from a stable **5V (1A+)** source with a **470µF–1000µF capacitor** across `5V` and `GND` to prevent voltage drops during Wi-Fi transmission.

---

## Project Architecture (Modular Tabs)

| File(s) | Purpose |
| :--- | :--- |
| `ESP12F_DDClock_V1_4.ino` | Main entry point (`setup()` boot sequence and non-blocking `loop()`). |
| `Constants.h` | Hardware pins, timing intervals, API URLs, `DEBUG` macro, and `PROGMEM` HTML UI. |
| `Globals.h` | Shared `ClockConfig` struct, alarm structs, setup enums, and global state declarations. |
| `MaxDisplay.h / .cpp` | MAX7219 initialization, PM dot indicator, setup screen rendering, and scrolling engine. |
| `Sensors.h / .cpp` | DS3231 I2C verification, NTP/RTC time management, LDR reading, and multi-tap touch logic. |
| `BuzzerAlarm.h / .cpp` | Non-blocking 5-melody alarm scheduler, tone preview player, and pin silencing. |
| `WifiService.h / .cpp` | `LittleFS` JSON config persistence, `WiFiManager` captive portal, and `WIFI_AP_STA` setup. |
| `Webservice.h / .cpp` | IP geolocation, Open-Meteo HTTPS client, NTP sync, and HTTP server routes. |
| `OTAservice.h / .cpp` | GitHub `version.txt` checker and HTTPS `ESPhttpUpdate` binary flasher. |

---

## Required Libraries & IDE Settings

Install via **Arduino IDE → Library Manager**:
* **`MD_Parola`** (by majicDesigns)
* **`MD_MAX72XX`** (by majicDesigns)
* **`WiFiManager`** (by tzapu)
* **`RTClib`** (by Adafruit)
* **`ArduinoJson`** (v7.x by Benoit Blanchon)

**Arduino IDE Board Settings:**
* **Board:** `Generic ESP8266 Module` (or `NodeMCU 1.0 (ESP-12E Module)`)
* **Flash Size:** `4MB (FS:1MB OTA:~1019KB)` *(Required for GitHub OTA updates)*
* **Upload Speed:** `115200`

---

## Operation Guide

### 1. First-Time Wi-Fi & Web Setup
1. On boot, the display shows **`SET AP`** for up to **60 seconds**.
2. Connect your phone to the **`DD-Clock-Setup`** Wi-Fi hotspot (default password: **`12345678`**) and select your home 2.4 GHz Wi-Fi network.
3. Once connected, the matrix scrolls **`Connected to: <SSID> * IP Address: <IP>`** and starts displaying the live clock.
4. To configure settings anytime, connect your phone to **`DD-Clock-Setup`** and open **`http://192.168.4.1`** in your browser.

### 2. Offline Touch Sensor Gestures (`GPIO 16` / `D0`)
* **Triple Tap (3 quick taps):** Enters **Offline Setup Mode** (`H:xx`).
* **Single Tap (in Setup Mode):** Increments the currently displayed value.
* **Double Tap (in Setup Mode):** Advances through **`H:xx` (Hour) → `M:xx` (Minute) → `D:xx` (Day) → `MMM` (Month) → `YYYY` (Year) → `SAVED`**.
* **Single Tap (while Alarm is ringing):** Immediately stops the active alarm.
* *Auto-Exit:* Setup mode cancels automatically after 20 seconds of inactivity.

### 3. Wireless GitHub OTA Updates
1. Increment `#define FW_VERSION` in `Constants.h` (e.g., `"1.6.0"`).
2. In Arduino IDE, select **Sketch → Export Compiled Binary**.
3. Upload the compiled `.bin` file as `firmware.bin` and a plain text file `version.txt` (containing `1.6.0`) to your GitHub repository.
4. Open **`http://192.168.4.1`**, verify your Raw GitHub URLs, and tap **Check & Install GitHub Update**.
