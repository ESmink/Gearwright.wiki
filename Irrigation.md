# Crop Irrigation

Gearwright provides two pressure-driven ways to water farmland. Both draw liquid from the pipe that feeds them and find the first farmland block one to four blocks below each target position.

Use fresh water. Any other liquid can spray, but a planted crop exposed to it dies on its next growth step. Steam cannot irrigate.

## Choose a device

| Device | Best for | Full pressure | Maximum use | Coverage |
| --- | --- | ---: | ---: | --- |
| Steel Sprinkler | Wide fields | 100 kPa | 480 L/day | Circle with up to 4-block radius |
| Bronze Irrigator Pipe | Rows and low water towers | 20 kPa | 72 L/day per pipe | Three blocks across for each pipe in the run |

Both devices work below full pressure, with lower water use and a lower moisture target.

## Steel Sprinkler

Install a Steel Sprinkler on the bottom face of a Copper Pipe. Put the pipe one to four blocks above the farmland.

The sprinkler's reach changes in steps:

| Pressure at the sprinkler | Circular radius |
| ---: | ---: |
| Below 1 kPa | Off |
| 1–24 kPa | 1 block |
| 25–49 kPa | 2 blocks |
| 50–74 kPa | 3 blocks |
| 75 kPa or more | 4 blocks |

Its target moisture follows pressure up to 100 kPa. For example, 50 kPa gives a 50% moisture target; 100 kPa gives a 100% target. It does not remove moisture when farmland is already wetter than the target.

The sprinkler consumes 480 L/day at 100 kPa. Lower pressure reduces use, but not in direct proportion to pressure. Make sure the source can keep the local pipe filled or its pressure and reach will fall.

## Bronze Irrigator Pipe

Bronze Irrigator Pipes form straight horizontal runs and connect only at their ends. Place them while looking along the intended direction of the run.

Each pipe waters three positions:

- the farmland below the pipe;
- one farmland block on each side, perpendicular to the run.

At 20 kPa, each pipe uses 72 L/day and maintains up to 80% moisture. At lower pressure it uses less water and maintains a proportionally lower target. It never raises moisture above 80%.

### Ceiling supports

Irrigator Pipes must hang from solid ceiling blocks.

- A single pipe needs a solid block directly above it and shows two supports.
- In a longer run, ceiling-supported pipes may have no more than three consecutive unsupported pipes between or beyond them.
- Placement is refused if the run cannot satisfy that spacing.
- Removing a required ceiling block can make an existing pipe break off as an item.

The visible supports are arranged automatically. You do not craft or place them separately.

## Planning pressure

A filled vertical water column supplies about 9.8 kPa for each block of drop before pipe losses.

- About two to three blocks of drop can run a Bronze Irrigator Pipe at or near full output.
- A Steel Sprinkler needs roughly eight blocks of drop to reach its four-block radius and more than ten blocks for full output.

Treat these as starting points. A partly filled line, long route, active branches, or a source that cannot keep up will lower the pressure seen at the device. Look at the device's block information to check the actual value.
