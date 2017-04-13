# Status
The ModuleInterface library currently transfers:
- Measurements between modules on a subscription basis at regular intervals
- Measurements to database via web server at regular intervals
- Settings from web server to modules at regular intervals
- Event-triggered immediate measurement(s) between modules in addition to at regular intervals

And it has a proposed database scheme and php scripts to transfer values between database and modules and between database and a web page that uses JavaScript. All lined up to let a user create hardware modules and web pages for configuring and inspecting them.

# Plans
Some features currently on the drawing board:

- Support for two-way synchronization of settings for modules that have a local user interface like a LCD display and buttons, joystick or rotary encoder. In this way, configuration changes performed on a physical module will show up in the web pages and vica versa.
- New database scheme with a current-value table and transfer from this to the time-series table. This will allow only a subset of measurements to be logged versus time, while the current value for all will always be available in the first table. It will also make it smoother with larger setups where multiple ModuleInterface masters use the same database.