# Steam and Heat

Build a boiler to heat a greenhouse, cook meals or drive a shaft. Start with a kettle directly above a coal firebox or a liquid-fuel burner. The liquid burner takes biofuel from a bucket or pipe. [Liquid-fuel burner](Liquid-Fuel-Burner)

## Steam in pipes

[Copper Pipes](Copper-Pipe) can store and move Gearwright steam. Steam is measured in standard litres, becomes more pressurized when compressed or heated, and vents through air-facing openings only while above atmospheric pressure.

Use a wrench on a horizontal kettle face to cycle through casing, water intake and steam output. A single kettle can take fresh water on one face and deliver steam through another. Connect separate pipes. The water fitting has a hinge and the steam fitting has a dial. The [Creative Pipe Source](Creative-Pipe-Source) also supplies steam.

## Building the boiler

Place the first firebox with the service hatch facing you. Extend the firebox in a straight line or filled rectangle, up to eight blocks on each horizontal axis. The bank shares one hatch and one supply of fuel. Put one or two courses of matching kettles directly on the grates. A single kettle has one exhaust flue. A merged boiler has four open tubes running from the grate through the rounded roof. Each tube smokes when a firebox under its quarter is lit. An exposed lit grate smokes at its top.

Open the side-hinged hatch with an empty hand. Add coal or charcoal and hold a lit torch against the opening for two seconds. Close the hatch with an empty hand. The bank will keep burning until it runs through its fuel. A hopper over an exposed grate or a chute pointing into a free outer wall feeds the bank. Its fitting appears where the outlet meets the firebox. Open the hatch to inspect the number of burning grates, the fuel left on them and the pieces queued across the bank.

The steam outlet dial reads up to 400 kPa. With a connected pipe it shows that pipe’s gauge pressure. On a free outlet it indicates the fraction of the kettle’s reserve under its rated pressure. Look at the kettle for a numeric reading.

Each separate shallow copper kettle reaches boiling in about 0.6 game hours from a full 20 °C fill. A row of four makes up to 500 standard litres per game hour. A shallow 2×2 kettle takes two hours, produces 400 litres per hour, and holds 240 litres in reserve. Add a second course and the same four fires take 3.6 hours, produce 300 litres per hour, and hold 480 litres. A 350-litre-per-hour workshop can use that full reserve for about 9.6 hours before its demand overtakes production.

A shallow 2×2 copper boiler running at capacity on 20 °C water uses about one coal per firebox every two game days. A charged grate uses much less while banked. Ceramic cladding reduces fuel use and increases warm-up time. Riveted iron takes more fuel and works up to 320 kPa gauge, increasing reserve by 60% over copper. Copper and ceramic-clad kettles work up to 200 kPa gauge.

## Using steam

All kettles on a shared hearth feed the same manifold. Its working pressure follows the lowest-rated shell in the bank. An all-iron bank can use the full 320 kPa rating.

- Put a copper pipe in the wall or floor of a skylit greenhouse. Fit one plank for its frame and a second for the insulating boards that seal the room. From inside, place the radiator on the pipe face. Steam enters through the flat back, flows through four exchanger tubes and escapes through the room-facing grille while the heater draws steam. A steady supply adds up to 10 °C for crops, berry bushes, trees and bees in that room. Previously placed radiators keep their east-side connection. [Farming and Greenhouses](Farming-and-Greenhouses)
- Open a steam pipe toward any side or the bottom of the brick cooking station. Right-click the station from any face to open the firepit cooking window. Set down a pot for meals or place individual foods in the input. Right-click with a bowl to serve a finished meal. Steam leaves through the corner vent as food cooks. [Food and Processing](Food-and-Processing)
- The original two-block oscillating engine takes steam at the far end of the cylinder. A fully supplied module takes 100 standard litres per game hour. Existing installations keep working.

## Building a modular engine

Place a **metal crankshaft** in line with a wooden axle. Place a steam cylinder against either free horizontal side, with the shaft across its rod. Run a copper pipe to the square flange at the far end of the cylinder. The bronze exhaust lip on top vents spent steam. An empty shaft passes power straight through and rotates with the connected axles.

The cylinder sets the crank pin radius for that shaft block. Break and replace the cylinder to change the stroke. Add shaft blocks end to end to fit more cylinders. Neighboring pins are a quarter turn apart, which smooths the two power strokes per revolution. All pistons follow the actual shaft, including when it coasts or another machine turns it.

| Stroke | Piston travel in sixteenths of a block | Starting torque relative to standard | Light-load speed relative to standard |
| --- | ---: | ---: | ---: |
| Short | 3.6 | 0.70 | 1.40 |
| Standard | 5.2 | 1.00 | 1.00 |
| Long | 6.8 | 1.50 | 0.65 |

Bore and stroke can be chosen independently. At equal pressure a wide cylinder gives about 67% more force than a standard cylinder and needs about 67% more working steam per turn at the same fraction of its operating speed. A narrow bore takes about 57% of the standard working steam. A hot, standard bronze cylinder with a 200 kPa supply uses roughly 100 standard litres per game hour at half its light-load speed. Cold cylinders also draw steam to warm up. A stopped shaft takes a small amount to keep pressure at the piston.

Bronze warms fastest and uses up to 200 kPa gauge. Iron uses up to 320 kPa and takes more steam to warm. Ceramic-clad iron keeps the 320 kPa rating, takes longest to heat and loses the least heat between jobs. A high-pressure cylinder needs a boiler and piping that can supply that pressure.

**Parallel operation.** Give each cylinder a live steam feed for strong starts. One shallow copper kettle supplies up to 125 standard litres per game hour. Two standard cylinders doing sustained work can draw down its reserve.

**Compound operation.** Stand facing two neighboring cylinder inlets. Put the narrower cylinder on the left and the wider one on the right. Fit a compound steam receiver against the right inlet and feed fresh steam to the left. The first piston discharges into the receiver. The second spends that exhaust and vents it at its own lip. The receiver needs time to build pressure. Its stored steam and both cylinder temperatures survive a reload.

In a steady-load test at 200 kPa and half standard shaft speed, a warm standard-bore cylinder exhausting into a wide-bore cylinder used about 21% less fresh steam per unit of work at the pistons than a single standard cylinder. Both stages used standard strokes and bronze jackets. Cold starts, different loads and drivetrain losses change the result.

See [Power Control and Storage Mechanisms](Power-Control-and-Storage-Mechanisms), [Automation and Control](Automation-and-Control), and [Food and Processing](Food-and-Processing).
