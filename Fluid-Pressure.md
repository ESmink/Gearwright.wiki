# Fluid Pressure

**Status:** Available mechanic.

Pressure is shown in kilopascals (kPa), measured relative to the surrounding air. Positive pressure pushes contents out; negative pressure indicates suction. Each pipe or device has its own pressure.

## Liquid and height

Liquid flows toward lower pressure and downhill. A filled water column adds about 9.8 kPa for each block of drop. An elevated container can feed lower equipment, but lifting liquid above the source level requires a pump.

Each [Copper Pipe](Copper-Pipe) holds 10 L before compression. Full pipes can still carry flow when there is an open route onward. Blocking that route traps liquid and raises pressure; adding more power does not create an outlet.

A [Reciprocating Pump](Reciprocating-Pump) supplies the suction needed to draw from a natural source. A tall empty pipe run cannot draw source water on its own. Each block of lift costs pressure, so keep the intake short and the source close.

## Steam

Steam compresses much more easily than liquid. Its pressure rises with the amount stored and its temperature. It flows toward lower pressure, and openings to air vent steam above atmospheric pressure.

Steam is measured in standard litres: a pipe may contain more than 10 standard litres when the gas is compressed. See [Steam and Heat](Steam-and-Heat).

## Improving delivery

Shorter pipes and smaller lifts leave more pressure available at the destination. A faster piston pump also needs enough supply to fill its chamber; increasing shaft speed alone may not increase delivery.

Side and downward openings drain liquid. Upward openings keep the pipe's normal capacity and release overflow. Close unused ports and check that the intended outlet can accept the contents.

A line crossing an unloaded area pauses until the route is loaded again. Very large connected systems are limited to 4096 pipes and active pump chambers; divide larger installations into separate lines.

## Equipment pressure

| Equipment or effect | Pressure |
| --- | ---: |
| [Bronze Irrigator Pipe](Bronze-Irrigator-Pipe) | Full output at 20 kPa |
| [Steel Sprinkler](Steel-Sprinkler) | Reach increases at 1, 25, 50 and 75 kPa; full output at 100 kPa |
| Natural-source nozzle intake | Requires -70 kPa or lower |
| Pipe warning creaks | Begin after five seconds strictly above 500 kPa; strongest at 2000 kPa |

Creaking indicates sustained high pressure and can be heard within five blocks.
It stops when pressure falls to 500 kPa or below. Creaks are spaced at least
20 seconds apart and much farther apart near the onset pressure. Brief pressure spikes do not
trigger it; ordinary low-pressure flow has only a water sound. Check the outlet
and drive when creaking occurs. Pipes do not currently take pressure damage.

## Related pages

- [Fluid Transport](Fluid-Transport)
- [Copper Pipe Nozzle](Copper-Pipe-Nozzle)
- [Crop Irrigation](Irrigation)
