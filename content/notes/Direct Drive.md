---
aliases:
  - direct drive
title:
topic: "[[3D Printer]]"
draft: false
tags:
ref:
author:
---
Bij een **Direct Drive extruder** zit de aandrijfmotor met de tandwielen **op de printkop zelf**, vlak boven de [[Hotend]]. Het [[Filament]] legt dus maar een paar centimeter af tot aan de [[Nozzle]].

- **Voordelen:** nauwkeurige controle over de extrusie, korte **retraction** (meestal 0,5-2 mm), minder stringing en veel beter geschikt voor flexibel filament zoals TPU.
- **Nadelen:** een zwaardere printkop, wat bij hoge snelheden meer trillingen en _ringing_ kan geven. Het bouwvolume of de bereikbaarheid kan ook iets kleiner zijn.
- **Varianten:** _geared_ extruders (met overbrenging, vaak **dual gear**) geven meer grip en kracht met een kleine, lichte motor.
- **Ombouwen:** veel [[Bowden]]-printers kun je upgraden met een kit. Daarna moet je onder meer **E-steps** of **rotation_distance**, de retraction en **Pressure Advance** / **Linear Advance** opnieuw kalibreren.

**Waarom het nauwkeuriger is:** door de korte weg kan het filament nauwelijks samendrukken of speling opbouwen. Wat de motor doet, gebeurt vrijwel meteen aan de [[Nozzle]]. Moderne printers vangen het extra gewicht op met **input shaping**, dat de trillingen meet en compenseert.