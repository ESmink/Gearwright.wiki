# Pipes and Pressure

Copper Pipes store and move Vintage Story liquids. Each pipe holds up to 10 L. A connected network carries one content at a time.

For a complete first build, see [Build Your First Water Line](Getting-Started).

## Connect pipes

A newly placed Copper Pipe opens one port:

- place it normally to open toward the block you placed it against;
- hold sneak while placing to open the opposite face;
- use a wrench on any free pipe face to open or close that port.

When a new pipe opens toward an adjacent pipe, the adjacent pipe opens its matching face. Both touching ports must be open before content can pass between them.

Look at a pipe to see its open ports, content, stored amount, temperature, pressure, and status. The network refuses a placement or port change that would join two filled networks carrying different contents.

## Add and remove fittings

Hold the fitting and right-click a free, disconnected pipe face:

| Fitting | Where it fits | Use |
| --- | --- | --- |
| Plain glass | Any face | Shows the content level and movement inside the pipe. |
| Copper Pipe Nozzle | Any face | Exchanges liquid with an adjacent container or acts as an air outlet. |
| Steel Sprinkler | Bottom face only | Waters farmland below the pipe. |
| Copper plate flange | An open port facing air | Seals the outlet with a visible cap. |

Sneak-right-click a fitting with an empty hand to remove and recover it. The exposed face becomes an open port. Close it with a wrench if it should not connect or discharge.

## Fill from a container

Install a Copper Pipe Nozzle on the pipe face touching an unsealed liquid container. The nozzle transfers liquid automatically in the direction of lower pressure:

- an elevated or fuller container can fill the pipe;
- a pressurized pipe can fill an adjacent container;
- a sealed barrel does not exchange liquid;
- a container holding a different liquid does not mix with the network.

Place the container above the network to make a water tower. A filled vertical water column adds about 9.8 kPa for each block of drop. Water can then travel back upward elsewhere in the line, but not above the source's water level.

Partly filled pipes transmit pressure less effectively, so long lines may take time to fill and settle.

## Air outlets

An open port or Copper Pipe Nozzle facing air becomes an outlet.

- A side or bottom outlet drains liquid out of the world.
- A top outlet acts as an overflow. It keeps the 10 L that fit in the pipe and releases excess liquid.
- Close an unwanted open port with a wrench, or install a copper plate flange.

These outlets are useful for drains and overflow protection, but an accidental side or bottom outlet can empty a supply.

## Inspection windows

Install plain glass on a pipe face to see what is inside. The visible liquid level follows the amount stored in that pipe. Moving content scrolls in its direction of travel.

Inspection windows are useful at the source, before a branch, and beside an irrigation device. They do not change capacity or pressure.

## Steam

Gearwright steam uses the same pipe connections, but it is a gas rather than a Vintage Story liquid.

- Steam is available only from the Creative Pipe Source in this release.
- It cannot enter ordinary liquid containers or pass through irrigation devices.
- An air-facing outlet vents only steam above atmospheric pressure.
- The pipe model has no condensation, heat loss, or pressure damage yet.

Do not connect a steam-filled network to a liquid-filled network. The connection is refused until one side is empty.

## Unloaded chunks

If an open connection leads into an unloaded chunk, the connected network waits instead of discarding or moving content through the missing section. Load the connected pipe route again to resume simulation.
