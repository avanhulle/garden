---
title:
aliases:
topic: "[[3D Software]]"
draft: false
tags:
ref:
author:
---
**STEP** (_Standard for the Exchange of Product model data_, ISO 10303) is een neutraal bestandsformaat om **CAD-modellen** uit te wisselen tussen verschillende programma's. De extensie is `.step` of `.stp`.

- **Inhoud:** exacte geometrie (vlakken, randen, curves en volumes), geen driehoeken. Een cilinder blijft dus wiskundig een echte cilinder.
- **Extra informatie:** eenheden, assembly-structuur, namen van onderdelen en vaak ook kleuren.
- **Varianten:** AP203 (basisgeometrie), AP214 (onder meer kleuren en lagen) en AP242 (de recentste, die de twee vorige samenbrengt).
- **Gebruik:** uitwisseling tussen bijvoorbeeld Fusion, SolidWorks en FreeCAD, of een onderdeel laten frezen (CNC). Sommige [[Slicers|slicers]], zoals PrusaSlicer en [[Bambu Studio]], openen [[STEP]] rechtstreeks.
- **Beperking:** de ontwerpgeschiedenis (feature tree, parameters) gaat meestal verloren.

**Waarom het beter is dan [[STL]] om verder te ontwerpen:** STEP werkt met B-rep (_boundary representation_), dat de echte vlakken en randen bewaart. Daardoor kun je in CAD nog gaten aanpassen, randen afronden of vlakken verschuiven. Bij [[STL]] zijn er alleen nog driehoeken. ==🟡Bewaar je ontwerp daarom als [[STEP]] (of in het eigen CAD-formaat) en exporteer pas naar [[STL]] of [[3MF]]== om te printen.