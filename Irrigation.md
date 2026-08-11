# Crop Irrigation

**Status:** Available mechanic with planned farming extensions.

Gearwright irrigation uses fluid pressure to maintain farmland moisture. The two current devices share a pipe network but serve different field layouts.

## Irrigation equipment

| Device | Layout | Full pressure | Maximum use | Moisture limit |
| --- | --- | ---: | ---: | ---: |
| [Steel Sprinkler](Steel-Sprinkler) | Circular area up to 4 blocks in radius | 100 kPa | 480 L/day | 100% |
| [Bronze Irrigator Pipe](Bronze-Irrigator-Pipe) | Three crop rows beneath a straight run | 20 kPa | 72 L/day per pipe | 80% |

Both devices find the first farmland one to four blocks below each target. Lower pressure reduces output and the moisture target.

Fresh water raises moisture. Other liquids can pass through the irrigation calculation but mark exposed crops to die on their next growth step. Steam cannot irrigate.

## Related farming systems

Irrigation is one part of the broader [Farming and Greenhouses](Farming-and-Greenhouses) direction, alongside header-tank controls, powered pumps, greenhouse heating, vents, seed and fertilizer drills, and animal-feeding equipment.

## Related mechanics

- [Fluid Transport](Fluid-Transport)
- [Fluid Pressure](Fluid-Pressure)
- [Automation and Control](Automation-and-Control)
