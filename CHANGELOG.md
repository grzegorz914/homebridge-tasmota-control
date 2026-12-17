# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Warning

- For plugin < v1.8.0 use Homebridge UI <= v5.5.0
- For plugin >= v1.8.0 use Homebridge UI >= v5.13.0

## [1.9.3] - (17.12.2026)

### Changes

- Node.js 22.12 or newer is required, Node.js 20 is no longer supported
- dependencies updated to the latest versions

## [1.9.2] - (10.12.2026)

### Changes

- fixed: a saved file that is a symlink (for example moved to a RAM disk) was replaced by a normal file since the previous version, the file the link points to is now written and the link stays

## [1.9.1] - (10.12.2026)

### Changes

- fixed: a saved file (for example the list of inputs) could be damaged when two messages saved it at the same time, then the plugin could not start and logged a JSON parse error, the writes of one file are now queued and each one replaces the file only when it is complete

## [1.9.0] - (30.10.2026)

### Changes

- added: lights with the RGB and white channels split into two lights (`SetOption37 128`), the first light is the RGB with brightness, hue and saturation and the second is the white with its own brightness (`Dimmer2`) and the color temperature (`CT`) when the device has it, before both lights were shown as RGB and the color of the white light was sent to the RGB light

## [1.8.13] - (29.10.2026)

### Changes

- fixed: security, updated the locked versions of axios and follow-redirects to fix the vulnerabilities reported by Dependabot, the minimum version of axios is now 1.20.0

## [1.8.12] - (29.07.2026)

## Fixed

- fix [#27](https://github.com/grzegorz914/homebridge-tasmota-control/issues/27)

## [1.8.11] - (29.07.2026)

## Fixed

- fix [#26](https://github.com/grzegorz914/homebridge-tasmota-control/issues/26)

## [1.8.10] - (11.05.2026)

## Fixed

- fixed HTTP request error in lights — `this.client(...)` corrected to `this.client.get(...)`
- fixed polling not updating switch/outlet services — `lightServices` corrected to `switchOutletServices`
- fixed `Frequency` characteristic typo (`Freqency`) in custom characteristics and sensors
- removed dead `startStopImpulseGenerator` method in lights referencing non-existent property
- removed unreachable sensor block in fans accessory setup (properties were never initialized)
- removed duplicate `HP303B` entry from `SensorKeys`

## [1.8.0] - (03.01.2026)

## Changes

- added support for Homebridge UI >= v5.13.0
- config schema updated
- readme updated

## [1.6.15] - (13.09.2025)

## Changes

- stability and performance improvements
- bump dependencies
- cleanup

## [1.6.0] - (01.06.2025)

## Changes

- added support for Energy Sensors with custom characteristics in EVE ir Controler aopp.
- redme updated
- cleanup

## [1.5.0] - (31.05.2025)

## Changes

- added support for sensors as a seperate accessory
- redme updated
- cleanup

## [1.4.0] - (30.05.2025)

## Changes

- added support for iFan, solved [#24](https://github.com/grzegorz914/homebridge-tasmota-control/issues/24)
- full code refactor
- config schema updated
- redme updated
- cleanup

## [1.3.0] - (13.03.2025)

## Changes

- added possibility to disable indyvidual accessory
- bump dependencies
- config schema updated
- redme updated
- cleanup

## [1.2.2] - (07.02.2025)

## Changes

- stability and improvements

## [1.2.0] - (31.01.2025)

## Changes

- added possibility to disable/enable log success, info, warn, error
- bump dependencies
- config schema updated
- redme updated
- cleanup

## [1.1.8] - (05.01.2025)

## Changes

- fix HSB Color control
- cleanup

## [1.1.4] - (02.01.2025)

## Changes

- fix [#19](https://github.com/grzegorz914/homebridge-tasmota-control/issues/19)
- code refactor
- other small fixes
- bump dependencies
- cleanup

## [1.1.0] - (30.11.2024)

## Changes

- move from commonJS to esm module
- moved constants.json to constants.js
- cleanup

## [1.0.0] - (04.11.2024)

## Changes

- compatibility with [Tasmota](https://github.com/grzegorz914/homebridge-tasmota-control/tree/main/firmware) build from 04.11.2024
- removed buttonsSensors config properties for MiElHVAC
- added buttons array in config.json for MiElHVAC
- added sensors array in config.json for MiElHVAC
- added remote temperature sensor state to sensors for MiElHVAC
- added operation stage to sensors for MiElHVAC
- added fan stage to sensors for MiElHVAC
- added mode stage to sensors for MiElHVAC
- config.schema update
- redme update
- cleanup

## [0.20.0] - (03.11.2024)

## Changes

- added remote temperature sensor to use as a external sensor for MiElHVAC
- config.schema update
- cleanup

## [0.19.0] - (28.10.2024)

## Changes

- added remote temperature sensor state
- config.schema update
- cleanup

## [0.18.1] - (24.10.2024)

## Changes

- added compresor frequency properties for MiElHVAC
- fix config schema validation in upcomming Config UI X update
- config.schema update
- cleanup

## [0.18.0] - (16.10.2024)

## Changes

- added frost protect function for MiElHVAC
- config.schema update
- redme update
- cleanup

## [0.17.0] - (14.10.2024)

## Changes

- compatibility with tasmota firmware build 14.10.2024
- add AUTO function to vane horizontal
- config.schema update
- redme update
- cleanup

## [0.16.0] - (10.10.2024)

## Changes

- add prohibit functions (power, mode, temperature, all)
- config.schema update
- redme update
- cleanup

## [0.15.0] - (06.10.2024)

## Changes

- add buttons, sensors and presets to Mitsubishi AC device (MiElHVAC)
- config.schema update
- redme update
- cleanup

## [0.14.0] - (05.10.2024)

## Changes

- add categories for accessory to homekit (required remove and add accessory again, only one time)
- fix [#17](https://github.com/grzegorz914/homebridge-tasmota-control/issues/17)
- redme update
- cleanup

## [0.13.0] - (04.10.2024)

## Changes

- add room and outdoor temperature sensors services for MiElHVAC
- config.schema update
- redme update
- cleanup

## [0.12.0] - (04.10.2024)

## Changes

- add full support to control Mitsubishi AC devices, (MiElHVAC)
- cleanup
- config.schema update
- redme update

## [0.11.0] - (22.09.2024)

## Changes

- stability and performance improvements
- logging refactor
- cleanup

## [0.10.36] - (14.08.2024)

## Changes

- hide passwords by typing and display in Config UI
- remove return duplicate promises from whole code
- bump dependencies
- config schema updated
- cleanup

## [0.10.0] - (04.02.2024)

## Changes

- add support for PIR Motion Sensors
- cleanup

## [0.9.0] - (04.02.2024)

## Changes

- add support for Light - On/Off, Brightness, Color Temperature, Hue, Saturation
- add possibility to disable/enable name prefix for relays, ligts, sensors
- config schema updated
- cleanup

## [0.8.0] - (03.02.2024)

## Changes

- add support for Ambient Light and Carbon Dioxyde Sensors
- cleanup

## [0.7.0] - (03.02.2024)

## Changes

- add support for DS18x20 sensors
- cleanup

## [0.6.0] - (03.02.2024)

## Changes

- add support for Tasmota Sensors (Temperature, Humidity, DewPoint)
- bump dependencies
- cleanup

## [0.5.0] - (01.02.2024)

## Changes

- add support for Tasmota FW. <= 12.1.1, thanks @xrayone912, [#5](https://github.com/grzegorz914/homebridge-tasmota-control/issues/5)
- bump dependencies
- cleanup

## [0.4.13] - (31.12.2022)

## Changes

- bump dependencies

## [0.4.12] - (06.12.2022)

## Changes

- update dependencies

## [0.4.11] - (02.11.2022)

## Changes

- update dependencies

## [0.4.10] - (25.08.2022)

## Changes

- added possibility to display log device info on every restart
- config schema updated

## [0.4.7] - (23.08.2022)

## Changes

- added display channel name instead device name

## [0.4.6] - (12.08.2022)

## Changes

- finally fixed report wrong device state [#4](https://github.com/grzegorz914/homebridge-tasmota-control/issues/4)

## [0.4.5] - (10.08.2022)

## Changes

- fix report wrong device state [#4](https://github.com/grzegorz914/homebridge-tasmota-control/issues/4)
- code and logs refactor
- add additional check configured host in config
- update config schema

## [0.4.4] - (23.07.2022)

## Changes

- refactor information service

## [0.4.2] - (25.04.2022)

## Changes

- update dependencies

## [0.4.1] - (08.04.2022)

## Changes

- update dependencies

## [0.4.0] - (25.02.2022)

## Added

- automatically check channels count

## Changes

- removed channelsCount properties from config.json

## [0.3.47] - (18.01.2022)

## Changes

- update dependencies

## [0.3.46] - (17.01.2022)

## Changes

- update dependencies

## [0.3.45] - (29.12.2021)

## Changs

- prepare directory and files synchronously

## [0.3.44] - (28.12.2021)

## Changs

- update node minimum requirements

## [0.3.43] - (28.12.2021)

## Changs

- code cleanup

## [0.3.42] - (26.12.2021)

## Changs

- code cleanup

## [0.3.41] - (25.12.2021)

## Changs

- catch error if happened on set state

## [0.3.39] - (25.12.2021)

## Changs

- update config.schema

## [0.3.38] - (24.12.2021)

## Changs

- initial release
