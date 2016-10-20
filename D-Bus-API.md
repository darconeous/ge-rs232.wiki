# WORK IN PROGRESS

* Daemon ID: `net.voria.concordd`
* Interface: `net.voria.concordd`

## Path: `/net/voria/concordd/`

### Command: `get_info`
Returns a dictionary describing various details about the alarm system.

Keys:

* `Class` (string, always "panel")
* `PanelType` (unsigned int)
* `HardwareRevision` (unsigned int)
* `SoftwareRevision` (unsigned int)
* `SerialNumber` (unsigned int)

### Command: `get_partitions`
Returns a list of partition paths.

### Command: `get_zones`
Returns a list of zone object paths for all partitions.

### Command: `refresh`
Refreshes the cached state of the system.

### Command: `send_raw_frame`
Used to send a raw frame to the alarm system panel(checksum excluded).

### Signal: `recv_raw_frame`
Emitted when a frame is received from the alarm system panel(checksum excluded).

### Signal: `changed`
Emits a dictionary describing the changed keys from `get_info`

## Path: `/net/voria/concordd/partition/[partition-number]/`

### Command: `get_info`
Returns a dictionary describing the current status of the partition.

Keys:

* `Class` (string, always "partition")
* `PartitionId` (unsigned int)
* `ArmLevel`  (unsigned int)
* `ArmLevelUser` (unsigned int)
* `ArmLevelTimestamp` (unsigned int)
* `LastException` (struct: SourceType, SourceNumber, GeneralType, SpecificType, ExtraData, Timestamp)
* `TouchpadText` (string)
* `Chime` (bool)
* `EnergySaver` (bool)
* `NoDelay` (bool)
* `LatchKey` (bool)
* `SilentArm` (bool)
* `QuickArm` (bool)

### Command: `get_zones`
Returns a list of zone object paths for this partition.

### Command: `get_lights`
Returns a list of light object paths for this partition.

### Command: `press_buttons`
Executes keypresses

### Command: `set_arm_level`
Immediately changes the current arm level.

### Command: `get_exception_history`
Returns a list of recent exceptions/alarms. Return value is a list of structures that contains the alarm partition, source of the alarm, the type of the alarm, any event-specific data associated with the alarm, and the date/time of the alarm.

### Signal: `changed`
Emits a dictionary describing the changed keys from `get_info`

## Path: `/net/voria/concordd/zone/[zone-number]/`

### Command: `get_info`
Returns a dictionary describing the current status of the zone.

Keys:

* `Class` (string, always "zone")
* `ZoneId` (unsigned int)
* `PartitionId` (unsigned int)
* `Name` (string)
* `Group` (unsigned int)
* `Type` (enum: Hardwired, RF, RF-Touchpad)
* `Tripped` (bool)
* `Bypassed` (bool)
* `Trouble` (bool)
* `Alarm` (bool)
* `Fault` (bool)

### Command: `set_bypassed`
Bypass this zone.

### Signal: `changed`
Emits a dictionary describing the changed keys from `get_info`

## Path: `/net/voria/concordd/partition/[partition-number]/light/[light-number]/`

### Command: `get_info`
Returns a dictionary describing the current status of the light.

Keys:

* `Class` (string, always "light")
* `LightId` (unsigned int)
* `PartitionId` (unsigned int)
* `Value` (bool)
* `LastChangedBy` (string)
* `ZoneId` (unsigned int)

### Command: `set_value`
Sets the new value of the light to either on or off.

### Command: `toggle_value`
Toggles the light.

### Signal: `changed`
Emits a dictionary describing the changed keys from `get_info`

