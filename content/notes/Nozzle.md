---
aliases:
  - nozzle
title:
topic: "[[3D Printer]]"
draft: false
tags:
ref:
author:
---
## Wat
De **nozzle** is het verwisselbare spuitmondje onderaan de [[Hotend]] waar het gesmolten filament uit komt. Hij bepaalt mee de detailgraad en de printsnelheid.

## Diameter
- 0,2 mm nozzle: zeer fijne details, maar trage prints.
- 0,4 mm nozzle: standaardkeuze voor de meeste toepassingen.
- 0,6 mm of 0,8 mm nozzle: snellere prints, maar minder detail.
## Laaghoogte
- Messing (**brass**) : goedkoop, geleidt goed, slijt snel
- Vernikkeld messing
- Roestvrij staal (**stainless** steel): (onder meer voor voedselcontactonderdelen) en modellen met een **ruby** of **tungsten carbide** punt.
- Tool steel
- **Gehard staal**: (voor CF, GF en glow-in-the-dark)
- Vanadium-staal
	  
Voor standaard [[PLA]]-printing voldoet een messing nozzle uitstekend. Voor abrasieve materialen zijn geharde stalen varianten beter geschikt.

## Andere parameters
- **Laaghoogte:** vuistregel is ongeveer 25-75 % van de diameter, dus 0,1-0,3 mm bij 0,4 mm.
- **Draad en vorm:** onder meer **MK8**, **V6** en **Volcano**. Ze zijn niet allemaal uitwisselbaar, dus controleer wat jouw [[Hotend|hotend]] nodig heeft.
- **Problemen:** verstopping en slijtage. Een _[[Cold pull]]_ helpt vaak bij een verstopping.

## Tips
⚠️ Verwissel de nozzle volgens de handleiding, meestal op temperatuur. Hou het **heater block** tegen, forceer niet (de draad breekt of beschadigt snel) en pas op voor brandwonden. Pas na een andere diameter ook het profiel in de [[Slicers|slicer]] aan.

**Waarom een grotere nozzle sneller print:** er kan per seconde meer plastic door, met bredere lijnen en hogere lagen. De grens ligt dan bij de **max volumetric speed**: hoeveel mm³ per seconde je hotend kan smelten.

![[3d nozzels.png]]