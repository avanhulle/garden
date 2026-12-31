---
title:
aliases:
topic: "[[3D Software]]"
draft: false
tags:
ref:
author:
---
**3MF** (_3D Manufacturing Format_) is een modern bestandsformaat voor 3D-printen, ontwikkeld door het 3MF Consortium (onder meer Microsoft) als opvolger van STL. De extensie is `.3mf`.

- **Opbouw:** een ZIP-pakket met daarin vooral XML-bestanden. De geometrie is net als bij [[STL]] een mesh van driehoeken.
- **Extra informatie:** eenheden, kleuren, materialen, meerdere objecten met hun positie op het bed en een voorbeeldafbeelding.
- **Projectbestand:** [[Slicers]]  PrusaSlicer, [[Bambu Studio]] en OrcaSlicer bewaren er ook printinstellingen en supports in.
- **Voordelen:** kleiner dan [[STL]], geen verwarring over mm of inches en minder kans op fouten in de mesh.
- **Beperking:** instellingen van de ene slicer worden niet altijd door een andere overgenomen. Om een ontwerp verder te bewerken is [[STEP]] beter.

**Waarom het handiger is dan [[STL]]:** alles zit samen in één bestand, zodat je een print later exact kunt herhalen of delen. Wil je eens binnenin kijken, maak dan een kopie, verander de extensie naar `.zip` en pak die uit.

- Moderner formaat.
- Ondersteunt kleurinformatie.
- Wordt steeds populairder.