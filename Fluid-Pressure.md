# Fluid Pressure

**Status:** Available mechanic.

Gearwright reports pressure as gauge pressure in kilopascals (kPa). Pressure is local to each pipe or device rather than a single score shared by the entire network.

## Liquid pressure

Liquid moves according to local pressure and height. A filled vertical water column contributes about 9.8 kPa per block of drop. Gravity can feed a lower machine; a pump can overcome that head to lift liquid.

Each Copper Pipe has 10 L of nominal volume. Full pipes can receive and discharge liquid during the same simulation step, so a pump can push through a flooded line. Flow still passes through connected edges and loses pressure along the route. Small amounts above nominal volume store compression: 1% excess develops about 1500 kPa above the full-pipe baseline. A sealed line retains its contents and builds back-pressure; increasing pump pressure cannot create an outlet.

Partly filled pipes pool liquid under gravity and can carry pump suction through their empty space. Available liquid advances through the run as it primes.

An elevated container connected through a [Copper Pipe Nozzle](Copper-Pipe-Nozzle) can therefore feed lower pipes and push liquid upward elsewhere, but not above the source's liquid level without another pressure source.

Empty pipes retain a small pooling bias, at most -0.35 kPa. This is not powered suction, and adding pipes above a liquid column does not amplify it. Elevation alone cannot reach the -70 kPa vacuum required for natural-source extraction. A reciprocating pump supplies that vacuum; each block of lift from a lower source still costs about 9.8 kPa. Gravity continues to help downhill flow.

Driven suction is rebuilt from pump operation after a world loads. Stored contents are preserved, but an old negative pressure cache cannot keep an unpowered intake running.

## Steam pressure

Steam pressure rises as more standard litres are compressed into a [Copper Pipe](Copper-Pipe) and as temperature rises. Gas is much more compressible than liquid. It flows down pressure differences and does not use the liquid gravity head, so tall gas runs do not behave like water columns. Air-facing openings vent only steam above atmospheric pressure. See [Steam and Heat](Steam-and-Heat) for the wider technology direction.

## Flow rate

Liquid pipe connections pass up to 8 L/s for each kPa of pressure difference; gas connections pass up to 1.6 standard L/s per kPa. Reciprocating pump intakes, natural intakes and liquid-container connections use the same conductance. The pump discharge valve retains 2 L/s per kPa for liquid and 0.4 standard L/s per kPa for gas. Each connection in a run uses part of the available pressure, so shorter runs deliver more at the same source pressure.

Air outlets pass 1 L/s per kPa above their opening threshold. Side and downward liquid openings also have an 8 L/s baseline when local gauge pressure is zero. Upward openings release overflow, and gases vent only above atmospheric pressure. Actual delivery is limited by available contents and the connected supply. A piston pump also remains limited by its stroke speed and how much liquid reaches its chamber.

## Simulation and saved worlds

The server balances connected pipe contents, active pump chambers and open boundaries every 20 ms. Liquid and heat cross actual connections; contents are not moved directly to a distant empty pipe. Side and downward air openings drain liquid, while upward openings release only liquid above the brim. Gases vent toward atmospheric pressure.

Topology discovery is cached and visible state updates are limited to 10 Hz. A component waits when a connected chunk is unavailable or a pipe has an unsupported saved state. A component that cannot settle within the work limit retries after a delay. The solver supports up to 4096 pipe and active pump cells per component.

Existing liquid litres, gas standard litres, temperatures and unknown save fields keep their meanings. Compression does not trim stored excess, and saved pressure is recalculated from the retained contents.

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
