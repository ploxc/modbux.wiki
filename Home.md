# Getting Started with Modbux

Welcome to Modbux! This guide will help you get up and running quickly.

## Installation

### Download

1. Go to the [latest release](https://github.com/ploxc/modbux/releases/latest)
2. Download the appropriate version for your platform:
   - **Windows**: `modbux-{version}-x64-setup.exe`
   - **macOS**: `modbux-{version}-universal.dmg`

### Install

**Windows:**
- Run the `.exe` installer
- Follow the installation wizard
- Launch Modbux from the Start Menu or desktop shortcut
  - Click "More info" → "Run anyway"

**macOS:**
- Open the `.dmg` file
- Drag Modbux to your Applications folder
- Launch from Applications
  - Right-click the app and select "Open" (or go to System Preferences → Security & Privacy → "Open Anyway")


## First Launch

When you open Modbux, you'll see a split-view interface:

<img width="475" alt="image" src="https://github.com/user-attachments/assets/696b5c96-7c30-46ad-8870-6cd900b8390a" />

- **Left side**: Server mode (simulate Modbus devices)
- **Right side**: Client mode (connect to Modbus devices)
- **Middle**: Split client and server window

You can work with both sides simultaneously or focus on just one.

## Quick Start: Client Mode

### Connecting to a Device

#### 1. Configure Connection

##### TCP

<img width="519" alt="image" src="https://github.com/user-attachments/assets/f96c077b-46dd-409b-960a-5ceb61f76083" />

   - Select connection type: **TCP**
   - Enter the device IP address
   - Set the port (default: 502)
   - Choose the Unit ID
   - Click `CONNECT`

##### RTU

<img width="836" alt="image" src="https://github.com/user-attachments/assets/cd4bcd78-f573-4cba-a17b-c39f3ecbef84" />

   - Select connection type: **RTU**
   - Enter the serial port: [selecting serial ports](#selecting-serial-ports)
   - Set the baudrate, parity, data and stop bits.
   - Choose the Unit ID (Slave ID)
   - Click `CONNECT`

###### Selecting Serial Ports

When you have connected a USB-to-RS485 serial adapter:

**Windows:**
- COM ports are listed as `COM1`, `COM3`, `COM5`, etc.
- Find available ports in Device Manager → Ports (COM & LPT)
- Type in the port it has been given.

**macOS:**

```bash
ls /dev/cu.*
```

- Ports appear as `/dev/cu.usbserial-XXXX`
- Use the `cu.` variant (not `tty.`)
- Example: `/dev/cu.usbserial-0001`
- Type in the full path

#### 2. Read Registers
   - Select the register type (Holding Registers, Input Registers, Coils, Discrete Inputs)
   - Enter the starting address
   - Enter the number of registers to read
   - Click `READ` for a single readout or `POLL` for continous monitoring 

...

to be continued 😆 