# Intelligent Women's Safety System

### One-Touch SOS • Network-Based Location Alerts • Remote Cancellation

![Microcontroller](https://img.shields.io/badge/Microcontroller-NXP%20LPC2148-blue)
![Modem](https://img.shields.io/badge/Modem-SIMCom%20A7670C-orange)
![Language](https://img.shields.io/badge/Language-Embedded%20C-informational)
![IDE](https://img.shields.io/badge/IDE-Keil%20%C2%B5Vision%204-green)
![Project](https://img.shields.io/badge/Project-Educational%20Prototype-brightgreen)

An embedded emergency-alert prototype developed using the **NXP LPC2148 ARM7 microcontroller** and a **SIMCom A7670C modem**. The system provides a dedicated hardware SOS trigger, sends alert messages to configured contacts, includes date/time information, attempts to obtain a location through the cellular network, and supports remote or local cancellation of an active SOS session.

> **Safety note:** This is an educational prototype, not a certified personal-safety or life-safety product. Cellular location may be approximate or unavailable, and SMS messages or calls may fail. Do not rely on this prototype as the sole means of emergency assistance.

---

## Contents

- [Project Overview](#project-overview)
- [Main Features](#main-features)
- [Hardware and Software Requirements](#hardware-and-software-requirements)
- [How the System Works](#how-the-system-works)
- [SOS and SMS Commands](#sos-and-sms-commands)
- [Firmware Modules](#firmware-modules)
- [Project Structure](#project-structure)
- [Development Environment](#development-environment)
- [Hardware Connections](#hardware-connections)
- [How to Build and Run](#how-to-build-and-run)
- [Testing](#testing)
- [Limitations and Future Enhancements](#limitations-and-future-enhancements)
- [Project Photos](#project-photos)
- [Author](#author)

## Project Overview

The purpose of this project is to provide a simple hardware-based way to initiate an emergency alert without depending on a smartphone application.

The LPC2148 acts as the main controller and coordinates the user interface and communication modules. When the SOS switch is activated, the firmware starts an SOS session, communicates with the GSM modem using AT commands, and sends alert information to the configured contact number(s). The alert message can include the current RTC date and time and a network-derived location link when the modem returns usable location information.

The project also includes a menu for configuring system settings and mechanisms to stop or check an active SOS session.

## Main Features

- **Hardware SOS activation:** A dedicated switch is used to initiate an SOS session after the required press-and-hold validation.
- **SMS alerts:** The modem sends an emergency alert to the configured contact number(s).
- **Network-based location request:** The firmware requests location information from the modem using the `AT+CLBS=1` command. This is cellular-network-based positioning, not a dedicated GPS receiver.
- **Date and time information:** The RTC information is included in alert/update messages where available.
- **Voice-call functionality:** The firmware includes modem call functionality for contacting a configured number.
- **Periodic alert updates:** The SOS module supports sending follow-up alert messages according to the configured update interval.
- **Remote cancellation:** A valid `STOP` SMS command containing the active session code can be used to stop an SOS session.
- **Remote status request:** A valid `STATUS` command can request information about the active session.
- **Local cancellation:** The system provides a local cancellation procedure using the SOS switch and PIN authentication.
- **PIN-protected settings:** The menu supports protected access to configuration options.
- **LCD and keypad interface:** The LCD provides system/menu feedback, while the keypad is used for entering PIN and configuration values.
- **EEPROM-based settings:** The firmware includes EEPROM routines for retaining configured values.

## Hardware and Software Requirements

### Hardware

The project uses the following hardware modules. Confirm the exact board/module variants and wiring against the hardware used for your demonstration.

| Component | Purpose |
|---|---|
| NXP LPC2148 development board | Main ARM7 microcontroller |
| SIMCom A7670C modem module | SMS, voice-call and cellular-network communication |
| LCD module | Displays system status, time and menu information |
| 4×4 matrix keypad | PIN entry and menu configuration |
| Push-button switches | SOS activation and menu/local-control input |
| RTC module/interface | Provides date and time information |
| I²C EEPROM | Stores configured system information |
| SIM card and modem antenna | Cellular network access |
| Regulated power supplies | Powers the controller and modem as required |
| Connecting wires and supporting components | Hardware interfacing |

**Power and interface caution:** Use the correct supply voltage and current capability for the exact modem carrier board. Ensure a common ground between interfaced modules and verify UART voltage-level compatibility before connecting the modem to the controller.

### Software and Development Tools

- **Keil µVision 4** — firmware development environment used for the project.
- **Embedded C** — firmware implementation.
- **Flash Magic** — may be used for programming an LPC2148 board, depending on the board/programming setup.
- **Serial terminal** — useful for observing and testing modem AT-command communication.

## How the System Works

### 1. System initialization

When the board is powered on, the firmware initializes the required peripherals and software modules, including the display, keypad, communication interfaces, RTC-related functions and settings storage. The GSM modem initialization routine communicates with the modem and checks its response.

### 2. Standby and configuration

In standby, the display provides system information. The user can access the configuration menu through the menu switch and enter the required PIN. The menu provides options for configuring the stored contact information and other supported settings, including RTC and message-update settings.

### 3. SOS activation

When the SOS switch is held for the required duration, the firmware validates the press and starts an SOS session. The SOS module prepares the alert information and requests network-based location information from the modem.

### 4. Alert transmission

The modem is controlled through AT commands over UART. The firmware attempts to send an SMS alert to the configured contact number(s). The message can contain the session identifier, RTC date/time and a location link when a usable location response is available. If location information is unavailable, the firmware can report that location is unavailable. The firmware also includes voice-call functionality.

### 5. Active session and cancellation

While an SOS session is active, the firmware handles supported incoming SMS commands and periodic updates. The session can be stopped remotely using the valid `STOP` command with the session code, or locally through the switch-and-PIN cancellation procedure. A valid `STATUS` command can be used to request session information.

## SOS and SMS Commands

The firmware supports session-related SMS commands. Use the exact active session code included in the alert message.

| SMS command | Purpose |
|---|---|
| `STOP <session_code>` | Requests cancellation of the active SOS session |
| `STATUS <session_code>` | Requests the current SOS session status |

Commands are subject to the sender/session validation implemented in the firmware. An incorrect command should not be treated as a successful cancellation.

### Illustrative alert format

The following is an example format for understanding the message fields. The actual message text is generated by the firmware.

```text
SOS ALERT
ID: <session_code>
TIME: <time and date>
LOCATION: <location link or unavailable message>
REPLY STOP <session_code> TO STOP
```

Do not publish real phone numbers, PINs or active session codes in repository screenshots or documentation.

## Firmware Modules

The firmware is divided into separate C source and header files to keep the peripheral drivers and application functions organized.

| Module / Files | Responsibility |
|---|---|
| `project_file.c` | Main application entry point and overall program flow |
| `sos.c`, `sos.h` | SOS session handling, alert/update flow and cancellation logic |
| `gsm.c`, `gsm.h` | GSM modem AT-command handling, SMS, calls, network checks and location request |
| `uart.c`, `uart.h`, `uart_defines.h` | UART communication used by the modem interface |
| `eint.c`, `eint.h` | External interrupt handling |
| `lcd.c`, `lcd.h` | LCD display functions |
| `kpm.c`, `kpm.h` | Matrix keypad handling |
| `menu.c`, `menu.h` | Main configuration menu and PIN-related flow |
| `number_menu.c`, `number_menu.h` | Contact-number menu functions |
| `rtc.c`, `rtc.h` | RTC-related functions |
| `rtc_menu.c`, `rtc_menu.h` | RTC configuration menu |
| `settings.c`, `settings.h` | System settings and defaults |
| `i2c.c`, `i2c.h`, `i2c_defines.h` | I²C communication routines |
| `i2c_eeprom.c`, `i2c_eeprom.h`, `eeprom.c`, `eeprom.h` | EEPROM access and storage routines |
| `delay.c`, `delay.h` | Delay routines |
| `display_memu.c`, `display_memu.h` | Display/menu support functions |
| `defines.h`, `types.h` | Common definitions and data types |
| `Startup.s` | Startup assembly source |

## Project Structure

The repository is organized into source files, header files, the Keil project files and project photographs.

```text
Intelligent-Womens-Safety-System/
│
├── C_Files/
│   ├── project_file.c
│   ├── delay.c
│   ├── display_memu.c
│   ├── eeprom.c
│   ├── eint.c
│   ├── gsm.c
│   ├── i2c.c
│   ├── i2c_eeprom.c
│   ├── kpm.c
│   ├── lcd.c
│   ├── menu.c
│   ├── number_menu.c
│   ├── rtc.c
│   ├── rtc_menu.c
│   ├── settings.c
│   ├── sos.c
│   └── uart.c
│
├── Header_Files/
│   ├── defines.h
│   ├── delay.h
│   ├── display_memu.h
│   ├── eeprom.h
│   ├── eint.h
│   ├── gsm.h
│   ├── i2c.h
│   ├── i2c_defines.h
│   ├── i2c_eeprom.h
│   ├── kpm.h
│   ├── lcd.h
│   ├── menu.h
│   ├── number_menu.h
│   ├── rtc.h
│   ├── rtc_menu.h
│   ├── settings.h
│   ├── sos.h
│   ├── types.h
│   ├── uart.h
│   └── uart_defines.h
│
├── Output_Photos/
│   └── (hardware and project output photographs)
│
├── GSM project.uvproj
├── GSM project.uvopt
├── Startup.s
└── README.md
```

## Development Environment

- **Controller used for the project:** NXP LPC2148.
- **IDE used:** Keil µVision 4.
- **Programming language:** Embedded C.
- **Modem:** SIMCom A7670C.

### Important Keil project configuration note

The supplied `GSM project.uvproj` file currently identifies the target device as **LPC2129**, while the hardware used for the project is the **LPC2148**. The project configuration therefore needs to be checked and corrected to match the actual LPC2148 target before relying on the uploaded project file for a fresh build.

The source files are provided in this repository, but do not assume that the current Keil project file is ready to build without this target-configuration check. The fact that the firmware was previously compiled and tested on the LPC2148 hardware should be distinguished from the target setting currently present in the supplied project file.

## Hardware Connections

The exact connection diagram and pin-to-pin wiring should be documented from the final hardware setup. They will be added here after the hardware connection photographs are included.

Before powering the system, verify:
- LPC2148 supply and ground connections.
- UART TX/RX cross-connections between the controller and modem.
- Common ground between the controller and modem.
- Correct modem supply voltage and current capability.
- I²C SDA/SCL connections and required pull-ups.
- LCD, keypad, RTC and switch connections against the actual circuit.

## How to Build and Run

1. Download or clone this repository.
2. Open the Keil project in Keil µVision 4.
3. Check the target-device setting. The supplied project file currently identifies LPC2129; verify/correct it for LPC2148 before building.
4. Check that all source files are included and that the header-file include paths are correct.
5. Review the project settings and build the firmware.
6. Program the LPC2148 using the appropriate board programming method.
7. Connect the modem, SIM, antenna, display, keypad, RTC and other peripherals as per the actual hardware connections.
8. Configure the contact number(s), RTC and supported settings through the device menu.
9. Test the SOS, SMS, call, status and cancellation functions in a controlled environment.

**Before publishing:** Remove or replace any personal phone number, PIN, password or other private value in the source code. Use placeholder values in the public repository and configure real values locally on the device.

## Testing

The following are suggested checks for documenting a demonstration. Mark a test as passed only after confirming it on the actual hardware.

| Test | What to verify |
|---|---|
| Power-on initialization | LCD and peripheral initialization messages appear as expected |
| Modem communication | Modem responds to the firmware's AT-command initialization |
| Menu access | Menu switch and PIN-entry flow work |
| Contact configuration | Contact details can be entered and retained as intended |
| RTC configuration | Date/time can be set and displayed |
| SOS activation | Required switch-hold action starts an SOS session |
| SMS alert | Configured contact receives the alert, if network and service are available |
| Location response | Location link is included when the modem returns usable location data |
| Periodic update | Follow-up alert is attempted at the configured interval |
| Remote status | Valid `STATUS <session_code>` command is handled |
| Remote cancellation | Valid `STOP <session_code>` command stops the session |
| Local cancellation | Local switch-and-PIN cancellation procedure works |

## Limitations and Future Enhancements

### Limitations

- Cellular-network location is approximate and depends on modem/network availability.
- Location information may not be returned in some network conditions.
- SMS and voice-call delivery depend on SIM service, network coverage and modem operation.
- The prototype is not a certified emergency-response device.
- The supplied Keil project configuration needs to be reconciled with the LPC2148 hardware target before it can be treated as a ready-to-build project.

### Future Enhancements

- Add and document a verified hardware connection diagram.
- Improve handling of modem/network errors and retry conditions.
- Add event logging for SOS activation and cancellation.
- Improve the robustness of PIN and session-code handling.
- Add battery-status monitoring and low-battery alerts.
- Develop a compact enclosure suitable for practical use.
- Perform additional testing under different network conditions.

## Project Photos

The `Output_Photos/` folder contains photographs documenting the hardware setup, system initialization, LCD menu operations, RTC display and SOS alert functionality.

Refer to the [Output Photos README](Output_Photos/README.md) to view the organized photographs and their descriptions.

## Author

**Ritika Maram**  
B.Tech – Electronics and Communication Engineering

---

*This repository is intended for educational and demonstration purposes. Verify the circuit, target configuration and firmware behavior on the actual hardware before testing.*
