# Intelligent Women's Safety System
### One-Touch SOS | GSM Emergency Alerts | Network-Based Location | Remote Cancellation

![Controller](https://img.shields.io/badge/Controller-LPC2148%20ARM7-blue)
![Language](https://img.shields.io/badge/Language-Embedded%20C-orange)
![GSM](https://img.shields.io/badge/Modem-SIMCom%20A7670C-green)
![IDE](https://img.shields.io/badge/IDE-Keil%20µVision%204-purple)
![Project](https://img.shields.io/badge/Project-Embedded%20Systems-lightgrey)

An embedded emergency-alert prototype developed using the **NXP LPC2148 ARM7 microcontroller** and **Embedded C**. The system provides one-touch SOS activation, GSM-based SMS and voice-call alerts, cellular-network-based location information, periodic updates, an LCD menu, RTC-based timestamps and remote SOS cancellation through SMS commands.

> **Safety notice:** This is an educational prototype, not a certified personal-safety or emergency-response device. Cellular location can be approximate or unavailable, and SMS/call delivery depends on network coverage, SIM service, modem operation and power. Do not rely on this prototype as the only means of obtaining emergency assistance.

---

## Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Hardware and Software](#hardware-and-software)
- [Pin Mapping](#pin-mapping)
- [Circuit Connections](#circuit-connections)
- [Getting Started](#getting-started)
- [Firmware Architecture](#firmware-architecture)
- [Operating Workflow](#operating-workflow)
- [Menu and Keypad](#menu-and-keypad)
- [SMS Commands and Modem Operation](#sms-commands-and-modem-operation)
- [EEPROM Storage](#eeprom-storage)
- [Test Checklist](#test-checklist)
- [Troubleshooting](#troubleshooting)
- [Project Structure](#project-structure)
- [Technical Specifications](#technical-specifications)
- [Limitations and Future Work](#limitations-and-future-work)
- [Project Photos](#project-photos)
- [Author](#author)

---

## Project Overview

The Intelligent Women's Safety System is designed to provide a user-operated emergency alert mechanism. When the SOS switch is activated, the LPC2148 firmware starts an SOS session and uses the SIMCom A7670C modem to communicate with configured emergency contacts.

The system can send an SMS alert, initiate a voice call and request location information through the cellular network. The LCD and keypad provide a local user interface, while the RTC and external EEPROM support time information and stored configuration.

## Features

- **One-touch SOS activation:** Starts an emergency alert session through the dedicated SOS switch.
- **Emergency SMS alerts:** Sends an alert to configured emergency contacts using the GSM modem.
- **Voice-call alerts:** Initiates calls to configured contacts.
- **Cellular-network-based location:** Requests approximate location information using the modem's network-location capability. This is not GPS positioning.
- **Periodic status/location updates:** Sends updates while an SOS session remains active, according to the configured interval.
- **Remote cancellation:** Supports a `STOP` SMS command containing the active session code.
- **Remote status request:** Supports a `STATUS` SMS command containing the active session code.
- **Local cancellation:** Provides a local cancellation flow with PIN authentication.
- **LCD and keypad interface:** Supports status display, PIN entry and menu navigation.
- **RTC-based timestamps:** Uses date and time information in system operation and alerts.
- **EEPROM-backed settings:** Retains configured information in external non-volatile memory.


### System Architecture

The following diagram shows the functional relationship between the controller, input devices, peripherals and cellular network.

```mermaid
flowchart TB
    P["Power Supply"] --> MCU

    subgraph INPUT["Input and User Interface"]
        KP["4×4 Matrix Keypad"]
        SOS["SOS Switch"]
        MENU["Menu Switch"]
    end

    subgraph CONTROL["Main Controller"]
        MCU["LPC2148 ARM7<br/>Embedded C Firmware"]
    end

    subgraph PERIPHERALS["Connected Peripherals"]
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
    NET <--> CONTACTS["Configured Emergency Contacts"]
```

### Main Hardware Blocks

| Component | Function |
|---|---|
| LPC2148 ARM7 | Main controller; executes the application and coordinates peripherals. |
| 4×4 matrix keypad | User input for PIN entry and menu navigation. |
| SOS switch | Dedicated input to start an SOS session. |
| Menu switch | Input to access the menu/configuration functions. |
| 16×2 LCD | Displays startup information, menu options and system status. |
| SIMCom A7670C | GSM communication for SMS, voice calls and cellular-network location requests. |
| RTC module | Provides date and time information. |
| AT24C256 EEPROM | Non-volatile storage for configured data and settings. |
---

## Hardware and Software

### Hardware Requirements

| Hardware | Purpose |
|---|---|
| LPC2148 ARM7 development board | Main processing unit |
| SIMCom A7670C GSM modem | Cellular communication |
| SIM card and suitable antenna | Cellular network access |
| 16×2 LCD | User display |
| 4×4 matrix keypad | User input |
| SOS and menu switches | Dedicated control inputs |
| RTC module | Date and time |
| AT24C256 EEPROM | Non-volatile data storage |
| Regulated power supplies | Stable power for the controller and peripherals |
| Connecting wires/interface hardware | Peripheral interfacing |

### Software and Development Tools

| Tool | Use |
|---|---|
| Keil µVision 4 | Embedded C development and project build |
| Embedded C | Firmware implementation |
| Flash Magic | Programming supported LPC microcontrollers |
| Serial terminal | Observing modem AT-command communication |

---

## Pin Mapping

The pin mapping must match the **actual LPC2148 board wiring and the firmware configuration**. The table below identifies the interfaces used by the project; exact GPIO pin assignments should be entered only after checking the circuit connections and source-code definitions.

| Peripheral / Signal | LPC2148 interface | Pin assignment |
|---|---|---|
| GSM modem transmit/receive | UART0 | Verify from board wiring and UART configuration |
| EEPROM data/clock | I²C | Verify from board wiring and I²C configuration |
| 4×4 matrix keypad | GPIO | Verify row and column assignments |
| SOS switch | External interrupt / GPIO | Verify interrupt input pin |
| Menu switch | External interrupt / GPIO | Verify interrupt input pin |
| LCD data and control | GPIO | Verify data, RS, RW and EN assignments |
| RTC | RTC interface / configured bus | Verify the actual RTC module interface |

> **Important:** Do not use an unverified pinout copied from another project's README or diagram. Confirm each signal against your LPC2148 wiring, `defines.h`, peripheral driver files and the actual board before publishing exact pin numbers.

---

## Circuit Connections

The system is organized around the LPC2148 controller. The keypad and switches provide user input, while the LCD, GSM modem, RTC and EEPROM are connected as peripherals.

### Functional connection summary

| From | To | Interface / purpose |
|---|---|---|
| 4×4 keypad | LPC2148 | GPIO-based row/column scanning |
| SOS switch | LPC2148 | SOS trigger input |
| Menu switch | LPC2148 | Menu/control input |
| LPC2148 | 16×2 LCD | Display data and control signals |
| LPC2148 UART0 | SIMCom A7670C | Serial AT-command communication |
| LPC2148 I²C | AT24C256 EEPROM | Reading and writing stored settings |
| LPC2148 / configured RTC interface | RTC module | Date and time access |
| GSM modem antenna | Cellular network | Cellular connectivity |

### Connection precautions

- Verify the modem carrier board's supply-voltage requirements; do not power the modem directly from an unsuitable controller pin.
- Check UART voltage-level compatibility before connecting TX and RX.
- Connect grounds appropriately between interfaced modules.
- Verify the EEPROM supply voltage and I²C pull-up arrangement.
- Confirm LCD pin mapping and contrast wiring against the actual LCD module.
- Use the actual circuit/wiring reference when assembling the hardware.

*This section describes functional connections, not a complete electrical schematic. Add a verified pin-to-pin wiring table or circuit drawing when available.*

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/rithika-maram/Intelligent-Women-s-Safety-System-with-SOS-Network-Based-Location-Alerts-and-Remote-Cancellation.git
```

### 2. Open the project in Keil

1. Open the Keil project file if it is included in the repository.
2. Confirm that the selected target device is **LPC2148**.
3. Check that all required C source files and header files are included.
4. Verify the startup file, memory settings, compiler and linker configuration.
5. Build the project and review compiler/linker messages.

> **Project-file note:** The previously reviewed `GSM project.uvproj` identified LPC2129, while the actual hardware used for this project is LPC2148. Do not assume that project file is correctly configured for LPC2148. Verify and correct the target/device and memory settings before relying on a fresh build. If the project file is not included in the repository, create or configure a matching LPC2148 Keil project locally.

### 3. Program and test the controller

1. Build the firmware successfully in Keil.
2. Program the LPC2148 using a compatible programming method.
3. Power the board and observe the LCD startup messages.
4. Verify the GSM modem responds to AT commands and registers on the network.
5. Configure the required contact details and RTC information.
6. Test SOS operation using controlled test contacts.
7. Verify remote and local cancellation.

---

## Firmware Architecture

The firmware is divided into modules so that peripheral drivers and application-level functions are easier to maintain.

```mermaid
flowchart TB
    APP["Main Application<br/>project_file.c"]
    APP --> SOS["SOS Application<br/>sos.c"]
    APP --> MENU["Menu and Settings<br/>menu.c / settings.c"]
    APP --> GSM["GSM Driver<br/>gsm.c"]
    APP --> LCD["LCD Driver<br/>lcd.c"]
    APP --> KEYPAD["Keypad Driver<br/>kpm.c"]
    APP --> RTC["RTC Functions<br/>rtc.c"]
    APP --> EEPROM["EEPROM and I²C<br/>eeprom.c / i2c_eeprom.c"]
    GSM --> UART["UART Driver<br/>uart.c"]
    MENU --> KEYPAD
    MENU --> LCD
    SOS --> GSM
    SOS --> RTC
    SOS --> EEPROM
```

### Firmware Module Summary

| Module | Source files | Responsibility |
|---|---|---|
| Main application | `project_file.c` | Main application flow and initialization |
| SOS handling | `sos.c`, `sos.h` | SOS session, alert, update and cancellation logic |
| GSM communication | `gsm.c`, `gsm.h` | Modem AT commands, SMS, calls and network operations |
| UART | `uart.c`, `uart.h` | Serial communication |
| External interrupts | `eint.c`, `eint.h` | External interrupt handling |
| Keypad | `kpm.c`, `kpm.h` | Matrix keypad scanning |
| LCD | `lcd.c`, `lcd.h` | LCD initialization and display |
| Menu and contacts | `menu.c`, `number_menu.c` and related headers | Menu navigation and contact-related functions |
| RTC | `rtc.c`, `rtc_menu.c` and related headers | RTC functions and menu |
| I²C and EEPROM | `i2c.c`, `i2c_eeprom.c`, `eeprom.c` and related headers | I²C communication and EEPROM access |
| Settings | `settings.c`, `settings.h` | Configuration and settings |
| Common support | `delay.c`, `defines.h`, `types.h` | Shared definitions and utility functions |

---

## Operating Workflow

The following flowchart summarizes the normal operation and SOS handling sequence.

```mermaid
flowchart TD
    A([Power ON]) --> B["Initialize LPC2148 and peripherals"]
    B --> C["Read stored configuration"]
    C --> D["Initialize GSM modem and check network"]
    D --> E["Display system status on LCD"]
    E --> F{"User input?"}

    F -->|"Menu switch"| G["Enter menu / PIN flow"]
    G --> H{"PIN accepted?"}
    H -->|"No"| F
    H -->|"Yes"| I["Configure available settings"]
    I --> J["Save settings"]
    J --> F

    F -->|"SOS switch"| K["Start SOS session"]
    K --> L["Generate / identify session code"]
    L --> M["Request cellular-network location"]
    M --> N["Send emergency SMS"]
    N --> O["Initiate configured call operation"]
    O --> P["Continue periodic updates"]
    P --> Q{"Incoming command or local cancel?"}
    Q -->|"STATUS + valid code"| R["Send session status"]
    R --> P
    Q -->|"STOP + valid code"| S["Stop SOS session"]
    Q -->|"Local cancel + valid PIN"| S
    Q -->|"No valid cancellation"| P
    S --> F
```

### SOS Alert Sequence

1. The user activates the SOS switch.
2. The firmware starts an SOS session.
3. A session code is associated with the active session.
4. The modem is used to request network-based location information.
5. An SOS SMS is sent to the configured contact or contacts.
6. The configured call operation is initiated.
7. Periodic updates are sent while the session remains active.
8. A valid remote `STOP` command or the local cancellation procedure ends the session.

---

## Menu and Keypad

The LCD and 4×4 matrix keypad provide the local user interface.

The keypad is used for PIN entry and menu navigation. The menu functions include access to the available configuration options, such as emergency contacts, RTC settings and message/update interval.

The menu switch is used to enter the menu flow. Access to protected configuration/cancellation operations requires the configured PIN.

| User interface element | Purpose |
|---|---|
| 4×4 matrix keypad | PIN entry and menu selection |
| LCD | Menu prompts, status and operation messages |
| Menu switch | Access to menu/control operation |
| SOS switch | Start an SOS session |

*The exact key-to-function mapping and switch hold durations should be documented from the final firmware and actual hardware test. They are intentionally not guessed here.*

---

## SMS Commands and Modem Operation

The GSM modem is controlled by the firmware using AT commands over UART0.

### SMS Commands

The active SOS session code is used to associate remote commands with the correct session.

| Command | Purpose |
|---|---|
| `STOP <session_code>` | Requests cancellation of the active SOS session. |
| `STATUS <session_code>` | Requests the status of the active SOS session. |

The firmware checks the received command and session code before processing a remote request. Use the exact command format expected by the firmware, including spaces and session-code formatting.

### Modem Operations

The firmware's GSM module handles operations such as:

- Modem initialization and AT-command communication.
- SMS text-mode configuration.
- Network registration checks.
- Sending SMS messages.
- Initiating voice calls.
- Receiving and processing incoming SMS notifications.
- Requesting cellular-network location information where supported.

The firmware uses the modem's `AT+CLBS` location request path. This is a cellular-network-based location method and should not be described as GPS.

### Illustrative SOS Message

```text
SOS ALERT! HELP NEEDED.
ID: <session_code>
TIME: <date and time>
LOC: <map link or LOCATION UNAVAILABLE>
REPLY STOP <session_code> TO STOP.
```

This is an illustrative format. The exact text and fields depend on the message formatting implemented in the firmware.

---

## EEPROM Storage

The project uses an external **AT24C256 EEPROM** for non-volatile storage. Non-volatile memory retains stored data when the system is powered off, subject to correct hardware operation and firmware handling.

The firmware includes EEPROM-related modules for communicating with the device and handling stored configuration.

| Stored information | Purpose |
|---|---|
| Configured contact information | Retains emergency-contact configuration |
| System settings | Retains supported user configuration |

> **Storage-map note:** Exact EEPROM addresses, byte offsets, data formats and memory allocation have not been included here because they must be verified against the current EEPROM driver and settings code. Do not assume a memory layout from another project's documentation. Never publish real phone numbers, PINs or personal data in the repository.

---

## Test Checklist

Record the actual result from the hardware. Mark a test as passed only after it has been performed.

| Test | Expected Result |
|---|---|
| System startup | The controller and connected peripherals initialize, and startup information is displayed on the LCD. |
| LCD operation | The LCD displays system status, prompts and menu information clearly. |
| Keypad operation | Keypad inputs are detected correctly during PIN entry and menu navigation. |
| Menu access | The menu switch opens the menu interface. |
| PIN validation | Valid PIN entry grants access to protected functions, while an invalid PIN is rejected. |
| RTC operation | The RTC date and time are read and displayed correctly. |
| EEPROM operation | Configured settings are written to and retrieved from external EEPROM. |
| GSM modem initialization | The modem responds to AT commands and completes the initialization sequence. |
| Network registration | The modem checks and reports cellular network registration status. |
| SOS activation | Activating the SOS switch starts an SOS session. |
| Emergency SMS | An SOS alert containing the available session, timestamp and location information is sent to the configured contact. |
| Voice-call alert | The system initiates a call to the configured emergency contact. |
| Location request | The modem returns network-based location information when available; otherwise, the system handles the unavailable-location response. |
| Periodic updates | SOS status/location updates are sent according to the configured update interval while the session is active. |
| Remote status request | A valid `STATUS <session_code>` SMS requests and receives the current SOS session status. |
| Remote cancellation | A valid `STOP <session_code>` SMS cancels the active SOS session. |
| Local cancellation | The local cancellation procedure ends the active SOS session after the required PIN authentication. |

---

## Troubleshooting

| Problem | Possible causes | Checks |
|---|---|---|
| LCD is blank | Power, contrast, wiring or initialization issue | Check LCD supply, contrast and interface wiring |
| Keypad input is incorrect | Row/column wiring or scan configuration mismatch | Check keypad connections and GPIO configuration |
| GSM modem does not respond | Supply issue, UART wiring or baud-rate mismatch | Check modem supply, common ground, TX/RX and UART settings |
| Network is not registered | SIM, antenna, coverage or network-service issue | Check SIM activation, antenna and network availability |
| SMS is not delivered | Network issue, invalid contact or modem/SMS configuration | Check destination number, SMS mode and modem response |
| Location is unavailable | Network-location service or coverage limitation | Check network registration and modem response; report unavailable location honestly |
| EEPROM data is not retained | I²C wiring, address or write/read handling issue | Check SDA/SCL, pull-ups, device address and driver return status |
| RTC time is incorrect | RTC setup or backup-power issue | Set the time and verify RTC power and communication |
| Build errors in Keil | Target or project configuration mismatch, missing files or include paths | Verify LPC2148 target, project file list, compiler settings and include paths |

---

## Project Structure

The repository is organized into source files, header files, output photographs and project documentation.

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
│   └── Project header files
│
├── Output_Photos/
│   └── README.md
│
├── Diagrams/
│   └── Project diagrams, if uploaded
│
├── Startup.s
├── GSM project.uvproj  (include only after target configuration is verified)
└── README.md
```

---

## Technical Specifications

| Parameter | Project detail |
|---|---|
| Microcontroller | NXP LPC2148 |
| Core | ARM7 |
| Firmware language | Embedded C |
| GSM modem | SIMCom A7670C |
| GSM control interface | UART0 |
| External EEPROM | AT24C256 |
| EEPROM interface | I²C |
| Display | 16×2 LCD |
| User input | 4×4 matrix keypad and switches |
| Timekeeping | RTC module |
| Location source | Cellular-network-based location request |
| Development environment | Keil µVision 4 |

**Configuration values to verify before adding exact numbers:** CPU/peripheral clock frequency, UART baud rate used in normal operation, I²C clock rate, RTC interface details, keypad GPIO mapping, LCD pin mapping, SOS/menu interrupt pins, update interval range and exact session-code format. These values should come from the final firmware, project configuration and hardware setup.

---

## Limitations and Future Work

### Current Limitations

- Cellular-network location is approximate and may not be available in all areas.
- SMS and voice-call delivery depend on cellular coverage, SIM service, modem state and power.
- A modem/network failure can delay or prevent alert delivery.
- The system is an educational prototype and is not certified for emergency use.
- The Keil project target configuration must be verified for LPC2148 before another developer can rely on a fresh build.

### Future Enhancements

- Add GNSS positioning if supported by the selected modem variant and hardware.
- Add battery-level monitoring and low-battery alerts.
- Improve persistent event logging and recovery after power interruption.
- Strengthen remote-command authentication and session handling.
- Improve modem communication using a robust non-blocking state machine.
- Develop a compact enclosure and conduct extended tests under different network conditions.

---

## Project Photos

The [`Output_Photos/`](Output_Photos/) folder contains photographs of the LCD messages and system outputs captured during project testing.

Refer to the [Output Photos README](Output_Photos/README.md) for the categorized photographs and their descriptions.

---

## Author

**Ritika Maram**  
B.Tech — Electronics and Communication Engineering

---

*This repository is intended for educational and demonstration purposes. Verify the circuit, pin assignments, power requirements, Keil target configuration and firmware behaviour on the actual hardware before testing.*
