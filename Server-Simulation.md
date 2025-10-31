This guide covers dynamic simulation features in Server mode, including value generators and testing scenarios.

## Value Types

Registers in Server mode can have two types of values:

### Static Values
- Fixed values you set manually
- Don't change unless you edit them
- Useful for constants, configuration data, or controlled testing

### Generated Values
- Automatically generated at intervals
- Random values within a configured range
- Useful for simulating sensor data, realistic testing, or dynamic scenarios

## Static Values

### Setting Static Values

**When Adding a Register:**
1. Click **Add Register**
2. Enter the initial value
3. Leave generator settings disabled
4. Register maintains this value until manually changed

**When Editing a Register:**
1. Click the **Edit** icon for the register
2. Change the value
3. Save
4. New value takes effect immediately

**From Client Mode:**
- Connect a client to the server
- Write a new value to the register
- Server updates and stores the new value

### Use Cases

**Device Configuration:**
- Firmware version numbers
- Device IDs
- Configuration flags
- Static thresholds

**Testing Fixed Scenarios:**
- Specific edge case values
- Known test values
- Regression test data

## Value Generators

Value generators create dynamic, changing data automatically.

### How Generators Work

1. Generate random values within min/max range
2. Update at specified intervals
3. Run continuously while server is active
4. Independent per register

### Configuring a Generator

**When Adding a Register:**
1. Click **Add Register**
2. Enable **Generator** toggle
3. Configure generator settings:
   - **Min Value**: Minimum random value
   - **Max Value**: Maximum random value
   - **Interval**: Update frequency in seconds (1-10)
4. Save

**When Editing a Register:**
1. Click **Edit** icon
2. Toggle generator on/off
3. Modify generator settings
4. Save

### Generator Parameters

#### Min and Max Values
- Define the range of random values
- Min must be less than Max
- Range depends on data type

**Examples:**
- Temperature sensor: Min=-50, Max=150
- Humidity sensor: Min=0, Max=100
- Pressure sensor: Min=0, Max=1000

#### Update Interval
- How often to generate a new value
- Range: 1-10 seconds
- Lower = more dynamic (faster changes)
- Higher = slower changes

**Recommendations:**
- Fast sensors: 1-2 seconds
- Normal sensors: 2-5 seconds
- Slow-changing values: 5-10 seconds

### Data Type Support

Generators work with numeric types:

**Supported:**
- int16, uint16
- int32, uint32
- int64, uint64
- float, double

**Not Supported:**
- Boolean (use toggle instead)

### Use Cases

**Sensor Simulation:**
- Temperature sensors with realistic fluctuation
- Pressure sensors with varying readings
- Flow meters with dynamic rates

**Load Testing:**
- Rapidly changing values to stress-test clients
- High-frequency updates to test polling performance

**Realistic Scenarios:**
- Simulate production environment
- Create believable demo data
- Test client behavior with changing data

## Boolean Value Control

### Coils and Discrete Inputs

Boolean registers can be toggled manually:

1. View the register in the grid
2. Click the bit value (0 or 1)
3. Value toggles immediately
4. Connected clients see the change

### Use Cases

**Manual Control:**
- Toggle outputs for testing
- Simulate switch changes
- Test client response to state changes

**Scripted Testing:**
- Toggle values in a sequence
- Test state machine logic
- Validate client state handling

## Testing Scenarios

### Scenario 1: Temperature Sensor Array

**Goal:** Simulate 10 temperature sensors with realistic data

**Setup:**
1. Add 10 Input Registers (addresses 0-9)
2. Data type: int16
3. Enable generators on all
4. Configure ranges:
   - Indoor sensors: Min=15, Max=30 (°C)
   - Outdoor sensors: Min=-20, Max=40 (°C)
5. Set update interval: 2 seconds

**Result:** Sensors update every 2 seconds with realistic temperature variations

### Scenario 2: Control System

**Goal:** Simulate a control system with setpoints and current values

**Setup:**
1. **Setpoints** (Holding Registers 0-9):
   - Data type: float
   - Static values (set by client)
   - Represent desired targets

2. **Current Values** (Input Registers 0-9):
   - Data type: float
   - Generated values
   - Min/Max around setpoint ±10%
   - Update interval: 1 second

3. **Status Bits** (Discrete Inputs 0-9):
   - Toggle manually
   - Represent alarm states

**Result:** Client can write setpoints, monitor current values, and check status

### Scenario 3: Device with Multiple States

**Goal:** Simulate a device that transitions through states

**Setup:**
1. **State Register** (Holding Register 0):
   - Data type: uint16
   - Static value (change manually to simulate state transitions)
   - 0=Idle, 1=Running, 2=Error, 3=Maintenance

2. **State-Dependent Registers**:
   - Input Registers 1-10: Sensor data
   - Generator active when state=Running (change generator settings when changing state)
   - Static zero values when state=Idle

3. **Error Code** (Holding Register 11):
   - Static value
   - Set to specific error when state=Error

**Result:** Client can read state and see appropriate data per state

### Scenario 4: High-Speed Counter

**Goal:** Simulate a fast incrementing counter

**Setup:**
1. Add Holding Register 0
2. Data type: uint32
3. Enable generator
4. Min: 0, Max: 4294967295
5. Update interval: 1 second (fastest)

**Alternative:** Manually increment via client writes

**Result:** Counter increases rapidly, useful for testing counter overflow handling

## Save and Load Configurations

### Saving a Configuration

1. Click **Save** button
2. Choose filename (e.g., `temperature_sensor_array.json`)
3. Configuration saved to disk

**What's Saved:**
- All register configurations
- Generator settings (min, max, interval)
- Current values
- Comments and metadata
- Server settings (port, Unit IDs)

### Loading a Configuration

1. Click **Open** button
2. Select a saved configuration file
3. Configuration loads immediately
4. Server restarts with new configuration

**Note:** Loading replaces current configuration entirely

### Use Cases

**Device Profiles:**
- Save configurations for different device types
- Quickly switch between simulated devices

**Test Scenarios:**
- Save specific test setups
- Reload for regression testing
- Share scenarios with team

**Backup:**
- Save before making major changes
- Revert if needed

## Real-Time Updates

### Client View

Connected clients see register changes in real-time:
- Generated values update automatically
- Manual changes reflect immediately
- No polling required (pushed to client)

### Server View

The server grid shows current values:
- Generated values update in the UI
- See what clients are reading
- Verify generator behavior

## Performance Considerations

### Number of Generators

- Many generators can run simultaneously
- Minimal performance impact
- System handles hundreds of generators efficiently

### Update Frequency

- 1-second intervals are fine for most cases
- Many fast generators may increase CPU usage slightly
- Balance between realism and performance

### Register Count

- Large register counts are supported
- Grid performance may slow with thousands of registers
- Group registers logically to maintain performance

## Advanced Techniques

### Simulating Sensor Drift

Create realistic sensor drift:
1. Start with generator: Min=20, Max=25
2. After some time, edit: Min=22, Max=27 (drift upward)
3. Simulates sensor degradation or environmental change

### Correlated Values

Simulate related sensors:
1. Temperature sensor: Min=20, Max=30
2. Humidity sensor: Min=30, Max=70 (inversely related manually)
3. Adjust ranges together to simulate real-world correlations

### State-Based Simulation

Change generator settings based on device state:
1. Idle state: Disable generators (static zeros)
2. Running state: Enable generators (dynamic data)
3. Error state: Specific error values (static)

## Tips and Best Practices

### Realistic Ranges

- Research typical sensor ranges
- Use appropriate data types (don't use int32 for 0-100 range)
- Consider measurement units

### Update Intervals

- Match real device behavior
- Faster isn't always better (may not be realistic)
- Consider network and client polling rates

### Testing Edge Cases

- Set min=max for constant values
- Use extreme ranges to test client limits
- Test negative values, zero, maximum values

### Documentation

- Use comments to explain generator purpose
- Document value ranges and units
- Note any special behavior

### Saving Configurations

- Save working configurations before experimenting
- Name configurations descriptively
- Version control JSON files for team sharing

## Troubleshooting

### Generator Not Updating

**Check:**
- Generator is enabled
- Update interval is set correctly
- Min/Max values are valid (Min < Max)
- Server is running (should be automatic)

### Values Outside Expected Range

**Check:**
- Min/Max configuration is correct
- Data type can represent the range
- No overflow (e.g., int16 max is 32,767)

### Client Not Seeing Updates

**Check:**
- Client is connected
- Client is polling or has updates enabled
- Correct register address and type
- No communication errors in client log

### Performance Issues

**Check:**
- Number of generators and update intervals
- Total register count
- System resources (CPU, memory)
- Reduce update frequency or generator count

## Next Steps

- [Test with Client mode](Client-Overview)
- [Learn about register configuration](Server-Register-Configuration)
- Return to [Server Overview](Server-Overview)
