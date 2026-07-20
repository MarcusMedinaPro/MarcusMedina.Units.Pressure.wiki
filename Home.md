# MarcusMedina.Units.Pressure

Fluent pressure unit conversion for .NET 10+ — metric, scientific, and US customary units, all built on a single strongly-typed `Pressure` struct.

```bash
dotnet add package MarcusMedina.Units.Pressure
```

## Why this exists

> This one also came from students — physics, this time. I remembered sitting through pressure units myself back in upper-secondary school and understanding absolutely nothing. Years later I was the one explaining it, and the memory of my own confusion was still very much alive. Coding explains everything to me, so I coded and tested until I could actually explain the exercises to my students the next day. I wanted each unit conversion broken into the same small, obvious steps — the explanation I wished someone had coded up for me back then.

## Who this is for

- **New to C#?** A clean, small example of extension-method-based fluent APIs — `32.Psi()`, `tire.ToBar()` — nothing hidden.
- **Need real conversions?** Every unit is backed by an explicit, documented conversion factor against pascals — no guessing which raw `double` means what.

## Pages
- [[Getting Started]]
- [[API Reference]]

## Quick Example

```csharp
using MarcusMedina.Units.Pressure.Metric;
using MarcusMedina.Units.Pressure.US;

Pressure tire  = 32.Psi();
Pressure storm = 980.Hectopascals();

double bar         = tire.ToBar();          // ≈ 2.21
double atmospheres = storm.ToAtm();         // ≈ 0.967

Pressure total = tire + 1.Bar();
bool higher = tire > storm;
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Units.Pressure/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Units.Pressure)
