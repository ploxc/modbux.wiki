This guide covers how to configure servers, registers, and manage your server setup in Server mode.

## Configuring Registers

### Adding Numeric Registers

To add an Input or Holding Register, select the appropriate register type tab and click the **Add** button. You'll need to configure several parameters:

**Address:** Choose an address between 0 and 65535. The address must not conflict with existing registers. Multi-register data types (32-bit and 64-bit) automatically allocate consecutive addresses, so a double at address 100 will occupy addresses 100-103.

**Data Type:** Server mode supports 8 numeric data types. Single-register types (**int16**, **uint16**) occupy one 16-bit register. Two-register types (**int32**, **uint32**, **float**) occupy two consecutive registers for 32-bit values. Four-register types (**int64**, **uint64**, **double**) occupy four consecutive registers for 64-bit values.

**Value:** Set the initial value - either a static (fixed) value or configure a generator for dynamic values that change automatically. See [Server Simulation](Server-Simulation) for generator details.

**Comment:** Add optional descriptive text to document the register's purpose, units, or value ranges. This helps when sharing configurations with team members.

### Adding Boolean Registers

Boolean registers (Coils and Discrete Inputs) are added in groups. Select the register type tab, click **Add**, specify a starting address and count (typically 8 or multiples of 8), and the bits are added with consecutive addresses. This matches how Modbus groups bits into bytes for efficient communication.

### Editing and Deleting

Click the **Edit** icon (pencil) next to any numeric register to modify its address, data type, value, or comment. Boolean registers can be toggled by clicking directly on their value in the grid - changes apply immediately and connected clients see updates in real-time. To delete registers, click the **Delete** icon (trash) for individual registers, or use **Clear All** to remove all registers of a specific type at once.

## Data Types Reference

Server mode supports 8 numeric data types in three categories:

**16-bit types** (1 register): **int16** ranges from -32,768 to 32,767, while **uint16** ranges from 0 to 65,535. These are the most common types in Modbus.

**32-bit types** (2 registers): **int32** and **uint32** provide larger integer ranges, while **float** provides IEEE 754 single-precision floating point (~7 decimal digits precision).

**64-bit types** (4 registers): **int64** and **uint64** handle very large integers, while **double** provides IEEE 754 double-precision floating point (~15 decimal digits precision).

## Endianness

Multi-register types (32-bit and 64-bit) can use different byte orders. **Big Endian** (most significant byte first) is the Modbus standard and default setting. **Little Endian** (least significant byte first) is less common but supported for proprietary implementations. Toggle the **LE** indicator when editing a register to switch to Little Endian.

## Address Management

Modbux automatically allocates consecutive addresses for multi-register types. For example, a float at address 100 uses addresses 100 and 101, while a double at address 200 uses 200-203. The system prevents address conflicts by validating that no registers overlap - attempting to add a register at an occupied address displays an error. When adding registers, the dialog automatically suggests the first unused address, accounting for multi-register widths to prevent conflicts.

## Working with Unit IDs

Each server supports 248 independent Unit IDs (0-247), where each Unit ID has its own separate register configuration. Use the **Unit ID** dropdown in the toolbar to switch between Unit IDs - the register grid updates to show only the selected Unit ID's registers. Configure different registers for each Unit ID to simulate multiple virtual devices on a single server.

## Saving and Loading Configurations

Click **Save** to export your server configuration as a JSON file. The file contains the complete setup including all 248 Unit IDs with their registers, data types, values, generator settings, and comments. This allows you to backup configurations, share test scenarios with team members, or store them in version control. Use **Open** to load a saved configuration - this replaces the current server configuration entirely.

## Next Steps

- [Learn about simulation features](Server-Simulation)
- [Test with Client mode](Client-Overview)
- Return to [Server Overview](Server-Overview)
