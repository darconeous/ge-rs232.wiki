# WORK IN PROGRESS

* Daemon ID: `net.voria.concordd`
* Interface: `net.voria.concordd`

## Path: `/net/voria/concordd/`

### Command: `get_info`
Returns a dictionary describing various details about the alarm system.

### Command: `get_partitions`
Returns a list of partition paths.

### Command: `get_zones`
Returns a list of zone object paths for all partitions.

### Command: `send_raw_frame`
Used to send a raw frame to the alarm system panel(checksum excluded).

### Signal: `recv_raw_frame`
Emitted when a frame is received from the alarm system panel(checksum excluded).

### Signal: `changed`
Emits a dictionary describing the changed keys from `get_info`

## Path: `/net/voria/concordd/partition/[partition-number]/`

### Command: `get_info`
Returns a dictionary describing the current status of the partition.

### Command: `get_zones`
Returns a list of zone object paths for this partition.

### Command: `get_lights`
Returns a list of light object paths.

### Command: `press_buttons`
Executes keypresses

### Command: `set_arm_level`
Immediately changes the current arm level.

### Command: `get_alarm_history`
Returns a list of recent alarms. Return value is a list of structures that contains the alarm partition, source of the alarm, the type of the alarm, any event-specific data associated with the alarm, and the date/time of the alarm.

### Signal: `changed`
Emits a dictionary describing the changed keys from `get_info`

## Path: `/net/voria/concordd/partition/[partition-number]/light/[light-number]/`

### Command: `get_info`
Returns a dictionary describing the current status of the light.

### Command: `set_value`
Sets the new value of the light to either on or off.

### Command: `toggle_value`
Toggles the light.

### Signal: `changed`
Emits a dictionary describing the changed keys from `get_info`

## Path: `/net/voria/concordd/zone/[zone-number]/`

### Command: `get_info`
Returns a dictionary describing the current status of the zone.

### Command: `set_bypassed`
Bypass this zone.

### Signal: `changed`
Emits a dictionary describing the changed keys from `get_info`
