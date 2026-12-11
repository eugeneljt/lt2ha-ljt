## 1.1.0-ljt.16

- Fix `default_entity_id` in MQTT discovery: dots in Larnitech area or item names are now replaced with `_` in `to_id`, so Home Assistant no longer warns about an invalid entity ID domain.

## 1.1.0-ljt.15

- Add Larnitech `light-scheme` support as Home Assistant switches.
  
## 1.1.0-ljt.14

- Fix build compatibility with Supervisor 2026.04+

## 1.1.0-ljt.12

- Fix Larnitech `dimer-lamp` devices being incorrectly exposed as generic sensors instead of lights.

## 1.1.0-ljt.10

- add simple intercom device type as binary_sensor to catch calls
  during the call binary sensor is on, HA trigger on call should be configured as off -> on state change

## 1.1.0-ljt.3

- add door-sensor device type

## 1.1.0-ljt.2

- remove temporary debug print
- fix wrapper grouping for single-device areas
