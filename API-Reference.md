# API Reference

All conversions are relative to the `Pressure` struct's base unit, pascals (`Pressure.Pascals`). Every unit below has a matching pair of extension methods: a creation method (`int`/`double` → `Pressure`) and a conversion method (`Pressure` → `double`).

## `Pressure` struct

| Member | Description |
|---|---|
| `Pressure.Pascals` | The stored value, always in pascals |
| `+`, `-` | Add/subtract two `Pressure` values |
| `*`, `/` (with `double`) | Scale a `Pressure` value |
| `/` (with `Pressure`) | Ratio between two `Pressure` values (returns `double`) |
| `<`, `>`, `<=`, `>=`, `==`, `!=` | Full comparison support |

## `MarcusMedina.Units.Pressure.Metric` — `MetricPressureExtensions`

SI-standard pascal-derived units, plus bar and its variants.

| Unit | Creation | Conversion | Note |
|---|---|---|---|
| Micropascal | `Micropascals()` | `ToMicropascals()` | |
| Millipascal | `Millipascals()` | `ToMillipascals()` | |
| Pascal | `Pascals()` | `ToPascals()` | |
| Hectopascal | `Hectopascals()` | `ToHectopascals()` | |
| Kilopascal | `Kilopascals()` | `ToKilopascals()` | |
| Megapascal | `Megapascals()` | `ToMegapascals()` | |
| Gigapascal | `Gigapascals()` | `ToGigapascals()` | |
| Bar | `Bar()` | `ToBar()` | 1 bar = 100 000 Pa |
| Millibar | `Millibar()` | `ToMillibar()` | 1 mbar = 100 Pa |
| Microbar | `Microbar()` | `ToMicrobar()` | 1 µbar = 0.1 Pa |

## `MarcusMedina.Units.Pressure.Scientific` — `ScientificPressureExtensions`

Scientific and meteorological pressure units.

| Unit | Creation | Conversion | Note |
|---|---|---|---|
| Standard atmosphere | `Atm()` | `ToAtm()` | 1 atm = 101 325 Pa (exact) |
| Torr | `Torr()` | `ToTorr()` | 1 Torr = 1 mmHg = 133.3223684 Pa |
| Millimetre of mercury | `MmHg()` | `ToMmHg()` | 133.3223684 Pa |
| Centimetre of water | `CmH2O()` | `ToCmH2O()` | 98.0665 Pa |
| Inch of mercury | `InHg()` | `ToInHg()` | 3386.388640341 Pa |
| Inch of water | `InH2O()` | `ToInH2O()` | 249.0889083 Pa |

## `MarcusMedina.Units.Pressure.US` — `USPressureExtensions`

US customary pressure units.

| Unit | Creation | Conversion | Note |
|---|---|---|---|
| PSI (pound per square inch) | `Psi()` | `ToPsi()` | 6894.757293168 Pa |
| PSF (pound per square foot) | `Psf()` | `ToPsf()` | 47.88025898034 Pa |
| KSI (kilopound per square inch) | `Ksi()` | `ToKsi()` | 6 894 757.293 Pa |

Creation methods are available on both `int` and `double` throughout.
