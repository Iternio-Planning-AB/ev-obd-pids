# Renault

## Renault 5 E-Tech (52 kWh, 110 kW / 150 hp)

Profile: `r5_etech.json`.

Derived from a 2026 Renault 5 E-Tech with the 52 kWh battery (92 cells in
series) over a Vgate iCar Pro 2S BLE adapter (ELM327 v2.3). The car uses 29-bit CAN
identifiers at 500 kbit/s (`ATSP7`, priority byte `18`), UDS service `22` in
the default session, so no `1003` and no keep-alive command are needed.

The decodings come from the [OBDb Renault R 5 E-Tech](https://github.com/OBDb/Renault-R-5-E-Tech)
signal set and from [CanZE](https://github.com/fesch/CanZE) (the battery
management system uses the same `90xx` / `91xx` / `92xx` DID family as the
Zoe Ph2), checked against a full DID scan of the car and against the values
shown by the ABRP app and the dashboard.

### Two ECUs in one poll cycle

Battery values are read from the battery management system (`DB`), general
vehicle values from the powertrain supervisor (`DA`). `data_commands` switches
between them on every cycle with `ATSH`, `ATCRA` and `ATFCSH`, the same way
`zoe2.json` does. This was verified in the ABRP app: values from both ECUs
refresh together.

### Fields

| ABRP field | ECU | DID | Decoding | Verification |
|---|---|---|---|---|
| `soc` | `DB` | `229002` | 16-bit unsigned, /100, % | 59.87 % read with the dashboard at 60 % (charge limit set to 60 %) |
| `soe` | `DB` | `2291C8` | 24-bit unsigned, Wh | 31 443 Wh at 59.87 %, i.e. 52.5 kWh at 100 % |
| `soh` | `DB` | `229003` | 16-bit unsigned, /100, % | 99.87 % on a car with about 5 000 km |
| `voltage` | `DB` | `229006` | 32-bit unsigned, /1024, V | 357.2 V, equal to the sum of the 92 cell voltages (3.88 V per cell) |
| `current` | `DB` | `229284` | 32-bit signed, mA, sign inverted | positive when driving, negative on regeneration and while charging |
| `batt_temp` | `DB` | `229012` | 16-bit unsigned, /16 - 40, °C | equals the mean of the 12 module probes (`229131` to `22913C`) |
| `batt_temp_min` | `DB` | `229013` | same | 16.4 °C when the mean read 16.6 °C |
| `batt_temp_max` | `DB` | `229014` | same | 17.4 °C when the mean read 16.6 °C |
| `odometer` | `DA` | `22F4A6` | 32-bit unsigned, /10, km | 5 136.3 km, matches the dashboard and `DB` `22925F` (5 136.31 km) |
| `vehicle_reported_speed` | `DA` | `22F40D` | 8-bit unsigned, km/h | 0 km/h at standstill |
| `ext_temp` | `DA` | `22F446` | 8-bit unsigned, - 40, °C | 13 °C read with the dashboard at 12 °C |

`DA` mirrors the standard SAE J1979 PIDs as DIDs `F4xx` (`F4A6` odometer,
`F40D` vehicle speed, `F446` ambient air temperature; `F45B` also returns the
displayed state of charge).

### Notes

- `soe` is sent in Wh. With a kWh value the app shows 0 kWh remaining.
- The raw BMS current is positive into the pack, hence the leading `-` to match
  the ABRP convention (positive when the battery is discharging).
- `power` is not defined: the app computes it from `voltage` and `current`
  (357.03 V x 1.31 A displayed as 0.4677 kW). With no `is_charging` field the
  app still switched to its charging view during a 3 kW AC charge.
- `min` / `max` bounds follow the pack: 230 V is 2.50 V per cell and 400 V is
  4.35 V per cell; -400 A covers a 100 kW DC charge (about -290 A) and 600 A
  covers full motor power at low state of charge (about 430 A).
- `batt_temp_min` and `batt_temp_max` are not listed in the Telemetry API
  documentation but are offered by the app's PID editor, which displays them
  as a temperature range.

### Not included

- `is_charging`, `is_dcfc`, `is_parked`, `capacity`: no DID identified.
- `DB` `2291CF` is a pack mileage counter that reads about 103 km less than
  the odometer; it is not used.
- `DB` `229243` looks like a lifetime charged-energy counter, but it reads
  about 14 % more than the manufacturer's app total, so it is not mapped to
  `kwh_charged`.

### Scope

Verified on the 52 kWh / 110 kW version, model year 2026. No equation depends
on the battery capacity and the DIDs are not specific to one pack, so the
profile is expected to work on the 40 kWh version as well, but this has not
been checked on a car. The `voltage`, `current` and `soe` bounds were derived
from the 52 kWh pack.

The `renault:r5-e-tech:*` key in `obdble_cars.json` is a proposal: it needs to
be aligned with the model code ABRP uses for this car.
