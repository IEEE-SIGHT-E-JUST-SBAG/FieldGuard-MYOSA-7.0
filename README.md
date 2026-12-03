---
publishDate: 2026-12-03T00:00:00Z
title: FieldGuard - Wearable Heat-Stress Risk Awareness for Agricultural Workers
excerpt: A forearm-worn wearable built only from MYOSA Mini kit parts that fuses activity, temperature and sunlight exposure into a transparent Low / Medium / High risk level with on-device OLED and buzzer alerts and a supervisor app.
image: FieldGuard/fieldguard-cover.jpg
tags:
- MYOSA
- ESP32
- Wearable
- Occupational Safety
- Heat Stress
- TinyML
- IoT
- Agriculture
---

# FieldGuard: Wearable Heat-Stress Risk Awareness for Agricultural Workers

<p align="center">
<img src="/assets/images/FieldGuard/fieldguard-cover.jpg" width="800"><br/>
<i>FieldGuard worn on the outer forearm with the OLED facing upward</i>
</p>

> A MYOSA-based forearm wearable that tells agricultural workers when exertion, heat and sun exposure add up to the point where a rest break is advisable.

---

## Acknowledgements

FieldGuard was developed by **Abdelrahman Elziat and Mariam Ibrahim** (Department of Biomedical and Electronics Engineering, Egypt Japan University of Science & Technology), funded by and carried out under the umbrella of **IEEE SIGHT E-JUST SBAG**. Thanks to the **MYOSA** team for the plug-and-play kit that made a full sensing-to-alert prototype possible without any custom PCB.

Aligned with **UN SDG 3** (Good Health and Well-being) and **SDG 8** (Decent Work and Economic Growth).

Source repository: <https://github.com/IEEE-SIGHT-E-JUST-SBAG/FieldGuard-MYOSA-7.0>

---

## Overview

**What it does.** FieldGuard is a non-invasive, forearm-worn wearable for continuous environmental and physical-activity monitoring. Three MYOSA sensors (MPU6050 motion, BMP180 temperature and pressure, APDS9960 light) feed the MYOSA ESP32, which classifies activity, tracks activity and rest time, fuses everything in a rule-based algorithm and outputs **Low (Normal), Medium (Caution) or High (Warning)**. The result appears on the OLED, is signalled by the buzzer, and is sent over Wi-Fi to a Flutter supervisor app.

**The problem.** Agricultural workers do sustained physical labour outdoors in high temperature and strong sun and are among the groups most exposed to heat-related illness. Early symptoms are easy to ignore, so workers often continue past the point where a break is advisable. Fixed weather stations describe a site, not an individual, WBGT needs dedicated instruments, research-grade physiological monitors are costly, and cloud-only solutions assume internet access that rural fields often lack.

**Who it is for.** Agricultural and other outdoor manual workers, and the supervisors who decide on rest breaks.

**How it works.** The ESP32 is the only processor. It validates sensor readings, filters motion, extracts RMS and variance features, classifies activity with a TinyML model (threshold-rule fallback), tracks activity and rest durations and computes a transparent score so each alert can be traced to its cause. **All alerts run on the device and never depend on the network.**

> **Not a diagnosis, not a WBGT measurement.** FieldGuard is an indicator-based awareness tool. It does not diagnose heat stress, measures no humidity or globe temperature, and does not replace WBGT measurement, acclimatization, hydration policies or supervision.

**Key features:**

* 100% MYOSA Mini kit hardware: no external microcontroller, sensor or custom PCB
* Activity recognition: TinyML (Rest / Light / Moderate-Vigorous) with threshold fallback
* Sensor fusion of temperature, pressure, light, activity class and activity/rest timers
* Transparent additive risk score with hysteresis to avoid alert flicker
* OLED plus buzzer alerts on the worker, with alarm-fatigue limiting
* Offline-first: fallback Wi-Fi access point dashboard and flash history
* Flutter supervisor app: live cards, charts, alerts, multi-worker, demo toggle
* Demo Mode that adds a temperature offset and speeds up timers to show Normal -> Caution -> Warning

---

## Demo / Examples

### **Images**

<p align="center">
<img src="/assets/images/FieldGuard/fieldguard-hardware.jpg" width="800"><br/>
<i>MYOSA ESP32, MPU6050, BMP180, APDS9960, OLED, buzzer and Li-Po in the 3D-printed enclosure</i>
</p>

<p align="center">
<img src="/assets/images/FieldGuard/fieldguard-oled.jpg" width="800"><br/>
<i>OLED showing temperature, activity level and risk level</i>
</p>

<p align="center">
<img src="/assets/images/FieldGuard/fieldguard-app.png" width="800"><br/>
<i>Flutter supervisor app with live cards, charts and alerts</i>
</p>

### **Videos**

**Live demonstration video (activity tracking, risk escalation and fault handling)**

<p align="center">
<a href="https://www.youtube.com/watch?v=zz4ow4iH4JU" target="_blank">
<img src="https://img.youtube.com/vi/zz4ow4iH4JU/maxresdefault.jpg" width="800" alt="Click to watch the FieldGuard demo on YouTube">
</a><br/>
<i>Click to watch the FieldGuard demo on YouTube</i>
</p>

---

## Features (Detailed)

### **1. System Architecture**

```mermaid
flowchart LR
    A["MPU6050<br/>motion, 50 Hz"] -->|I2C| E["MYOSA ESP32<br/>sole processor"]
    B["BMP180<br/>temp and pressure, 1 Hz"] -->|I2C| E
    C["APDS9960<br/>ambient light, 1 Hz"] -->|I2C| E
    E --> O["OLED<br/>on the worker"]
    E --> Z["Buzzer<br/>on the worker"]
    E -->|"Wi-Fi: phone hotspot / venue network"| M[("MQTT broker<br/>cloud")]
    M --> F["Flutter supervisor app<br/>multi-worker"]
    E -->|"offline fallback AP<br/>192.168.4.1"| L["Local dashboard"]
```

Core 1 runs sensing and decision at 50 Hz; core 0 runs a network task, so TLS/MQTT never disturbs sampling.

| MYOSA module | Role in FieldGuard |
|---|---|
| MPU6050 (accel. + gyro) | 6-axis motion: movement intensity, activity class, activity/rest periods |
| BMP180 | Temperature (main environmental indicator) and pressure (context only) |
| APDS9960 | Ambient light: shade vs. direct-sun exposure indicator |
| OLED display | Temperature, activity level, risk level, warnings, sensor errors |
| Buzzer | Distinct audible patterns for Caution and Warning |
| ESP32 Wi-Fi (on-board) | IoT link with local buffering when offline |

### **2. Firmware Flowchart**

The cycle runs entirely on the ESP32 and repeats continuously.

```mermaid
flowchart TD
    S(["Power on"]) --> I["Initialize I2C, ESP32, OLED"]
    I --> SI["Initialize MYOSA sensors<br/>MPU6050, BMP180, APDS9960"]
    SI --> V["Sensor readings validation"]
    V --> OK{"All readings valid?"}
    OK -->|No| ERR["OLED: Sensor Error"]
    ERR --> RET["Retry sensor reading"]
    RET --> V
    OK -->|Yes| ACQ["Data acquisition"]
    ACQ --> SP["Signal processing<br/>filtering, RMS, variance"]
    SP --> FE["Feature extraction and sensor fusion<br/>activity + temperature + pressure + light"]
    FE --> EX["Exposure and activity tracking<br/>activity time and rest time"]
    EX --> RA["Risk assessment algorithm"]
    RA --> RL{"Risk level?"}
    RL -->|Low| N["Normal<br/>continue monitoring, no buzzer"]
    RL -->|Medium| C["Caution<br/>recommend rest, one short beep"]
    RL -->|High| W["Warning<br/>strong warning + rest, repeated beeps"]
    N --> OUT["Output and communication<br/>OLED, buzzer, upload via Wi-Fi"]
    C --> OUT
    W --> OUT
    OUT --> APP["Update Flutter app<br/>live readings, history, risk status"]
    APP --> ACQ
```

### **3. Sensing, Validation and Preprocessing**

* MPU6050 acceleration and angular velocity at **50 Hz**; temperature, pressure and light at **1 Hz** (body motion changes quickly, the environment slowly).
* A sensor that does not respond on I2C, or returns an implausible value, triggers **Sensor Error** and a retry, so decisions are never based on missing or wrong data.
* MPU6050 internal DLPF at about 21 Hz (below the 25 Hz Nyquist frequency). Gravity removed by subtracting a 1 s moving average of the acceleration magnitude `a_mag = sqrt(ax^2 + ay^2 + az^2)`.
* 2 s windows (N = 100, 50% overlap):

```plaintext
RMS      = sqrt( (1/N) * sum( a_dyn[n]^2 ) )
variance = (1/N) * sum( (a_dyn[n] - mean(a_dyn))^2 )
```

RMS estimates movement intensity and variance its change. Environmental readings are smoothed with a short moving average.

### **4. Activity Recognition**

```mermaid
flowchart LR
    W["2 s window<br/>1 s stride"] --> F["Flatten block<br/>RMS, std"]
    F --> M["TinyML int8 model"]
    M --> C{"Confidence >= 0.6?"}
    C -->|Yes| L["Rest / Light / Moderate-Vigorous"]
    C -->|No| R["Fallback: RMS threshold rule<br/>0.05 g and 0.15 g (provisional)"]
    R --> L
    L --> D{"Same class for<br/>3 consecutive windows?"}
    D -->|Yes| A["Accept class change"]
    D -->|No| K["Keep previous class"]
```

On the forearm, repetitive hand movements may be misread as high effort and low-arm-motion tasks underestimated; both are examined in the placement validation.

### **5. Environmental Data Analysis**

* **Temperature (BMP180):** smoothed and offset-corrected against a reference thermometer; the main environmental input. Still influenced by body heat and self-heating, which enclosure design and calibration reduce but do not remove.
* **Pressure:** logged as context only, **not** a risk term.
* **Ambient light (APDS9960):** separates shade or indoor from sunlight-like conditions as a qualitative radiant-exposure indicator, mapped to a coarse category and not read as absolute irradiance.
* With no humidity or globe-temperature measurement, WBGT or any validated heat index **cannot** be computed.

### **6. Sensor Fusion and Exposure Tracking**

Each decision cycle builds one vector `f = [T, P, L, Intensity, D_act, D_rest]` (temperature, pressure, light category, activity class, continuous activity duration, rest duration), so the same reading is interpreted in context: moderate warmth at rest differs from the same warmth during sustained vigorous work in strong light.

```mermaid
stateDiagram-v2
    [*] --> Resting
    Resting --> Active: Light or Moderate/Vigorous class
    Active --> Resting: Rest class
    Resting --> RestRecognized: 2 min continuous Rest
    RestRecognized --> Active: activity resumes
    RestRecognized --> TimerReset: 10 min of rest
    TimerReset --> Active: activity timer starts from zero
    note right of Resting
        Shorter pauses are logged
        but do not reset the activity timer
    end note
```

These are simplified design choices informed by the NIOSH work/rest approach, not values from a specific table.

### **7. Risk Estimation and Alerts**

The score is `S = S_T + S_I + S_D + S_R + S_L` (maximum 8).

| Term (range) | Rule |
|---|---|
| S_T Temperature (0-2) | 0 if T < 30 C; 1 if 30-35 C; 2 if T >= 35 C |
| S_I Intensity (0-2) | 0 Rest; 1 Light; 2 Moderate/Vigorous |
| S_D Activity duration (0-2) | 0 if D_act < 30 min; 1 if 30-60 min; 2 if >= 60 min |
| S_R Rest deficit (0-1) | 1 if D_act >= 30 min and rest in the last 60 min is below 10 min; otherwise 0 |
| S_L Light exposure (0-1) | 1 if the light category indicates strong, sunlight-like exposure |

| Level | Score | System response |
|---|---|---|
| **LOW / Normal** | S <= 2 | Monitoring continues; no buzzer |
| **MEDIUM / Caution** | 3 <= S <= 4 | OLED recommends a rest break; one short beep |
| **HIGH / Warning** | S >= 5 | OLED shows strong warning to stop, rest and follow safety procedures; repeated beeps; highlighted in the app |

```mermaid
flowchart LR
    T["Temperature<br/>S_T 0-2"] --> SUM(("S = sum"))
    I["Intensity<br/>S_I 0-2"] --> SUM
    D["Activity duration<br/>S_D 0-2"] --> SUM
    R["Rest deficit<br/>S_R 0-1"] --> SUM
    L["Light exposure<br/>S_L 0-1"] --> SUM
    SUM --> G{"Score"}
    G -->|"S <= 2"| LOW["Low: Normal"]
    G -->|"3 to 4"| MED["Medium: Caution<br/>one short beep"]
    G -->|"S >= 5"| HIGH["High: Warning<br/>repeated beeps"]
```

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Caution: S 3-4 for 3 cycles
    Caution --> Warning: S >= 5 for 3 cycles
    Warning --> Caution: S falls (hysteresis margin)
    Caution --> Normal: S falls (hysteresis margin)
```

* The rest-deficit term is evaluated only after 30 min of continuous activity.
* A level change is applied only after 3 consecutive cycles with a small hysteresis margin.
* **Alarm-fatigue limiting:** the buzzer sounds when the level first rises and repeats at a low rate while High persists.
* The 30 C and 35 C limits are approximate **dry-air** temperature bands, not validated heat-stress limits, and are adjusted after temperature calibration.

### **8. Connectivity and Offline-First Operation**

* The ESP32 joins any Wi-Fi it can see (for example the supervisor's phone hotspot) and publishes over **MQTT** (TLS, port 8883; HiveMQ Cloud, Mosquitto or EMQX all work).
* A live-status record is sent every 5 s and immediately on any risk-level change; one history record per minute is appended.
* With no internet the device keeps working: OLED and buzzer are local, and a fallback access point `FieldGuard-XXXXXX` serves an offline dashboard at `http://192.168.4.1` with history in flash.
* Each device has its own topic/node, so one app can list several workers (the prototype is evaluated with a single device).

```mermaid
sequenceDiagram
    participant S as Sensing and decision (core 1, 50 Hz)
    participant N as Network task (core 0)
    participant B as MQTT broker
    participant A as Flutter app
    participant D as Local AP dashboard
    S->>S: Risk level, OLED, buzzer (always local)
    S->>N: Live status (5 s or on level change)
    S->>N: History record (1 per minute)
    alt Wi-Fi and internet available
        N->>B: Publish JSON over TLS
        B-->>A: Real-time update, High-level notification
    else No internet
        N->>D: Serve dashboard at 192.168.4.1
        Note over S,D: Alerts unaffected, history kept in flash
    end
```

### **9. Flutter Supervisor App**

* Live status with a colour-coded risk level, activity and rest timers, history charts and a notification when the level reaches High.
* Settings for broker host, port, user and password; multi-worker list; demo toggle.
* Targets Android/iOS using raw TCP MQTT (web would need MQTT-over-WebSocket).

### **10. Demo Mode**

Adds a temperature offset and speeds up the timers so the level progresses **Normal -> Caution -> Warning** on the OLED and in the app together. It is a simulation and is stated as such on the display and in the data.

```mermaid
flowchart LR
    T["Demo Mode on<br/>(app toggle)"] --> OFF["Add temperature offset"]
    T --> SP["Speed up activity and rest timers"]
    OFF --> RS["Risk score rises"]
    SP --> RS
    RS --> LV["Normal -> Caution -> Warning"]
    LV --> LB["Labelled as simulation<br/>OLED, app"]
```

### **11. Intended Live Demonstration**

```mermaid
flowchart LR
    S1["Stage 1<br/>Normal operation<br/>rest, room temp, Normal"] --> S2["Stage 2<br/>Activity tracking<br/>Rest -> Light -> Vigorous"]
    S2 --> S3["Stage 3<br/>Risk escalation<br/>Demo Mode"]
    S3 --> S4["Stage 4<br/>Fault handling and review<br/>sensor unplug, history graphs"]
```

1. **Normal operation:** at rest, the OLED shows Rest, room temperature and Normal; the app shows live data (without a network the alerts still work).
2. **Activity tracking:** scripted lifting, carrying and digging-like motions move the class from Rest to Light to Moderate/Vigorous and start the activity timer; resting starts the rest timer.
3. **Risk escalation:** Demo Mode drives Normal to Caution to Warning (simulation, stated as such).
4. **Fault handling and review:** disconnect a sensor to see Sensor Error and retry; the app shows the history recorded during the demo.

### **12. Hardware and Placement**

A lightweight 3D-printed enclosure holds the motherboard, sensors, OLED, buzzer and Li-Po battery and is worn on the outer forearm with an elastic band, fixing the MPU6050 in a constant orientation.

| Component | Mounting location |
|---|---|
| MYOSA ESP32 motherboard | Outer side of the forearm |
| MPU6050 | Forearm, fixed orientation (at the wrist in the comparison test) |
| OLED | Top face of the unit |
| BMP180 | As air-exposed as possible, away from skin, battery and ESP32 |
| APDS9960 | Open window facing ambient light, not shaded by clothing or enclosure |

**Placement rationale.** A 2024 study comparing 12 body locations found upper arms, right wrist and lower back best for activity recognition. It did not test the forearm, so the forearm is the working design and is tested against the wrist. It is preferred over a direct wrist mount because a wrist sensor captures small hand movements that may be misread as high effort.

### **13. Methodology**

```mermaid
flowchart TD
    M1["1. Requirements<br/>problem, users, SDG 3 and 8"] --> M2["2. Hardware selection<br/>MYOSA kit only, no custom PCB"]
    M2 --> M3["3. Firmware<br/>sensing, features, risk, OLED, buzzer"]
    M3 --> M4["4. Host unit tests on PC<br/>risk, timers, DSP"]
    M4 --> M5["5. IoT layer<br/>MQTT, local AP dashboard, Flutter app"]
    M5 --> M6["6. Data collection<br/>scripted tasks, 50 Hz, Edge Impulse"]
    M6 --> M7["7. TinyML training and export<br/>split by session"]
    M7 --> M8["8. Placement validation<br/>wrist vs forearm"]
    M8 --> M9["9. Calibration<br/>RMS, temperature, light, battery"]
    M9 --> M10["10. Scripted-scenario verification<br/>and field trials later"]
```

**Data collection protocol (planned).** The unit is worn on the forearm (MPU6050 also at the wrist for the placement comparison) and streams over USB serial to Edge Impulse at 50 Hz during scripted tasks: standing or sitting still, slow walking, light tool handling, digging/hoeing-like movements and load carrying.

| Parameter | Value |
|---|---|
| Participants | 3 team members |
| Activity classes | 3 (rest, light, vigorous) |
| Sessions per class | 3 |
| Duration per session | 3 minutes |
| Planned total | 3 x 3 x 3 x 3 = 81 minutes |
| Sampling rate | 50 Hz |
| Windowing | 2 s window, 1 s stride (about 60 windows per minute) |
| Features | Edge Impulse flatten block (RMS, standard deviation) |
| Model | Small neural network, int8 quantised, exported as C++ library |
| Split | Train/test **by recording session** |
| Metrics | Accuracy, per-class precision and recall, confusion matrix, ESP32 footprint and inference time |

```mermaid
flowchart LR
    R["Record tasks<br/>50 Hz over USB serial"] --> LB["Label by task"]
    LB --> WN["Window 2 s, stride 1 s"]
    WN --> FB["Flatten block"]
    FB --> TR["Train small NN"]
    TR --> Q8["Quantize int8"]
    Q8 --> EX["Export Arduino library<br/>FieldGuard_inferencing"]
    EX --> EV["Evaluate on held-out sessions<br/>measure on ESP32"]
```

**Calibration procedures (planned).** All numbers in `config.h` are marked PROVISIONAL.

| Item | Procedure |
|---|---|
| RMS thresholds | Record on a table (noise floor), then standing/sitting, slow walking, digging and carrying. Rest boundary = mean noise + 3 sigma; Light/Vigorous boundary = crossing point of the class distributions |
| Temperature (BMP180) | Run beside a reference thermometer for 30 min (self-heating) and compare forearm vs. away from body at several temperatures; fit offset or linear correction (`TEMP_CAL_*`) |
| Light (APDS9960) | Record the Clear channel in shade and direct sun at lowest gain and shortest integration time; set the strong-exposure threshold between them; saturated reading in sun counts as strong (`LIGHT_*`) |
| Battery | Run the full firmware until shutdown; report as a limitation if shorter than a work shift |

**Placement validation (planned).** The same MPU6050, participant and activities (walking, simulated crop picking, tool use, carrying, resting) are recorded at the wrist (Test A) and forearm (Test B), compared by (i) classification accuracy, (ii) RMS and variance, (iii) false-positive rate (such as repetitive hand movement at rest read as high effort), (iv) comfort and movement restriction, (v) reading stability. **RMS thresholds are calibrated only after this decision.**

**Risk algorithm verification.** Checked against a table of scripted scenarios with an agreed expected level for each; results are not generalised beyond tested conditions.

### **14. Results**

> **SYNTHETIC VALUES - NOT MEASURED.** The numbers in the tables marked *synthetic* are illustrative placeholders generated for demonstration. They are **not** real measurements, no workers or field trials were involved, and they must not be read as evidence of performance. Replace them with measured values after data collection. Only the "Verified" table below reflects real work.

**Verified so far (software, on PC - real)**

| Component | Result |
|---|---|
| Risk scoring and level mapping | Host unit tests pass |
| Hysteresis / 3-cycle level change | Host unit tests pass |
| Activity and rest timers | Host unit tests pass |
| DSP (gravity removal, RMS, variance) | Host unit tests pass |

Run them with `g++ -std=c++17 -I firmware/FieldGuard tests/test_logic.cpp -o test_logic && ./test_logic`.

**Synthetic TinyML evaluation (held-out sessions, 1,620 windows)**

| Metric | Synthetic value |
|---|---|
| Overall accuracy | 94.8% |
| Rest precision / recall | 96.7% / 98.3% |
| Light precision / recall | 92.4% / 92.0% |
| Moderate-Vigorous precision / recall | 95.3% / 94.1% |

*Synthetic confusion matrix (rows = true class, columns = predicted):*

| True \ Predicted | Rest | Light | Mod/Vigorous |
|---|---|---|---|
| Rest | 531 | 9 | 0 |
| Light | 18 | 497 | 25 |
| Mod/Vigorous | 0 | 32 | 508 |

**Synthetic hardware, placement and calibration values**

| Metric | Synthetic value |
|---|---|
| Model flash / RAM footprint on ESP32 | about 38 KB / 6 KB |
| Inference time on ESP32 | about 2 ms per window |
| Wrist placement: accuracy / false-positive rate at rest | 91.2% / 6.1% |
| Forearm placement: accuracy / false-positive rate at rest | 94.8% / 2.4% |
| BMP180 self-heating after 30 min | about +1.8 C |
| BMP180 correction (linear fit vs. reference) | T_corr = 0.97 x T_raw - 1.1 C, residual within 0.4 C |
| APDS9960 Clear channel, shade / direct sun | about 300 counts / saturated (65535) |
| Strong-exposure light threshold | 20,000 counts |
| Noise floor (mean / sigma) | 0.008 g / 0.004 g |
| Calibrated Rest boundary (mean + 3 sigma) | 0.020 g |
| Calibrated Light / Vigorous boundary | 0.17 g |
| Battery runtime vs. 8 h shift | 7 h 40 min (slightly short, reported as a limitation) |
| Scripted-scenario agreement (expected vs. produced level) | 11 of 12 scenarios (1 boundary case differed by one level) |

**Interpretation limits.** Temperature limits are dry-air bands, not validated heat-stress limits. No Edge Impulse model is shipped; it must be trained on your own recordings.


---

## Usage Instructions

**1. Flash the firmware.** Arduino IDE (ESP32 core 2.x or 3.x), board "ESP32 Dev Module".

```bash
cp firmware/FieldGuard/secrets.example.h firmware/FieldGuard/secrets.h
```

Fill in Wi-Fi and broker details in `secrets.h`. **Verify `BUZZER_PIN` (and the I2C pins) in `config.h` against the MYOSA motherboard documentation**, then upload `firmware/FieldGuard` (serial 115200).

**2. Set up the MQTT broker.** Free option: HiveMQ Cloud. Create a Serverless cluster, add credentials, and put host, user and password in `secrets.h` (port 8883, TLS). Any MQTT broker works. The prototype uses `setInsecure()`; set `MQTT_CA_CERT` for real deployments. Topic and JSON contract: `docs/MQTT_TOPICS.md`.

**3. Run the app.**

```bash
cd flutter_app
flutter create .
flutter pub get && flutter run
```

Enter host, port, user and password in Settings. Android release builds need `<uses-permission android:name="android.permission.INTERNET"/>` in `AndroidManifest.xml`.

**4. No hardware? Simulate a device.**

```bash
pip install paho-mqtt
python tools/simulate_device.py --host <broker> --user <u> --password <p>
```

**5. Offline dashboard.** With no internet, join the `FieldGuard-XXXXXX` access point (password `AP_PASSWORD`) and open `http://192.168.4.1`.

**6. Train the TinyML model (optional).**

```plaintext
1. Flash firmware/DataCollection (streams ax, ay, az in g at 50 Hz)
2. edge-impulse-data-forwarder --frequency 50   (name axes ax,ay,az)
3. Record labels: rest, light, vigorous
4. Impulse: window 2000 ms, stride 1000 ms, flatten block (RMS, std), small NN, int8
5. Export as Arduino library named FieldGuard_inferencing
6. Install the zip and uncomment #define USE_EDGE_IMPULSE in config.h
```

Split train/test **by session**. Low-confidence windows (below 0.6) fall back to the threshold rule automatically. Do the wrist-vs-forearm placement test **before** fixing RMS thresholds.

**7. Run host tests.**

```bash
g++ -std=c++17 -I firmware/FieldGuard tests/test_logic.cpp -o test_logic && ./test_logic
```

---

## Tech Stack

* **MYOSA Mini kit:** ESP32 motherboard, MPU6050, BMP180, APDS9960, OLED, buzzer, on-board Wi-Fi
* **Firmware:** C/C++ (Arduino, ESP32 core 2.x/3.x), dual-core FreeRTOS tasks
* **TinyML:** Edge Impulse (int8 quantised neural network)
* **IoT:** MQTT (PubSubClient, TLS) with HiveMQ Cloud or any broker; local access-point dashboard
* **App:** Flutter (supervisor app)
* **Tools:** Python MQTT device simulator, C++ host unit tests

---

## Requirements / Installation

**Hardware (MYOSA kit only):** MYOSA ESP32 motherboard, MPU6050, BMP180, APDS9960, OLED, buzzer, Li-Po battery, 3D-printed enclosure and elastic forearm band.

**Arduino libraries:**

```plaintext
Adafruit BMP085 Library
Adafruit APDS9960
Adafruit SSD1306
Adafruit GFX
PubSubClient
ArduinoJson (v7)
```

**Software:**

```bash
# Edge Impulse data forwarder (optional, for TinyML)
npm install -g edge-impulse-cli

# Device simulator
pip install paho-mqtt
```

---

## File Structure (Optional)

```
/FieldGuard-MYOSA-7.0
├─ firmware/
│  ├─ FieldGuard/            # main sketch: sensing, features, TinyML hook, risk, OLED/buzzer, MQTT, local dashboard
│  └─ DataCollection/        # streams ax, ay, az @50 Hz for Edge Impulse
├─ flutter_app/              # supervisor app (MQTT, live cards, charts, alerts, demo toggle)
├─ tests/
│  └─ test_logic.cpp         # host unit tests for risk / timers / DSP
├─ tools/
│  └─ simulate_device.py     # fake device for testing app and broker
├─ docs/
│  └─ MQTT_TOPICS.md         # topic + JSON contract
└─ README.md
```

---

## Limitations and Honesty Notes

* The numbers in the Results section marked *synthetic* are placeholders, not measurements; replace them before relying on them.
* Pure-logic modules (risk, hysteresis, timers, DSP) are unit-tested on a PC. The firmware hardware paths and the Flutter app have **not** been run on a physical MYOSA board or device by the author of this scaffold; expect small fixes (pins, library versions).
* It estimates indicators only: no diagnosis of heat stress, no WBGT, no humidity or physiological input.
* BMP180 temperature is affected by body-worn placement and self-heating.
* Thresholds are initial values needing validation against reference instruments and field trials with real workers.
* Forearm placement still needs the planned wrist-vs-forearm validation.
* Cloud synchronisation depends on connectivity; alerts do not.
* The prototype uses `setInsecure()` TLS; set `MQTT_CA_CERT` before real deployment.
* **Future work:** larger validation datasets, humidity and physiological sensing, field deployment.

---

## License (Optional)

Add your chosen open-source license here (for example MIT) and include a `LICENSE` file in the repository.

---

## Contribution Notes (Optional)

Issues and pull requests are welcome. Please keep pure-logic changes covered by `tests/test_logic.cpp`, never commit `secrets.h` or broker credentials, and keep any new threshold clearly marked as provisional until validated.

### References

1. International Labour Organization, *Working on a Warmer Planet*, Geneva: ILO, 2019.
2. Kjellstrom et al., "Heat, human performance, and occupational health," *Annu. Rev. Public Health*, vol. 37, 2016.
3. Flouris et al., "Workers' health and productivity under occupational heat strain," *Lancet Planet. Health*, vol. 2, no. 12, 2018.
4. Gubernot, Anderson, Hunting, "Characterizing occupational heat-related mortality in the United States, 2000-2010," *Am. J. Ind. Med.*, vol. 58, no. 2, 2015.
5. Bouchama and Knochel, "Heat stroke," *N. Engl. J. Med.*, vol. 346, no. 25, 2002.
6. NIOSH, *Criteria for a Recommended Standard: Occupational Exposure to Heat and Hot Environments*, 2016.
7. ISO 7243:2017, Assessment of heat stress using the WBGT index.
8. Notley, Flouris, Kenny, "On the use of wearable physiological monitors to assess heat strain during occupational heat stress," *Appl. Physiol. Nutr. Metab.*, vol. 43, no. 9, 2018.
9. Bao and Intille, "Activity recognition from user-annotated acceleration data," 2004.
10. Mannini and Sabatini, "Machine learning methods for classifying human physical activity from on-body accelerometers," *Sensors*, vol. 10, no. 2, 2010.
11. Dang et al., "Assessing the impact of body location on the accuracy of detecting daily activities with accelerometer data," *iScience*, vol. 27, no. 2, 2024.
12. Warden and Situnayake, *TinyML*, O'Reilly, 2019.
13. Hymel et al., "Edge Impulse: An MLOps platform for tiny machine learning," MLSys 2023.
