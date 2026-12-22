# automatic_pill_dispenser_project
An IoT-enabled medication reminder and acknowledgement prototype built on the **ESP32 DevKit** and the **Blynk IoT** cloud platform. It provides visual and audible alerts via a $16\times2$ I²C LCD, red/green LEDs, and a buzzer, records user acknowledgement through a debounced push button, syncs status back to Blynk, and actuates an empty servo demonstration gate.
---

## Key Features

- **Remote Trigger & Status Sync:** Trigger reminders remotely via Blynk virtual pin `V3` and monitor `READY`, `ALERT`, and `ACKNOWLEDGED` states.
- **Dual Local Alerts:** Displays state messages on a $16\times2$ I²C LCD (`0x27`) while blinking a red LED and buzzer every `200 ms` during an active reminder.
- **Debounced Acknowledgement:** Uses a physical push button (`INPUT_PULLUP`) sampled every `30 ms` with a `40 ms` debounce window.
- **Demonstration Gate:** Moves a servo to `90°` on acknowledgement and automatically returns it to `0°` after `700 ms`.
- **Non-Blocking Timer Architecture:** Uses `BlynkTimer` for periodic tasks instead of blocking `delay()` loops in normal operation.
- **Connection Fault Monitoring:** Checks Wi-Fi and Blynk connectivity every `10 s`, displaying offline/reconnect messages on the LCD when needed.

---

## System States & Observed Behavior

| State | Trigger | LCD Display | Local Indicators | Blynk Status |
| :--- | :--- | :--- | :--- | :--- |
| **System Ready** | Wi-Fi & Blynk connected | `MEDICARE IoT` / `SYSTEM READY` | Green LED ON; Red LED & buzzer OFF | `V0 = READY` |
| **Reminder Active** | `V3 = 1` on Blynk | `MEDICARE IoT` / `REMINDER ACTIVE` | Red LED & buzzer blinking; Green LED OFF | `V0 = ALERT`, `V1 = 1` |
| **Reminder Acknowledged** | Push button pressed | `REMINDER` / `ACKNOWLEDGED` | Red LED & buzzer OFF; Green LED ON; servo sweeps to `90°` for `700 ms` | `V0 = ACKNOWLEDGED`, `V1 = 0`, `V2 = 1` |

---

## Hardware & Pinout

| Component | ESP32 Pin | Purpose / Notes |
| :--- | :--- | :--- |
| Red LED | `GPIO 18` | Active reminder indicator |
| Green LED | `GPIO 19` | Ready / acknowledged indicator |
| Buzzer signal | `GPIO 23` | Audible reminder alert |
| Push button | `GPIO 25` | User acknowledgement (`INPUT_PULLUP`, active `LOW`) |
| LCD SDA | `GPIO 21` | I²C data (`16x2` LCD at `0x27`) |
| LCD SCL | `GPIO 22` | I²C clock |
| Servo signal | `GPIO 13` | Demonstration gate (50 Hz, 500–2400 µs pulse range) |
| LCD VCC / GND | VCC & common GND | Use a module-rated power supply |

---

## Blynk Cloud Configuration

- **Template Name:** `Smart Pill Dispenser`
- **Template ID (from report appendix):** `TMPL3r0oDVogg`

| Virtual Pin | Direction | Function |
| :--- | :--- | :--- |
| `V0` | Output (text) | Status text: `READY`, `ALERT`, or `ACKNOWLEDGED` |
| `V1` | Output | `1` while a reminder is active, otherwise `0` |
| `V2` | Output | `1` after acknowledgement, otherwise `0` |
| `V3` | Input (switch) | Write `1` to trigger a reminder; reset to `0` on acknowledgement |

---

## Firmware & Timer Tasks

Built with the **Arduino framework** for ESP32 using:
- `WiFi.h`
- `BlynkSimpleEsp32.h`
- `ESP32Servo.h`
- `Wire.h`
- `LiquidCrystal_I2C.h`
- `BlynkTimer`

| Task | Interval | Responsibility |
| :--- | :--- | :--- |
| `checkButton()` | `30 ms` | Samples button state with `40 ms` debounce; calls `acknowledgeReminder()` on stable `LOW` |
| `blinkAlert()` | `200 ms` | Toggles red LED and buzzer while `alertActive` is true |
| `checkGate()` | `50 ms` | Returns servo to `0°` after `700 ms` |
| `checkConnections()` | `10 s` | Checks Wi-Fi and Blynk status; updates LCD and reconnects if dropped |

---

## Getting Started (Arduino IDE)

1. Install the **ESP32 board package** and required libraries (`Blynk`, `ESP32Servo`, `LiquidCrystal_I2C`) in the Arduino IDE.
2. Create a **Smart Pill Dispenser** template and dashboard in Blynk with virtual pins `V0`–`V3`.
3. Update the firmware credentials and token before flashing:
   - `BLYNK_AUTH_TOKEN`
   - `ssid` and `pass`
4. Wire the peripherals according to the pinout table above (ensuring common ground and appropriate supply ratings).
5. Flash to the ESP32 DevKit and open Serial Monitor at `115200` baud.


## Limitations & Future Scope

- **Current limitations:** No dose-intake verification, manual triggering via Blynk rather than local scheduled alarms, and reliance on Wi-Fi/Blynk connectivity.
- **Planned extensions:**
  - Face-recognition-based patient profile selection (e.g., webcam + OpenCV matching, beyond detection alone).
  - Patient and prescription database (CSV or SQLite) with medicine labels, quantities, and schedules.
  - Dose and schedule validation with event logging prior to dispensing.
  - Direct doctor–patient communication for prescription updates and clarifications.

---

  - Harshithaa Shinde S (`1DS25ET043`)
  - Hasini Gupta PS (`1DS25ET044`)
  - Ishitha (`1DS25ET048`)
