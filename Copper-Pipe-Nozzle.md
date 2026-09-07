# Copper Pipe Nozzle

**Status:** Available in survival and creative play.

The Copper Pipe Nozzle attaches to a free [Copper Pipe](Copper-Pipe) face. It exchanges liquid with an adjacent container or acts as an atmospheric outlet.

## Crafting

| Output | Materials | Tools |
| --- | --- | --- |
| 1 Copper Pipe Nozzle | 1 copper plate and 1 tin or silver solder bar | Soldering iron and hammer |

## Container exchange

Against an unsealed liquid source or sink, the nozzle transfers liquid toward the lower-pressure side. An elevated or fuller container can feed a pipe, while a sufficiently pressurized pipe can fill a container.

Pointed into a natural level-7 liquid source, the nozzle becomes an infinite intake only when pipe pressure reaches -70 kPa or lower. The source block is not removed. This strong vacuum requirement sets a minimum automatic-water energy cost for the [Reciprocating Pump](Reciprocating-Pump).

A passive water column or tall run of empty pipes cannot generate this vacuum. Pump-driven suction must reach the nozzle, and lifting from below the pump still costs pressure. Priming suction is rebuilt after loading rather than taken from old saved pipe-pressure values.

Sealed barrels do not exchange liquid. Steam cannot enter an ordinary Vintage Story liquid container. A container with a different liquid does not mix with a filled pipe network.

## Air-facing behavior

| Direction | Liquid behavior |
| --- | --- |
| Side or down | Drains liquid out of the world. |
| Up | Keeps the pipe's normal 10 L and releases only overflow. |

Any air-facing nozzle vents steam only while the steam is above atmospheric pressure.

Sneak-right-clicking the nozzle with an empty hand removes and returns it. The exposed face becomes an open port.

## Related pages

- [Fluid Transport](Fluid-Transport)
- [Fluid Pressure](Fluid-Pressure)
- [Pipe Fittings](Pipe-Fittings)
- [Creative Pipe Source](Creative-Pipe-Source)
