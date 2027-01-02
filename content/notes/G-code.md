---
title:
aliases:
topic: "[[3D Software]]"
draft: false
tags:
ref:
author:
---
![[3d slicer.png]]
**G-code is de taal waarmee je printer wordt aangestuurd:** een tekstbestand met regel per regel instructies over waar de printkop heen moet, hoe snel, hoe warm en hoeveel filament er geëxtrudeerd wordt. Je [[Slicers|slicer]] maakt dit bestand van je 3D-model ([[STL]] of [[3MF]]).

```gcode
M140 S60          ; bed naar 60 °C (niet wachten)
M104 S210         ; nozzle naar 210 °C (niet wachten)
M190 S60          ; wacht tot het bed warm is
M109 S210         ; wacht tot de nozzle warm is
G28               ; home alle assen
G1 Z0.2 F600      ; ga naar laaghoogte 0,2 mm
G1 X50 Y20 E2 F1500  ; beweeg en extrudeer
```

- **`G`-commando's** regelen vooral bewegingen: `G0`/`G1` verplaatsen, `G28` is homing (zoeken van 0 punt).
- **`M`-commando's** regelen de machine: temperaturen, ventilatoren, motoren.
- **Parameters:** `X`, `Y`, `Z` zijn posities, `E` is de hoeveelheid filament, `F` de snelheid in mm/min en `S` meestal een waarde zoals de temperatuur.
- **Alles na `;`** is commentaar.

**Waarom dit nuttig is:** een [[STL]] beschrijft alleen de vorm, terwijl G-code specifiek is voor jouw printer, [[nozzle]] en materiaal. Gebruik dus niet zomaar G-code van iemand anders: verkeerde temperaturen of posities kunnen de printer beschadigen. Download liever het model en slice het zelf.