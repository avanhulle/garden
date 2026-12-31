---
title:
aliases:
topic: "[[3D Software]]"
draft: false
tags:
ref:
author:
---
> - Oudste en meest gebruikte formaat.
> - Bevat geen kleurinformatie.
> - Moeilijk aanpasbaar.

**STL** (van _stereolithography_) is een bestandsformaat dat alleen het **oppervlak** van een 3D-model beschrijft, als een netwerk van driehoeken (mesh). Het is al tientallen jaren de standaard voor 3D-printen.

- **Inhoud:** per driehoek drie hoekpunten (X, Y, Z) en een normaalvector die aangeeft wat de buitenkant is.
- **Varianten:** ASCII (leesbare tekst, grote bestanden) en Binary (veel compacter, meestal de beste keuze).
- **Beperkingen:** ==🟡geen kleur of materiaal== in de standaard, en geen eenheden. Een model in inches kan dus 25,4 keer te klein worden ingelezen; [[Slicers]] gaan meestal uit van millimeters.
- **Gebruik:** je exporteert uit CAD (Fusion, FreeCAD, Tinkercad), opent het in een slicer (PrusaSlicer, Cura, [[Bambu Studio]]), en die maakt er G-code voor de printer van.
- **Alternatieven:** **[[3MF]]** bewaart ook eenheden, kleuren en printinstellingen. **[[STEP]]** is beter als je het ontwerp nog wilt bewerken.

**Waarom ronde vormen soms hoekig printen:** een curve wordt benaderd met platte driehoeken. Meer driehoeken (een fijnere export) geeft een gladder resultaat, maar ook een groter bestand. Voor een geslaagde print moet de mesh bovendien "watertight" zijn, dus zonder gaten.