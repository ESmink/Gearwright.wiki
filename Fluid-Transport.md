# Fluid Transport

**Status:** Available foundation with planned extensions.

Fluid transport covers the storage and movement of liquids and steam through readable pipe networks. The current foundation uses [Copper Pipes](Copper-Pipe), local pressure, per-face ports, visible contents, and fittings. Future infrastructure may add valves, powered pumps, header controls, heated pipework, and machine interfaces.

## Network parts

- [Copper Pipe](Copper-Pipe) stores content and forms the network.
- [Copper Pipe Nozzle](Copper-Pipe-Nozzle) exchanges liquid with containers or the atmosphere.
- [Pipe Fittings](Pipe-Fittings) add inspection, sealing, and irrigation functions.
- [Creative Pipe Source](Creative-Pipe-Source) provides test liquids or steam at a selected pressure.

## Network rules

A pipe network normally carries one content at a time. A connection that would join filled networks with different contents is refused. Liquids are limited to 10 L per Copper Pipe, while compressed steam is measured in standard litres.

Flow depends on local [Fluid Pressure](Fluid-Pressure), pipe filling, height, connected sources, and open outlets. Moving liquid can be seen through inspection windows and heard locally.

Open side or bottom ports discharge liquid. Open top ports retain the pipe's normal capacity and release overflow. Steam vents only above atmospheric pressure.

## Uses and extensions

- [Crop Irrigation](Irrigation)
- [Steam and Heat](Steam-and-Heat)
- [Farming and Greenhouses](Farming-and-Greenhouses)
- [Material Handling](Material-Handling)
- [Automation and Control](Automation-and-Control)
