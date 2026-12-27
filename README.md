# Intelligent Women's Safety System
### One-Touch SOS | GSM Emergency Alerts | Network-Based Location | Remote Cancellation

![Platform](https://img.shields.io/badge/Controller-LPC2148%20ARM7-blue)
![Language](https://img.shields.io/badge/Language-Embedded%20C-orange)
![Modem](https://img.shields.io/badge/Communication-SIMCom%20A7670C-green)
![IDE](https://img.shields.io/badge/IDE-Keil%20µVision-purple)
![Project](https://img.shields.io/badge/Type-Embedded%20Systems-lightgrey)

An embedded emergency-alert prototype built around the **LPC2148 ARM7 microcontroller**. A dedicated SOS switch starts an alert session. The firmware uses a **SIMCom A7670C GSM modem** to send SMS alerts and place calls, and requests an approximate location using the cellular network. The system also provides an LCD menu, RTC-based timestamps, EEPROM-backed settings and SMS-based remote control.

> **Safety notice:** This is an educational prototype, not a certified personal-safety device. Cellular location may be inaccurate or unavailable, and SMS or calls may fail because of network, SIM, power or service conditions. Do not rely on this prototype as the only way to obtain emergency assistance.

---

## At a Glance

| Item | Description |
|---|---|
| Controller | NXP LPC2148 (ARM7) |
| Programming language | Embedded C |
| GSM modem | SIMCom A7670C |
| User input | 4×4 matrix keypad and control switches |
| Display | 16×2 LCD |
| Timekeeping | RTC module |
| Non-volatile storage | AT24C256 EEPROM |
| Development environment | Keil µVision 4 |
| Location method | Cellular-network-based location; not GPS |

## What the System Does

- **Starts an SOS session:** A dedicated switch is used to initiate an emergency alert.
- **Sends emergency SMS alerts:** The modem sends alert messages to the configured contacts.
- **Shares an approximate location:** The firmware requests a network-based location and includes an available map link in the alert.
- **Places a voice call:** The GSM modem is used to call the configured contact sequence.
- **Sends periodic updates:** Location/status messages can be sent at the configured interval.
- **Supports remote commands:** An authorized contact can request status or stop an active session using the session code.
- **Supports local cancellation:** The user can cancel an active session through the local switch and PIN-protected flow.
- **Provides menu-based configuration:** The keypad and LCD are used to configure contacts, RTC information and message interval.
- **Retains settings:** Contact details and configuration values are stored in external EEPROM.

---

## System Architecture

The LPC2148 coordinates the user-input devices and connected peripherals. The GSM modem provides the communication path to the cellular network and the configured emergency contacts.

```mermaid
flowchart TB
    P[Power Supply] --> MCU

    subgraph INPUTS["User Input"]
        KP["4×4 Matrix Keypad"]
        SOS["SOS Switch"]
        MENU["Menu Switch"]
    end

    subgraph CONTROL["Main Controller"]
        MCU["LPC2148 ARM7<br/>Embedded C Firmware"]
    end

    subgraph DEVICES["Connected Peripherals"]
        LCD["16×2 LCD"]
        RTC["RTC Module"]
        EEPROM["AT24C256 EEPROM"]
        GSM["SIMCom A7670C<br/>GSM Modem"]
    end

    KP --> MCU
    SOS --> MCU
    MENU --> MCU

    MCU --> LCD
    MCU <--> RTC
    MCU <--> EEPROM
    MCU <--> GSM

    GSM <--> NET["Cellular Network"]
    NET --> CONTACTS["Configured Emergency Contacts"]
    CONTACTS -->|"STOP / STATUS SMS"| NET
```

### Main Hardware Blocks

| Block | Role |
|---|---|
| LPC2148 ARM7 | Executes the firmware and coordinates system operation. |
| 4×4 matrix keypad | Accepts PIN entries and menu/configuration input. |
| SOS and menu switches | Provide dedicated SOS and menu-control inputs. |
| 16×2 LCD | Displays startup information, menu options and system status. |
| SIMCom A7670C | Handles SMS, voice-call and cellular-network location operations. |
| RTC module | Supplies date and time information for the system. |
| AT24C256 EEPROM | Stores configured contact details and settings. |

*Use the actual circuit/wiring documentation for physical pin connections. The diagram above is a functional overview, not a wiring schematic.*

---

## How It Works

```mermaid
flowchart TD
    A([Power ON]) --> B[Initialize controller and peripherals]
    B --> C[Load stored settings from EEPROM]
    C --> D[Initialize GSM modem and check network]
    D --> E[Display system status on LCD]
    E --> F{{Wait for user input}}

    F -->|Menu switch| G[Request PIN]
    G --> H{PIN valid?}
    H -->|Yes| I[Open configuration menu]
    H -->|No| F
    I --> J[Update contacts, RTC or message interval]
    J --> F

    F -->|SOS switch| K[Check SOS activation]
    K --> L[Start SOS session]
    L --> M[Request network-based location]
    M --> N[Send alert SMS and place call]
    N --> O[Send periodic updates while session is active]
    O --> Q{Cancellation or status command?}
    Q -->|Valid STOP command| R[Stop SOS session]
    Q -->|Local cancellation and PIN| R
    Q -->|STATUS command| S[Send session status]
    S --> O
    Q -->|No command| O
    R --> F
```

### SOS Alert Sequence

1. The user activates the dedicated SOS switch.
2. The firmware validates the switch input and starts an SOS session.
3. A session code is created for the active session.
4. The modem checks network availability and requests a cellular-network location.
5. The firmware sends an SOS SMS containing available session, timestamp and location information.
6. The configured call sequence is initiated.
7. Periodic updates continue while the session remains active.
8. The session ends after a valid remote cancellation command or the local cancellation procedure.

---

## SMS Commands

The session code included in the alert is used with the commands below.

| SMS command | Purpose |
|---|---|
| `STOP <session_code>` | Requests cancellation of the active SOS session. |
| `STATUS <session_code>` | Requests the current SOS session status. |

The firmware validates the sender and session code before accepting a remote command. Do not publish real phone numbers, PINs or active session codes in screenshots or source files.

### Example Alert Format

```text
SOS ALERT! HELP NEEDED.
ID: <session_code>
TIME: <time and date>
LOC: <map link or location unavailable>
REPLY STOP <session_code> TO STOP.
```

---

## Hardware and Development Tools

### Hardware

- LPC2148 ARM7 development board
- SIMCom A7670C GSM modem with SIM and antenna
- AT24C256 I²C EEPROM
- 16×2 LCD
- 4×4 matrix keypad
- SOS and menu switches
- RTC module
- Suitable regulated power supplies and interface connections

### Software and Tools

- Keil µVision 4 — firmware development
- Embedded C — application and peripheral drivers
- Flash Magic — LPC2148 programming
- Serial terminal — modem AT-command testing

**Power and interface note:** Use a suitable supply for the GSM modem and verify the exact carrier-board voltage and UART logic-level requirements before connecting it to the controller. Ensure a common ground where required.

---

## Firmware Organization

The firmware is separated into modules to keep peripheral drivers and application logic organized.

| Module | Main files | Responsibility |
|---|---|---|
| Main application | `project_file.c` | System initialization and main application flow |
| SOS handling | `sos.c`, `sos.h` | SOS session, alerts, updates and cancellation |
| GSM communication | `gsm.c`, `gsm.h` | Modem AT commands, SMS, calls and network operations |
| UART | `uart.c`, `uart.h` | Serial communication with the modem |
| External interrupts | `eint.c`, `eint.h` | Switch interrupt handling |
| Keypad | `kpm.c`, `kpm.h` | Matrix keypad scanning |
| LCD | `lcd.c`, `lcd.h` | LCD initialization and display functions |
| Menu and contacts | `menu.c`, `number_menu.c` and headers | PIN flow and contact configuration |
| RTC | `rtc.c`, `rtc_menu.c` and headers | Time/date functions and RTC menu |
| I²C and EEPROM | `i2c.c`, `i2c_eeprom.c`, `eeprom.c` and headers | I²C communication and non-volatile storage |
| Settings | `settings.c`, `settings.h` | Stored configuration and defaults |
| Common support | `delay.c`, `defines.h`, `types.h` | Shared definitions and utility routines |

---

## Repository Structure

```text
Intelligent-Womens-Safety-System/
│
├── C_Files/
│   ├── project_file.c
│   ├── gsm.c
│   ├── sos.c
│   ├── uart.c
│   ├── eint.c
│   ├── i2c.c
│   ├── i2c_eeprom.c
│   ├── eeprom.c
│   ├── lcd.c
│   ├── kpm.c
│   ├── menu.c
│   ├── number_menu.c
│   ├── rtc.c
│   ├── rtc_menu.c
│   ├── settings.c
│   └── delay.c
│
├── Header_Files/
│   └── [Project header files]
│
├── Output_Photos/
│   └── README.md
│
├── Diagrams/
│   └── [Project diagrams, if uploaded]
│
├── GSM project.uvproj
├── Startup.s
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/rithika-maram/Intelligent-Women-s-Safety-System-with-SOS-Network-Based-Location-Alerts-and-Remote-Cancellation.git
```

### 2. Open and check the project

1. Open the Keil project file if it is included in the repository.
2. Confirm that the selected target device is **LPC2148**.
3. Check that all C source files and header files are included in the project.
4. Verify the startup file, memory settings and compiler configuration.
5. Build the project and review any compiler or linker errors.

> **Keil project configuration:** Verify the target device in the supplied project file before building. Do not assume the project is ready to build for LPC2148 until the target and memory settings have been checked.

### 3. Program and test

1. Generate the required output file from a successful Keil build.
2. Program the LPC2148 board using a compatible programming method.
3. Check LCD startup messages and peripheral initialization.
4. Verify modem response and network registration.
5. Configure the contacts and RTC before testing SOS operation.
6. Test remote and local cancellation with controlled test contacts.

---

## Testing Checklist

Record the actual result from the hardware before marking any test as passed.

| Test | What to verify |
|---|---|
| Startup | LCD and peripheral initialization messages |
| GSM modem | Modem responds to AT commands |
| Network | Modem reports network registration when service is available |
| EEPROM | Stored settings can be read back |
| Keypad and menu | PIN entry and menu navigation work |
| RTC | Configured date and time are displayed |
| SOS activation | SOS session starts through the dedicated switch |
| SMS alert | Configured contact receives the alert, where network service permits |
| Location | Available network-based location is included, or unavailability is reported |
| Periodic update | Updates follow the configured interval |
| Remote cancellation | Valid `STOP` command ends the active session |
| Status request | Valid `STATUS` command returns session information |
| Local cancellation | Local cancellation procedure works with valid PIN |

---

## Limitations and Possible Enhancements

### Current limitations

- Cellular-network location is approximate and may be unavailable.
- SMS and voice-call delivery depend on the modem, SIM, service and network.
- The prototype is not a certified emergency-safety product.
- A reset or power interruption may affect an active session.
- The exact modem response and behaviour should be checked with the installed A7670C firmware.

### Possible future enhancements

- Add GNSS positioning if supported by the modem variant and hardware.
- Add persistent SOS event logging and recovery.
- Improve authentication and session-code generation.
- Improve modem handling using a non-blocking state machine.
- Add battery-status monitoring and low-battery alerts.
- Develop a compact enclosure and perform extended field testing.

---

## Project Photos

The [`Output_Photos/`](Output_Photos/) folder contains photographs documenting the LCD messages and system outputs captured during testing.

See the [Output Photos README](Output_Photos/README.md) for the image categories and descriptions.

## Author

**Ritika Maram**  
B.Tech — Electronics and Communication Engineering

---

*This repository is intended for educational and demonstration purposes. Verify the hardware connections, target configuration, power requirements and firmware behaviour on the actual board before testing.*
