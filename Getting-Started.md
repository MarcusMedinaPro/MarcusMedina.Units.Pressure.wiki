# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Units.Pressure
```

**Requirements:** .NET 10.0+, C# 14.0+

## Philosophy

Every pressure value is represented by the `Pressure` struct, which always stores its magnitude internally in pascals. You never work with a raw `double` and hope you remember which unit it was in — instead, you create a `Pressure` from whichever unit fits the problem, and read it back out in whichever unit you need.

Creation and conversion are always separate extension methods:

- Creation: `32.Psi()` → returns a `Pressure`
- Conversion: `pressure.ToBar()` → returns a `double`

Because both directions go through pascals as the common base, you can freely mix units from different families (metric, scientific, US customary) in the same expression — arithmetic and comparisons just work.

## First example

```csharp
using MarcusMedina.Units.Pressure.Metric;
using MarcusMedina.Units.Pressure.Scientific;
using MarcusMedina.Units.Pressure.US;

// Create a Pressure from any supported unit
Pressure tire  = 32.Psi();
Pressure storm = 980.Hectopascals();
Pressure sealevel = 1.Atm();

// Convert to whatever unit you need
double bar         = tire.ToBar();          // ≈ 2.21
double atmospheres = storm.ToAtm();         // ≈ 0.967

// Arithmetic works directly on Pressure values, mixing unit families freely
Pressure total = tire + 1.Bar() + sealevel;

// Comparisons
bool higher = tire > storm;
```

From here, see [[API Reference]] for the full list of supported units per namespace.
