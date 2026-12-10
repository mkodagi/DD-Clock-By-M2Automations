# DD-Clock-By-M2Automations
Desk/Dash Clock, Smart IOT Clock

# DD Clock — Smart Wi-Fi LED Matrix Timepiece

**Developed by M2 Automations** — *Build Future with Natural Intelligence*  
📍 Bengaluru, Karnataka, India | 📞 +91 6362963572 | ✉️ mtwoautomations@gmail.com

**DD Clock** is a modular, Wi-Fi-enabled 4-module LED Matrix smart clock built on the **ESP-12F (ESP8266)**. It features automatic NTP & Google Time synchronization, offline DS3231 RTC fallback, IP-based geolocation, live Open-Meteo weather updates, LDR auto-brightness, capacitive touch controls, 5 multi-tone alarms, a glassmorphic web configuration portal, and wireless GitHub OTA firmware updates.

---

## Key Features

* **Commercial Unit Identification (`M2-DDClock-XXXX`):**
  * Automatically generates a hardware-unique SoftAP SSID (`M2-DDClock-XXXX`) and local mDNS hostname (`http://ddclock-xxxx.local`) from the ESP8266 Chip ID—eliminating collisions when multiple clocks operate on the same Wi-Fi network.
* **Intelligent Online & Offline Timekeeping:**
  * Syncs with `pool.ntp.org` and `https://google.com`.
  * **Smart DS3231 RTC Protection:** Writes to the DS3231 only if backup coin-cell power is lost (`rtc.lostPower()`) or if drift exceeds **60 seconds**. When no RTC is attached, automatically re-syncs via NTP every **24 hours**.
  * **12H / 24H Format:** Features a true 1-second heartbeat colon (`0.5s ON / 0.5s OFF`) and a visual top-right PM indicator dot.
* **180° Display Flip:**
  * Rotates the clock face, PM dot, visual right-to-left scrolling banners, and Snake gameplay 180° for upside-down mounting—toggleable via Web UI or offline touch setup (`FLP:Y/N`).
* **Dual Independent Information Banners:**
  * **Date & Weather Banner (Default 30s):** Scrolls full weekday name, date, city, outdoor temperature & humidity (`Friday, 04-DEC-2026   Bengaluru 24.5C   Hum 68%`), plus indoor `Room Temp:` & `Room Hum:` automatically when a **DHT22** sensor is connected.
  * **Custom Scrolling Banner (Default 9s):** Independent user-configurable message ticker.
* **Thermal-Safe Capped LDR Auto-Brightness:**
  * Scales smoothly from `0` (dark) up to the user's **Manual Brightness slider** setting (`0–15`, default `5`) to prevent excess heat and LED multiplexing noise.
* **5 Multi-Tone Alarms & Hourly Chimes:**
  * 5 independent alarms with 5 piezo melodies (`Beep`, `Chime`, `Arpeggio`, `Pulse`, `Raga`) and live web preview buttons.
  * Top-of-hour chime (`C6 → E6`) suppressed during **2 configurable Quiet Hour windows**.
* **Pomodoro / Countdown Timer:**
  * Web presets (`25m Work`, `5m Break`, custom `1–99m`) and offline touch picker (`T:xx` with `+10m` single-tap and `+1m` triple-tap).
* **Built-In Nokia Snake Game:**
  * 32×8 LED matrix gameplay with wrap-around walls, progressive speed, persistent `LittleFS` high score, and dual controls:
    * **Touch Sensor:** Short tap = turn right, long press (`0.35s`) = turn left, 3-second hold = exit.
    * **Web Dashboard:** Low-latency `onpointerdown` Turn Left / Turn Right buttons with a 2-step turn queue.
* **Dynamic GPIO Pinout & Offline-Triggered GitHub OTA (`UPD SW`):**
  * Reassign peripheral GPIOs directly from the collapsible glassmorphic web dashboard (`192.168.4.1` / `ddclock-xxxx.local`).
  * Trigger wireless GitHub firmware updates (`version.txt` + `firmware.bin`) directly from the physical touch setup menu (`UPD SW`) with live `OTA 0%–99%` matrix progress.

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
| `ESP12F_DDClock_V1_5_8.ino` | Main entry point (`setup()` boot sequence and non-blocking `loop()`). |
| `Constants.h` | Default GPIOs, timing intervals, API/OTA URLs, `DAY_NAMES`, and chunked `PROGMEM` HTML. |
| `Globals.h` | `ClockConfig`, `AlarmItem`, `QuietWindow`, `SetupField` enums, and global state declarations. |
| `MaxDisplay.h / .cpp` | Dynamic `MD_Parola` driver, 180° flip logic, PM dot, and independent banner schedulers. |
| `Sensors.h / .cpp` | DS3231 verification & offline seeding, dynamic `DHT22` reader, capped LDR mapping, and multi-gesture touch engine. |
| `BuzzerAlarm.h / .cpp` | Non-blocking 5-melody alarm engine, hourly chime with quiet hours, and Pomodoro timer. |
| `SnakeGame.h / .cpp` | 32×8 Nokia Snake engine, 2-step turn queue, 180° coordinate mirroring, and `LittleFS` high score. |
| `WifiService.h / .cpp` | Unique `M2-DDClock-XXXX` ID generator, `LittleFS` JSON storage, `WiFiManager` portal, and `WIFI_AP_STA` setup. |
| `Webservice.h / .cpp` | Chunked HTTP dashboard (`192.168.4.1` / `ddclock-xxxx.local`), IP geolocation, Open-Meteo HTTPS, and smart NTP sync. |
| `OTAservice.h / .cpp` | BearSSL GitHub `version.txt` comparison and `ESP8266httpUpdate` binary flasher with live `%` progress. |

---

## Arduino IDE Compilation & GitHub OTA Release Workflow

### Required Libraries
* `MD_Parola` & `MD_MAX72XX` (by MajicDesigns)
* `WiFiManager` (by tzapu)
* `RTClib` (by Adafruit)
* `ArduinoJson` (v7.x)
* `DHT sensor library` & `Adafruit Unified Sensor` (by Adafruit)

### Board Settings
* **Board:** `Generic ESP8266 Module` *(or `NodeMCU 1.0 (ESP-12E Module)`)*
* **Flash Size:** `4MB (FS:1MB OTA:~1019KB)` *(Required for wireless OTA updates)*
* **Upload Speed:** `115200`
* **Production Flag:** Set `#define DEBUG false` in `Constants.h` for maximum free heap (`~38.5 KB`).

---

## Operation Guide

### 1. First-Time Wi-Fi & Web Setup
1.On Boot, scrolls company name as `DD Clock by M2 Automations`.
2. On boot, the display shows **`SET AP`** for up to **60 seconds**.
3. Connect your phone to the **`DD-Clock-Setup`** Wi-Fi hotspot (default password: **`12345678`**) and select your home 2.4 GHz Wi-Fi network.
4. Once connected, the matrix scrolls **`Unit: * Wifi: <SSID> * IP: <IP>`** and starts displaying the live clock.
5. To configure settings anytime, connect your phone to **`DD-Clock-Setup`** and open **`http://192.168.4.1`** in your browser.

### 2. Offline Touch Sensor Gestures (`GPIO 16` / `D0`)
* **Triple Tap (3 quick taps):** Enters **Offline Setup Mode** (`H:xx`).
* **Single Tap (in Setup Mode):** Increments the currently displayed value.
* **Double Tap (in Setup Mode):** Advances through **`H:xx` (Hour) → `M:xx` (Minute) → `D:xx` (Day) → `MMM` (Month) → `YYYY` (Flip 180) → `FLP:Y/N` (Update Software) → `UPD SW` (Year) → `SAVED`**.
* **Single Tap (while Alarm is ringing):** Immediately stops the active alarm.
* *Auto-Exit:* Setup mode cancels automatically after 20 seconds of inactivity.
* *Exit without save on Long Press.

### 3. Publishing a New GitHub OTA Update
1. Increment `#define FW_VERSION "1.5.x"` in `Constants.h`.
2. In Arduino IDE, select **Sketch → Export Compiled Binary**.
3. Upload the exported `.bin` file (renamed to `firmware.bin`) and updated `version.txt` (`1.5.x`) to your public GitHub repository.
4. On any deployed DD Clock, triple-tap the touch sensor, advance to **`UPD SW`**, and single-tap to download and install wirelessly.
