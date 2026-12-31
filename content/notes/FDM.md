---
title:
aliases:
topic: "[[3D Printer]]"
draft: false
tags:
ref:
author:
---
Een **FDM-printer** (_Fused Deposition Modeling_, ook FFF genoemd) smelt kunststof filament en bouwt daarmee een object **laag voor laag** op. Het is de meest gebruikte en betaalbaarste vorm van 3D-printen.

- **Onderdelen:** een [[Extruder]] die het filament aanvoert, een [[Hotend]] met [[Nozzle]], een (meestal verwarmd) printbed en stappenmotoren voor de X-, Y- en Z-as.
- **Werkwijze:**
    1. Je maakt of downloadt een model ([[STL]], [[3MF]] of [[STEP]]).
    2. De [[Slicers|slicer]] zet het om in G-code.
    3. De printer legt de lagen, die aan elkaar versmelten.
- **Types:** _bed slinger_ (het bed beweegt heen en weer), **CoreXY** (de printkop beweegt in X en Y, sneller en stabieler) en _delta_.
- **Typische waarden:** [[Nozzle]] van 0,4 mm en een laaghoogte van 0,1-0,3 mm.
- **Voordelen:** goedkoop, veel materialen en geschikt voor functionele onderdelen.
- **Nadelen:** zichtbare laaglijnen, supports nodig bij grote overhangen en trager dan spuitgieten bij grote aantallen.

**Waarom de oriëntatie van een print belangrijk is:** de hechting tussen de lagen is zwakker dan het materiaal binnen een laag. Een onderdeel breekt daardoor het makkelijkst langs de laaglijnen (Z-richting). Leg het daarom zo op het bed dat de grootste trekkracht **langs** de lagen loopt, niet dwars erop.