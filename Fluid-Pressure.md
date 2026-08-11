# Fluid Pressure

**Status:** Available mechanic.

Gearwright reports pressure as gauge pressure in kilopascals (kPa). Pressure is local to each pipe or device rather than a single score shared by the entire network.

## Liquid pressure

Liquid pressure comes from fill level, connected sources or containers, nearby pipes, and height. A filled vertical water column contributes about 9.8 kPa per block of drop. A full pipe transmits pressure better than a nearly empty pipe.

An elevated container connected through a [Copper Pipe Nozzle](Copper-Pipe-Nozzle) can therefore feed lower pipes and push liquid upward elsewhere, but not above the source's liquid level without another pressure source.

## Steam pressure

Steam pressure rises as more standard litres are compressed into a [Copper Pipe](Copper-Pipe) and as temperature rises. Air-facing openings vent only steam above atmospheric pressure. See [Steam and Heat](Steam-and-Heat) for the wider technology direction.

## Pressure-dependent equipment

| Equipment or effect | Important pressure |
| --- | ---: |
| [Bronze Irrigator Pipe](Bronze-Irrigator-Pipe) | Full output at 20 kPa |
| [Steel Sprinkler](Steel-Sprinkler) | Reach increases at 1, 25, 50, and 75 kPa; full output at 100 kPa |
| Pipe warning creaks | Begin around 100 kPa |

Warning creaks do not indicate pressure damage in the current implementation.

## Related pages

- [Fluid Transport](Fluid-Transport)
- [Creative Pipe Source](Creative-Pipe-Source)
- [Crop Irrigation](Irrigation)
