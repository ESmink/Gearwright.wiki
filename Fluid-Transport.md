# Fluid Transport

**Status:** Available.

Fluid transport covers the storage and movement of liquids and steam through readable pipe networks. It uses [Copper Pipes](Copper-Pipe), local pressure, per-face ports, visible contents, fittings, and a mechanically driven [Reciprocating Pump](Reciprocating-Pump). Future infrastructure may add header controls, heated pipework, and more machine interfaces.

## Network parts

- [Copper Pipe](Copper-Pipe) stores content and forms the network.
- [Copper Pipe Nozzle](Copper-Pipe-Nozzle) exchanges liquid with containers or the atmosphere.
- [Pipe Fittings](Pipe-Fittings) add inspection, sealing, and irrigation functions.
- [Creative Pipe Source](Creative-Pipe-Source) provides test liquids or steam at a selected pressure.
- [Reciprocating Pump](Reciprocating-Pump) draws and presses pipe contents from a changing piston volume.

## Network rules

A pipe network normally carries one content at a time. A connection that would join filled networks with different contents is refused. Copper Pipes have 10 L of nominal volume. Full liquid pipes carry flow through connected outlets; small retained excesses store compression and back-pressure. Compressed steam is measured in standard litres and is much more compressible than liquid.

Flow depends on local [Fluid Pressure](Fluid-Pressure), pipe filling, height, connected sources, and open outlets. Moving liquid can be seen through inspection windows and heard locally. The pump chamber also shows its stored content behind glass and turns hydraulic back-pressure into drivetrain resistance.

Open side or bottom ports discharge liquid. Open top ports retain the pipe's normal capacity and release overflow. Steam vents only above atmospheric pressure.

## Uses and extensions

- [Crop Irrigation](Irrigation)
- [Steam and Heat](Steam-and-Heat)
- [Farming and Greenhouses](Farming-and-Greenhouses)
- [Material Handling](Material-Handling)
- [Automation and Control](Automation-and-Control)
