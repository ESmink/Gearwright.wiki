# Fluid Transport

**Status:** Available.

Fluid transport covers the storage and movement of liquids and steam through readable pipe networks. It uses [Copper Pipes](Copper-Pipe), local pressure, per-face ports, visible contents, fittings, and a mechanically driven [Reciprocating Pump](Reciprocating-Pump).

## Network parts

- [Copper Pipe](Copper-Pipe) stores content and forms the network.
- [Copper Pipe Nozzle](Copper-Pipe-Nozzle) exchanges liquid with containers or the atmosphere.
- [Pipe Fittings](Pipe-Fittings) add inspection, sealing, and irrigation functions.
- [Creative Pipe Source](Creative-Pipe-Source) provides test liquids or steam at a selected pressure.
- [Reciprocating Pump](Reciprocating-Pump) draws liquid or steam in and pushes it toward the output.

## Network rules

A pipe network normally carries one content at a time. A connection that would join filled networks with different contents is refused. Copper Pipes have 10 L of nominal volume. Full liquid pipes carry flow through connected outlets; small retained excesses store compression and back-pressure. Compressed steam is measured in standard litres and is much more compressible than liquid.

Flow depends on local [Fluid Pressure](Fluid-Pressure), pipe filling, height, connected sources, and open outlets. Moving liquid can be seen through inspection windows and heard locally. The pump chamber also shows its stored content behind glass and turns hydraulic back-pressure into drivetrain resistance.

Open side or bottom ports discharge liquid. Open top ports retain the pipe's normal capacity and release overflow. Steam vents only above atmospheric pressure.

Listen within two blocks for flowing liquid and nozzle splashes. Sprinkler
spray and irrigator trickle reach five blocks so they remain audible below
overhead runs and across nearby crops. Their volume fades gently with distance.
The running sounds follow the current flow or pressure.
Pressure creaks begin after five seconds strictly above 500 kPa and can be heard
within five blocks. They stop when pressure returns to 500 kPa or below; brief
pressure spikes do not trigger them. Check the outlet and drive when they
occur. Pipes do not currently burst or take pressure damage.

Breaking a pump or pipe removes its moving parts and visible contents along with the block. Nearby terrain refreshes automatically, including across chunk borders, with a final refresh after pending terrain work finishes. Models also clear when their chunks unload.

## Uses and extensions

- [Crop Irrigation](Irrigation)
- [Steam and Heat](Steam-and-Heat)
- [Farming and Greenhouses](Farming-and-Greenhouses)
- [Material Handling](Material-Handling)
- [Automation and Control](Automation-and-Control)
