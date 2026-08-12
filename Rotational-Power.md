# Rotational Power

**Status:** The Small Flywheel, controlled vanilla clutch, and Overrunning Transmission are available; other machinery on this page remains design direction.

Rotational power is the common drive system for Gearwright workshop machinery. Gearwright is intended to add understandable consumers, control equipment, and storage without replacing Vintage Story's axles, gears, windmills, water wheels, brakes, clutches, or transmissions.

See the Vintage Story Wiki's [mechanical power page](https://wiki.vintagestory.at/index.php/Mechanical_power) for the base game system.

## Available storage

The [Small Flywheel](Small-Flywheel) connects inline with a horizontal vanilla axle. It uses the vanilla network angle for animation and exchanges torque with that same network: it absorbs torque while speed rises, then returns stored momentum when wind, water, or another input falls away. An isolated flywheel keeps a one-node Vanilla network and automatically rejoins a compatible drivetrain after topology changes. Its 3x3x1 E4 model has an oak frame, iron eight-way hub and arm straps, and eight hard-stone weights.

## Machinery

Possible rotational consumers include pottery wheels, lathes, frame saws, rolling mills, drawbenches, ropewalks, presses, pumps, bellows, conveyors, and survey drills. Their motion and working state should remain visible in the world.

See [Workshop Machines](Workshop-Machines), [Material Handling](Material-Handling), and [Tools and Components](Tools-and-Components).

## Control and storage

Gearwright takes control of the vanilla clutch and its adjacent transmission without changing their item or block codes. The shafts on the two transmission ends remain separate vanilla mechanical networks at all times. Engaging the clutch makes a server-authoritative coupling solver exchange rotation between those two networks until their local shaft speeds agree; disengaging it stops that exchange. The operation does not merge, split, or rebuild either network, so changing the clutch state does not discard a network's speed.

This is the first test boundary. It currently treats the two clutch terminals as equal inertia. Synchronization remains bounded, but larger speed differences close faster than small differences. Component-specific network inertia, torque-capacity limits, clutch slip, and a one-block flywheel for small branches remain later work.

The [Overrunning Transmission](Overrunning-Transmission) uses the same permanent two-network boundary without a control lever. It couples only while its marked input leads the output in the allowed direction. A faster output, stopped input, or reversed input freewheels, preventing an unreliable source from becoming a load on a shared workshop shaft.

The remaining design space includes governors, automatic clutch controls, brakes, reversing gears, fixed-ratio transmissions, trip mechanisms, and load-priority controls. These are covered in [Automation and Control](Automation-and-Control) and the detailed [Power Control and Storage research](Power-Control-and-Storage-Mechanisms).

## Steam conversion

A large late-game engine may convert steam into rotation. Steam is primarily a heat-transfer technology, so a small cheap steam-to-rotation block is outside the intended direction. See [Steam and Heat](Steam-and-Heat).
