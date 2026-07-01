# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is the **Adafruit Unified Sensor** driver — a single-header C++ interface
(`Adafruit_Sensor.h`) that Arduino sensor libraries implement so that any
compliant sensor (accelerometer, gyroscope, light, pressure, humidity,
temperature, magnetometer, etc.) can be read through one common API and one
common data type. It is a foundational dependency consumed by many other
Adafruit sensor libraries (e.g. `Adafruit_TSL2561`, `Adafruit_BMP085_Unified`,
`Adafruit_BNO055`), not a standalone application.

There is no build system, test suite, or CI in this repo — it is a single
header file distributed as an Arduino library. Changes here are effectively an
API/ABI contract shared across many downstream driver libraries, so treat any
modification to the existing structs, enums, or virtual methods as a breaking
change for consumers outside this repo.

## Files

- `Adafruit_Sensor.h` — the entire library: the `sensors_type_t` enum,
  `sensors_vec_t`, `sensors_color_t`, `sensors_event_t`, `sensor_t`, and the
  abstract `Adafruit_Sensor` base class.
- `library.properties` — Arduino Library Manager metadata (name, version,
  `includes=Adafruit_Sensor.h`). Bump `version` when making a released change.
- `README.md` — explains the abstraction layer and lists known unified
  sensor drivers built on top of this header.

## Architecture

The library abstracts sensor differences behind three fixed-size types defined
in `Adafruit_Sensor.h`:

- **`sensors_type_t`** — enum identifying the physical quantity a sensor
  reports (accelerometer, magnetic field, orientation, gyroscope, light,
  pressure, proximity, gravity, linear acceleration, rotation vector, relative
  humidity, ambient temperature, voltage, current, color).
- **`sensor_t`** (40 bytes) — static capabilities of a sensor instance: name,
  driver/HW version, unique `sensor_id`, `type`, min/max value, resolution,
  and min delay between readings. Populated via `getSensor()`.
- **`sensors_event_t`** (36 bytes) — one reading, returned via `getEvent()`.
  Carries `version`, `sensor_id`, `type`, `timestamp`, plus a `data[4]` union
  aliased as `acceleration`/`magnetic`/`orientation`/`gyro` (`sensors_vec_t`)
  or scalar `temperature`/`distance`/`light`/`pressure`/`relative_humidity`/
  `current`/`voltage`/`color` (`sensors_color_t`), always normalized to fixed
  SI units (m/s², µT, degrees, rad/s, °C, cm, lux, hPa, %, mA, V).

Any concrete driver subclasses `Adafruit_Sensor` and must implement:

```cpp
bool getEvent(sensors_event_t*);
void getSensor(sensor_t*);
```

`enableAutoRange(bool)` is optional (default no-op). Because `sensor_id` in
`sensors_event_t` must match the corresponding `sensor_t.sensor_id`, and
`data[4]` is a union, changing field order/sizes in these structs breaks
binary compatibility with every downstream driver that includes this header —
avoid altering existing fields; only append new ones with care.

The header supports both Arduino (`ARDUINO >= 100` → `Arduino.h`/`Print.h`,
older → `WProgram.h`) and non-Arduino builds (`#ifndef ARDUINO` → `stdint.h`),
so preserve that conditional include structure.
