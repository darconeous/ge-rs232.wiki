

Warning: Stream of consciousness thoughts below. It is a work in progress

----------

I'm planning to move everything to a client-server IPC architecture, where we have a daemon (`concordd`) and a command line tool(`concordctl`). `concordctl` would communicate with `concordd` using D-Bus. Other programs running on the same machine may also talk to `concordd` (and, thus, to the alarm system panel) via D-Bus.

## `concordd`

`concordd` is the daemon which directly communicates with the Concord 4 Home Automation interface and exposes functionality to other processes via D-Bus. The daemon also has a configuration file where command handlers for specific events can be specified. For example, you can have a script that is executed whenever a light changes state, or whenever an alarm is triggered.

## `concordctl`

The command line tool would have the following commands:

### `log [--json]`

Prints out log messages for events that occur. Cancel with CTRL-C.

### `keypad-panel`

Emulates an LCD keypad on the terminal. Typing in numbers and letters works just like they would on a real keypad. LCD text is shown on the screen and updated as necessary.

### `arm <arm-level>`

Change the arming level of the panel.

### `bypass <zone-number>...`

Bypass one or more zones.

### `unbypass <zone-number>...`

Unbypass one or more zones.

### `keypad-input [key-string]... [--entry-speed=ms-per-key]`

Enter the given string of keys into the virtual keypad.

### `keypad-text`

Prints out the current text that appears on the LCD.

### `zone [zone-number]...`

Prints out the status of the given zones. If no zones are given, all configured zones are printed.

### `light [light-number] [light-state]`

If no arguments are given, prints out the status of all lights.
If only a light number is given, prints out the status of that light.
If both a light number and a light state are given, the light is changed to the given state.

State values can be:

* `0` or `off`: The light is turned off.
* `1` or `on`: The light is turned on.
* `t` or `toggle`: The light is toggled.

Additionally, the identifier `all` can be used for the light number to change the value of all lights.



