1. **Add registers** - Select a register type tab and click Add Register to configure addresses, data types, and values
2. **Choose value type** - Set static (fixed) values or generators (dynamic random values with min/max/interval)
3. **Configure Unit IDs** - Use the Unit ID dropdown to configure different virtual devices (0-247) on the same server
4. **Test** - Use Split mode to connect Modbux's built-in client to `127.0.0.1` and verify your configuration
5. **Save** - Export your complete server configuration (all Unit IDs) to JSON

Servers start automatically - no manual start button needed. See [Server Register Configuration](Server-Register-Configuration) and [Server Simulation](Server-Simulation) for detailed guides.

## Multiple Servers and Ports

You can run up to 10 independent servers simultaneously, each on a different port. Each server requires a unique port (default is 502). Modbux automatically validates port availability by checking both other Modbux servers and system applications. While each server supports 248 Unit IDs, you might want multiple servers to simulate devices on separate networks (e.g., port 502 for production, port 5020 for testing).

## Unit ID Support

### Overview

Each server supports **up to 248 independent Unit IDs** (0-247), where:

- **Each Unit ID is like a completely separate virtual device**
- Each has its own independent registers (coils, inputs, holding registers)
- All Unit IDs share the same IP address and port
- Only the Unit ID in the Modbus request determines which "device" responds

This mirrors real-world Modbus RTU multi-drop networks where multiple devices share the same serial line.

### How It Works

**Step-by-step:**

1. Select **Unit ID 1** from the dropdown
2. Add registers (e.g., 10 temperature sensors as Input Registers 0-9)
3. Select **Unit ID 2** from the dropdown
   - The grid is now empty - Unit ID 2 has no registers yet
4. Add different registers (e.g., 5 pressure sensors as Input Registers 0-4)
5. Select **Unit ID 3** from the dropdown
   - Again empty - configure this Unit ID independently

**When a client connects:**

- Client reads Unit ID 1, address 0 → Gets temperature sensor 0
- Client reads Unit ID 2, address 0 → Gets pressure sensor 0
- Same address, different Unit ID = different data

**Important:** When you save the server configuration, **all Unit IDs** (0-247) are saved together in one file.

### Practical Example

**Server on port 502:**

| Unit ID | Configuration          | Registers                                          |
| ------- | ---------------------- | -------------------------------------------------- |
| 1       | Temperature controller | HR 0-10: Setpoints, IR 0-10: Current temps         |
| 2       | Humidity sensor        | IR 0-5: Humidity readings                          |
| 3       | HVAC controller        | HR 0-20: Control outputs, Coils 0-15: Relay states |
| 10      | Power meter            | IR 0-50: Voltage, current, power readings          |

All accessible via `127.0.0.1:502`, differentiated only by Unit ID.

### Common Use Cases

**Simulating multi-device systems:** You can simulate an entire building automation system on a single port, where each floor or zone has its own Unit ID. This allows testing complex scenarios without needing multiple physical servers or ports.

**Testing client applications:** Verify that your Modbus client correctly handles Unit IDs by setting up multiple virtual devices with different configurations. This is especially useful for testing Unit ID discovery or scanning features.

**Replicating RTU networks over TCP:** Modbus RTU networks use multi-drop serial connections where multiple devices share one line, differentiated by Unit ID. Server mode replicates this behavior over TCP, making it ideal for testing gateway devices or TCP-to-RTU converters.

## Server Behavior

Servers start automatically when you configure them and remain running without manual control. There's no start/stop button because servers are always active and ready to accept connections. When you modify register values or add new registers, changes apply immediately and connected clients see updates in real-time without needing to restart. Modbux prevents invalid configurations and detects port conflicts automatically, displaying clear error messages when issues occur.

## Testing Your Server

### With Modbux Client (Split Mode)

The easiest way to test is using Modbux's built-in client. Click the **Split** button on the home screen to open server mode in a new window while the main window becomes a client. Configure your server in the server window, then connect the client to `127.0.0.1` using the same port number. You can now read from and write to your virtual server to verify it's working correctly.

### With External Clients

You can test with any Modbus TCP client tool including PLCs, SCADA systems, or other Modbus software on your network. External clients must connect to your **PC's network IP address** (not localhost), using the configured port number. For example, if your PC's IP is `192.168.1.100` and the server runs on port 502, external clients connect to `192.168.1.100:502`. Use `127.0.0.1` only for clients running on the same PC as the server.

## Configuration Files

Server configurations are saved as JSON files that are human-readable and can be manually edited if needed. Each file contains the complete server setup including the server name, port configuration, and all 248 Unit IDs with their respective registers, data types, values, generator settings, and comments. You can export these files to share test scenarios with team members, keep backups of different device simulations, or store them in version control for team collaboration.

## Next Steps

- [Learn about register configuration](Server-Register-Configuration)
- [Explore simulation features](Server-Simulation)
- [Test with Client mode](Client-Overview)
