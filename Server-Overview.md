Server mode allows you to create and configure virtual Modbus servers for testing, development, and simulation.

## What is Server Mode?

In Server mode, Modbux acts as a **Modbus server/slave** that can:

- Simulate Modbus devices without physical hardware
- Create multiple independent server instances
- Configure registers with various data types
- Generate dynamic data for realistic testing
- Save and load server configurations

## Key Features

### Multiple Unit IDs Per Server

Each server can simulate **up to 248 independent devices** (Unit IDs 0-247) on a single port:

- **Each Unit ID has its own complete register configuration**
  - Independent coils, discrete inputs, input registers, and holding registers
  - Different data types and values per Unit ID
  - Separate generator settings per Unit ID

- **Use cases:**
  - Simulate multi-drop Modbus RTU networks (multiple slaves on one line)
  - Test client applications that need to communicate with multiple devices
  - Create complex test scenarios with different device types on one server

**Example:** On port 502, you could have:

- Unit ID 1: Temperature sensor (10 input registers)
- Unit ID 2: Pressure sensor (5 input registers)
- Unit ID 3: Controller (20 holding registers, 10 coils)
- All accessible through the same IP and port, just different Unit IDs

### Multiple Servers

Run up to 10 independent servers simultaneously, each on a different port. Each server can have its own set of Unit IDs.

## When to Use Server Mode

Use Server mode when you need to:

- **Test client applications** without physical devices
- **Develop Modbus clients** with predictable test data
- **Simulate device behavior** before hardware is available
- **Create training environments** for learning Modbus
- **Debug communication** in a controlled environment

## Supported Server Types

### Modbus TCP Server

- Network-based Modbus server
- Configurable port (default: 502)
- Multiple instances on different ports
- Ideal for Ethernet-based testing

Future support may include Modbus RTU (serial) servers.

## Main Interface Components

### 1. Server Selector

Choose which server instance to configure:

- Up to 10 independent servers
- Each server has its own configuration
- Default main server on port 502

### 2. Server Configuration

Configure server parameters:

- **Port**: Network port (0-65535)
- **Unit ID**: Select which Unit ID to configure (0-247)
  - **Important**: Each Unit ID has completely independent register configurations
  - Switch between Unit IDs to configure different "virtual devices" on the same server
  - The grid shows only registers for the currently selected Unit ID
- **Server Name**: Descriptive name for the server

### 3. Control Buttons

- **Open**: Load a saved configuration
- **Save**: Export current configuration to file
- **Clear**: Reset all server configuration

### 4. Register Tabs

Four collapsible tabs, one for each register type:

- **Coils**: Read/write binary values
- **Discrete Inputs**: Read-only binary values
- **Input Registers**: Read-only 16-bit values
- **Holding Registers**: Read/write 16-bit values

### 5. Register Grids

Display configured registers:

- Address
- Data type
- Current value
- Comment
- Endianness indicator

### 6. Register Actions

- **Add**: Create new registers
- **Edit**: Modify existing registers
- **Delete**: Remove registers
- **Batch Clear**: Remove all registers of a type

## Next Steps

- [Quick Start](Server-Quick-Start)
- [Learn about register configuration](Server-Register-Configuration)
- [Test with Client mode](Client-Overview)
