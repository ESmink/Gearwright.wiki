# Small Flywheel

**Status:** Available.

The Small Flywheel is a 3-block-wide, 3-block-high, 1-block-thick mechanical-power block. Its E4 frame uses stripped oak supports, iron braces, eight straight timber arms, and eight hard-stone weights. Granite, andesite, basalt, and peridotite versions are craftable.

## Placement

Place the flywheel inline with a horizontal wooden axle. The placed controller is at the shaft, and the structure reserves all nine blocks around that shaft in its vertical plane. Placing on top of a floor automatically puts the shaft two blocks above that floor so the oak feet sit correctly. The connection axis follows a compatible neighbouring axle when one is present; otherwise it follows the direction the player is facing. Axles can connect to either end of the shaft.

The wheel is animated by Vintage Story's mechanical network angle. It therefore stays synchronized with connected axles, gears, and machines instead of running a separate cosmetic animation.

## Inertia

The wheel adds a stateful node to the vanilla mechanical network:

- While the network turns faster than the stored flywheel speed, the flywheel adds resistance and accelerates.
- When the network begins to slow, the flywheel returns torque and loses stored speed.
- Bearing drag slowly removes stored momentum.
- The flywheel cannot create power, overcome a sustained overload, or bridge a long calm.

Several flywheels can share a network. Each stores momentum independently and adds its own bearing loss. Looking at a placed flywheel shows its stored speed in rpm.

Changing the drivetrain topology is a current limitation. Adding or removing an
axle, gear, clutch, or other connected block makes Vintage Story rebuild or
merge mechanical networks. That transition can replace the network's current
speed abruptly even though the flywheel keeps its own stored-speed state. The
flywheel reliably buffers a power source becoming weaker or stopping while the
connected blocks remain in place; seamless momentum transfer across topology
changes is still under investigation.

## Crafting

The recipe uses eight matching hard-stone blocks, four iron plates, four stripped oak logs, and one wooden axle. The stone type determines the finished variant.

See [Rotational Power](Rotational-Power) for the rest of the drivetrain and [Power Control and Storage Mechanisms](Power-Control-and-Storage-Mechanisms) for the broader design direction.
