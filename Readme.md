ESPHome Smartgrid
=================

Esphome bridge for Daikin Smartgrid system.

Smart Grid allows to control Daikin heat pump power consumption.
It is typically used to enslave the power consumption on the PV production to optimize self consumption.

I have a small script in Home Assistant that sets the `simu_power` to the power injected to the grid and a scheduler that force off heat pump at night and set it to `Recommaended ON` when the sun rise.  

Wiring
------

| Esp board | Relay                |
|-----------|----------------------|
| GPIO13    | Pulse Metering Relay |
| GPIO25    | Smart Grid Rely 1    |
| GPIO26    | Smart Grid Relay 2   |
| GND       | GND                  |
| +5V       | +5V                  |
