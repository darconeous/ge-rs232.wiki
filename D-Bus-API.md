# WORK IN PROGRESS

* Daemon ID: `net.voria.concordd`
* Interface: `net.voria.concordd`

## Path: `/net/voria/concordd/`

### Command: `get_partitions`
Returns a list of partition paths.

### Command: `get_zones`
Returns a list of zone object paths for all partitions.

### Command: `send_raw_frame`
Used to send a raw frame to the alarm system panel(checksum excluded).

### Signal: `recv_raw_frame`
Emitted when a frame is received from the alarm system panel(checksum excluded).

### Signal: `zone_changed`
### Signal: `light_changed`
### Signal: `schedule_changed`
### Signal: `event_changed`
### Signal: `alarm`

## Path: `/net/voria/concordd/partition/[partition-number]/`

### Command: `get_zones`

Returns a list of zone object paths for this partition.

### Command: `get_lights`

Returns a list of light object paths.

### Command: `get_keypad_text`

Returns the current keypad text.

### Command: `press_keypad_buttons`

Executes keypresses

### Command: `get_arm_level`

Returns the current arm level

### Command: `set_arm_level`

Immediately changes the current arm level.

### Command: `get_chime`

### Command: `set_chime`

### Command: `get_alarm_history`
Returns a list of recent alarms. Return value is a list of structures that contains the alarm partition, source of the alarm, the type of the alarm, any event-specific data associated with the alarm, and the date/time of the alarm.

### Signal: `changed-arm-level`

### Signal: `changed-chime`

## Path: `/net/voria/concordd/partition/[partition-number]/light/[light-number]/`

### Command: `get_value`
### Command: `set_value`
### Command: `toggle_value`
### Command: `get_sensor_zone`
### Signal: `changed`

## Path: `/net/voria/concordd/zone/[zone-number]/`

### Command: `get_name`
### Command: `get_flags`
### Command: `get_bypass`
### Command: `get_partition`
### Command: `get_group`
### Command: `set_bypass`
### Signal: `changed`
