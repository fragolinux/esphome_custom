# Daikin 312 compatibility checks

Run from the repository root with ESPHome 2026.11.0 installed:

```sh
esphome compile tests/daikin_312/esp32-arduino.yaml
esphome compile tests/daikin_312/esp8266.yaml
```

Both configurations exercise climate codegen, temperature and external-state
sensor callbacks, `on_turn_off`, all three switch types, and both select types.
They use local component sources, not the GitHub copy. Neither is a production
configuration; they deliberately omit networking and device-specific wiring.
The IR dependency still tracks upstream master, so later builds may resolve a
different revision.

The negative configuration must fail **validation** with an Arduino-framework
requirement (not a compiler error):

```sh
esphome config tests/daikin_312/esp32-idf-rejected.yaml
```

## Verified with ESPHome 2026.11.0

- ESP32 (`esp32dev`, Arduino): compiled and linked successfully.
- ESP8266 (`nodemcuv2`, Arduino): compiled and linked successfully.
- ESP32 pure ESP-IDF: rejected during schema validation as intended.
- Generated ESP32/ESP8266 code registers `Max` and `Turbo` on the Climate entity.

These are compile/schema checks, not hardware tests. Actual IR transmission,
Home Assistant publication, Max/Turbo restoration, and preference migration on
an existing device still need runtime verification. Switch inversion behavior
and the external-mode README example are separate pre-existing issues, not
changed by this compatibility patch.
