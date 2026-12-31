---
title:
aliases:
topic: "[[3D Printer]]"
draft: false
tags:
ref:
author:
---
Bij een **Bowden extruder** zit de aandrijfmotor **niet op de printkop** maar op het frame. Hij duwt het filament door een **PTFE-buis** (de Bowden tube) naar de  [[Hotend|hotend]].

- **Voordelen:** een lichtere printkop, dus sneller bewegen met minder trillingen en _ringing_. De constructie is ook eenvoudig en goedkoop.
- **Nadelen:** meer en snellere **retraction** nodig (vaak 4-6 mm, tegenover 0,5-2 mm bij Direct Drive), meer kans op stringing en moeilijker met flexibel filament zoals TPU.
- **Aandachtspunten:** de buis moet goed vastzitten in de koppelingen (**PC4-M6** of **PC4-M10**). Speling of een kier aan de nozzlekant geeft verstoppingen en lekkage.
- **Alternatief:** bij  **[[Direct Drive|direct drive]]** zit de extruder op de printkop zelf. Dat geeft meer controle, maar ook meer bewegend gewicht.

**Waarom er meer retraction nodig is:** het filament drukt wat samen en heeft speling in de lange buis, als een soort veer. Bij het terugtrekken moet die speling eerst worden opgenomen voor de druk in de [[Nozzle]] daalt. Ook bij het versnellen en vertragen reageert de extrusie daardoor met vertraging. **Pressure Advance** (Klipper) of **Linear Advance** (Marlin) compenseert dat grotendeels.