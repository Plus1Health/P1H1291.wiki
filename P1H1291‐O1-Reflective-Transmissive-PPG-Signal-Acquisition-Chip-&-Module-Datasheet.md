
# P1H1291-O1 Reflective/Transmissive PPG Signal Acquisition Chip & Module Datasheet

> **Document Version:** v1.1 &nbsp;|&nbsp; **Applicable To:** P1H1291-O1 Reflective Photoelectric Pulse Oximeter Module (P1H-O1 PCB Rev. V260701)
>
> This datasheet contains two parts: **(1) P1H1291 Chip-Level Specifications**, **(2) P1H1291-O1 Module User Guide (including AT Command Set)**.

---

## Part 1: P1H1291 Chip Specifications

### 1.1 Overview

The P1H1291-O1 is a custom ASIC by Shenzhen Plus1Health Technology, integrating **dual-wavelength LED driver + photodiode analog front-end (AFE)** for PPG signal acquisition. Designed for wearable SpO2 (blood oxygen) and HR (heart rate) monitoring applications. The chip supports both **reflective** and **transmissive** photoelectric measurement topologies, suitable for fingertip, earlobe, wrist, forehead, and other multi-site acquisition scenarios. Packaged in **QFN-24 (VQFN-24 4x4 mm)**, it requires only a **3-wire UART interface** (RX / TX / GND) to communicate with an external host MCU.

| Item | Specification |
| --- | --- |
| Package | VQFN-24 (RGE) 4×4 mm |
| Operating Voltage | 1.8V - 3.3V ±5% (DVDD_3V) |
| Typical Power (Active) | < 1 mA (excluding LED power) |
| Typical Power (STANDBY) | < 1.0 µA |
| Communication Interface | UART (TTL 3.3V) — 3-wire (RX/TX/GND) |
| Default Baud Rate | 115200 bps (configurable via AT command) |
| Operating Temperature | -20°C ~ +70°C |

### 1.2 Chip Features

The P1H1291 is a custom ASIC (Application Specific Integrated Circuit) with an on-chip complete algorithm pipeline including PPG signal acquisition, digital filtering, status detection, and SpO2/HR computation. The algorithms are pre-programmed into on-chip non-volatile memory and **do not expose any programmable interface**. Users do not need to perform register configuration or algorithm calibration. Upon power-up, the chip automatically completes sensor initialization, signal acquisition, and data output, controlled and queried via standard UART AT commands.

> **Note:** This chip is an algorithm-hardened custom device and is not re-programmable. All signal processing parameters (filter coefficients, detection thresholds, calibration curves, etc.) are calibrated and burned at the factory and cannot be modified by the end user.

---

## Part 2: P1H1291-O1 Module User Guide

### 2.1 Module Overview

The P1H1291-O1 is a reflective SpO2 + heart rate monitoring module based on the P1H1291 chip, integrating LED light sources, photodiode, analog front-end, and MCU. The flexible PCB design allows direct skin-contact wearable use.

| Item | Specification |
| --- | --- |
| Module Model | P1H1291-O1 |
| PCB Revision | V260701 |
| Dimensions | Approx. 35 mm × 12 mm × 2 mm (flexible strip) |
| Interface | 4-wire (VBAT / GND / UART_TX / UART_RX) |
| Power Supply | 1.8V - 3.3V ±5% (LDO regulated recommended) |
| Operating Current | Approx. 1 mA (continuous operation, excluding LED), 1 µA (STANDBY) |
| Measured Parameters | Heart Rate (HR), Blood Oxygen Saturation (SpO2), Perfusion Index (PI), finger presence status |
| HR Range | 30 ~ 240 bpm |
| SpO2 Range | 80% ~ 100% |
| PI Range | 0.0 ~ 20.0 (dimensionless) |
| Sample Rate | 20 Hz (every 50 ms) |
| Response Time | 1~3 seconds to output data after finger placement |

### 2.2 Module Pin Definitions

| Pin | Name | Description |
| --- | --- | --- |
| 1 | VBAT | Power positive (3.3V) |
| 2 | GND | Power ground |
| 3 | UART_TX | Module data transmit (TTL 3.3V) |
| 4 | UART_RX | Module data receive (also serves as STANDBY wake-up source) |

> **Note:** The UART interface operates at TTL 3.3V levels. A level shifter is required when connecting to a 5V MCU.

### 2.3 UART Default Parameters

| Parameter | Value |
| --- | --- |
| Baud Rate | 115200 bps |
| Data Bits | 8 |
| Stop Bits | 1 |
| Parity | None |
| Flow Control | None |
| Command/Response Terminator | `\r\n` |

### 2.4 Power-On Behavior

- On power-up, the module automatically enters **normal operating mode**, begins sampling, and periodically outputs data via UART.
- LEDs (Red / IR) begin periodic flashing (switching every 50 ms).
- UART outputs one line per second by default: `status,hr,spo2,PI\r\n`

---

## Part 3: AT Command Set

### 3.1 General Format

- All commands terminate with `\r\n` (CR+LF).
- All responses terminate with `\r\n`.
- Parameter values are separated from the command name by `=`.

### 3.2 Automatic Output Format

After power-up, the module outputs one line of data per second by default:

```
<status>,<hr>,<spo2>,<PI>\r\n
```

| Field | Range | Description |
| --- | --- | --- |
| status | 0~2 | 0=no finger, 1=finger present, 2=interference |
| hr | 0~240 | Heart rate in bpm (output 0 when no finger) |
| spo2 | 0~100 | SpO2 in % (output 0 when no finger) |
| PI | 0.0~20.0 | Perfusion Index (output 0.0 when no finger) |

**Example Output (no finger):**

```
0,0,0,0.0
0,0,0,0.0
...
```

**Example Output (finger present):**

```
1,68,97,3.5
1,69,97,3.4
...
```

### 3.3 PI (Perfusion Index) Description

| PI Range | Grade | Description |
| --- | --- | --- |
| < 0.2 | Very Weak | Poor signal, data for reference only |
| 0.2 ~ 1.0 | Weak | Low perfusion, keep the measurement site stable |
| 1.0 ~ 5.0 | Normal | Good signal |
| > 5.0 | Strong | Excellent signal |

### 3.4 Command List

#### (1) AT — Test Communication

```
Send: AT\r\n
Response: OK\r\n
```

Checks whether the module is online and verifies UART communication.

#### (2) AT+RAW=<0|1> — Enable/Disable Waveform Data

```
Send: AT+RAW=1\r\n
Response: OK\r\n
        Output: 1,68,97,3.5,32768,32770   ← one line every 50 ms (20 Hz)
                1,68,97,3.4,32766,32772
                ...

Send: AT+RAW=0\r\n
Response: OK\r\n
        Output: 1,68,97,3.5               ← one line every 1 s (1 Hz)
                1,69,97,3.4
                ...
```

| Parameter | Value | Description |
| --- | --- | --- |
| enable | 0 | Disable waveform output, restore 1 line/second (default) |
|  | 1 | Enable waveform output, 20 lines/second (appends RED and IR values) |

**RAW mode output format:**

```
<status>,<hr>,<spo2>,<PI>,<red>,<ir>\r\n
```

- `red`: RED channel filtered sample value (after HP+LP filtering)
- `ir`: IR channel filtered sample value (after HP+LP filtering)

#### (3) AT+STOP=<0|1> — Pause/Resume Data Output

```
Send: AT+STOP=1\r\n   Pause output
Response: OK\r\n
(Module stops sending data but continues sampling and accepting commands)

Send: AT+STOP=0\r\n   Resume output
Response: OK\r\n
```

After pausing, the module still accepts AT commands but does not actively send data.

#### (4) AT+MODE=<0|1> — Adult/Infant Mode

```
Send: AT+MODE=0\r\n   Adult mode (default)
Response: OK\r\n

Send: AT+MODE=1\r\n   Infant mode
Response: OK\r\n
```

#### (5) AT+SENS=<0~100> — Query/Set Sensitivity

```
Send: AT+SENS\r\n         Query current sensitivity
Response: +SENS:50\r\n
          OK\r\n

Send: AT+SENS=80\r\n       Set sensitivity to 80
Response: OK\r\n
```

| Parameter | Description |
| --- | --- |
| 0 | Minimum sensitivity (requires very strong signal to detect presence, suitable for high SNR scenarios) |
| 50 | Default, balanced |
| 100 | Maximum sensitivity (weak signals also detected as present, suitable for weak signal / simulation scenarios) |

#### (6) AT+TOUT=<seconds> — Query/Set Finger-Off Sleep Timeout

```
Send: AT+TOUT\r\n           Query current timeout
Response: +TOUT:30\r\n
          OK\r\n

Send: AT+TOUT=60\r\n         Set timeout to 60 seconds
Response: OK\r\n

Send: AT+TOUT=0\r\n          Disable automatic sleep
Response: OK\r\n
```

| Parameter | Description |
| --- | --- |
| 0 | Disable automatic sleep (never enter STANDBY when no finger detected) |
| 30 | Default, auto-sleep 30 seconds after finger removal |
| 1~3600 | Configurable range (maximum 1 hour) |

#### (7) AT+SLEEP — Enter Sleep

```
Send: AT+SLEEP\r\n
Response: OK\r\n
(Module turns off LEDs, stops sampling, enters STANDBY low-power mode, ~2 µA power consumption)
```

After entering sleep, the module shuts down all peripherals. **A falling edge on the UART RX pin** triggers wake-up. Sending any byte will wake the module.

#### (8) Error Feedback

Unrecognized commands or invalid parameters return:

```
Send: AT+UNKNOWN\r\n
Response: ERROR:1\r\n

Send: AT+SENS=200\r\n
Response: ERROR:2\r\n
```

| Error Code | Meaning |
| --- | --- |
| 1 | Unrecognized command |
| 2 | Parameter out of range |
| 3 | Operation not allowed in current state |

---

### 3.5 Automatic Sleep Mechanism

In addition to manually sending `AT+SLEEP`, the module will automatically enter STANDBY under the following conditions:

- **No-finger timeout:** After 30 consecutive seconds with no finger detected → automatic sleep (timeout configurable or can be disabled via `AT+TOUT`)
- **UART wake-up:** Receiving any AT command → immediately resets the timer and stays active

> **Verified Example** (serial debug screenshot):
>
> `1,100,99,3.5` — output with finger present
>
> `2,100,99,0.8` — output during interference
>
> `OK` — command response

---

### 3.6 Response Times

| Stage | Typical Time |
| --- | --- |
| Finger placed → presence detected | 0.5 ~ 2 seconds |
| Presence detected → HR/SpO2 valid | 1 ~ 5 seconds |
| Finger removed → no-finger detected | 0.5 ~ 2 seconds |
| Sleep wake-up → data output restored | ~1 second |
| Command response time | < 5 ms |

### 3.7 Usage Flow Example

```
// 1. Connect and test
Send: AT
Response: OK

// 2. Check current sensitivity
Send: AT+SENS
Response: +SENS:50
          OK

// 3. Adjust to high sensitivity
Send: AT+SENS=80
Response: OK

// 4. Enable waveform data for PPG waveform plotting
Send: AT+RAW=1
Response: OK
(Outputs one line of waveform data every 50 ms)

// 5. Switch to infant mode
Send: AT+MODE=1
Response: OK

// 6. Pause data output to save bandwidth
Send: AT+STOP=1
Response: OK

// 7. Put module into sleep
Send: AT+SLEEP
Response: OK
(Module enters ~2 µA low-power mode)

// 8. Wake up with any byte
Send: AT
(Module wakes up, automatically resumes data output)
Response: OK
```

> **Host Integration Recommendations:**
>
> 1. Open the corresponding COM port with a serial terminal, baud rate 115200.
> 2. Enable "append CR+LF" when sending AT commands.
> 3. Parse the returned `status,hr,spo2,PI` tuple for GUI display.
> 4. Plotting PPG waveforms requires enabling `AT+RAW=1` and rendering at 20 Hz in real time.
> 5. Display a signal quality indicator bar (green/yellow/red) based on the PI value.

---

© 2026 P1H1291 / P1H1291-O1 Module &nbsp;|&nbsp; Document Version v1.1 &nbsp;|&nbsp; **PLUS1HEALTH**
