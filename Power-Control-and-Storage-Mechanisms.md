# Power Control and Storage Mechanisms

This page combines implemented mechanisms and design research. The [Small Flywheel](Small-Flywheel), controlled vanilla clutch/transmission behavior, and [Overrunning Transmission](Overrunning-Transmission) are available; the other mechanisms described here remain proposals.

For shorter system overviews, see [Rotational Power](Rotational-Power), [Automation and Control](Automation-and-Control), and [Steam and Heat](Steam-and-Heat).

Vanilla Vintage Story already has manual brakes and clutches. Its large wooden gear can combine torque from several inputs, with the fastest input setting the resulting speed. Gearwright now keeps the two ends of every vanilla transmission in separate vanilla mechanical networks and uses the adjacent vanilla clutch to enable or disable a scripted coupling between them. This avoids the destructive network merge/split lifecycle while preserving the familiar blocks and renderer. See the Vintage Story Wiki's [mechanical power overview](https://wiki.vintagestory.at/Mechanical_Power) for the current baseline.

## Experimental controlled clutch

The current test implementation preserves the vanilla transmission and clutch asset codes, shapes, recipes, rendering, and persisted engaged state. It changes their mechanical behavior:

- Each transmission end attaches to its neighboring vanilla shaft network through a separate terminal node.
- The transmission block itself never becomes a through-node, so engaging or disengaging the clutch cannot merge or split the two networks.
- While engaged, a server-authoritative solver applies equal-and-opposite speed changes at a bounded rate until the local shaft speeds agree. Its correction rate rises with the speed difference, so a large mismatch closes more aggressively than a small one.
- While disengaged, neither side exchanges rotation through the transmission; both networks continue to exist and simulate independently.
- If another mechanical path already connects the two ends, the clutch reports that it is bypassed rather than trying to couple one network to itself.

This stage deliberately uses equal terminal inertia. It does not yet calculate inertia from every component in a network, cap transferable torque, simulate clutch slip, or add a one-block flywheel for small isolated branches. Those choices follow the in-game test of the permanent network boundary.

No clutch, governor, gearbox, or brake can replace missing energy. A clutch can disconnect a weak source, a gearbox can exchange speed for torque, and a governor can reduce excess input. Only a storage mechanism can keep a machine running after every source has stopped.

## Recommended block set

| Mechanism | Main use | Technology fit | Suggested place |
| --- | --- | --- | --- |
| Overrunning ratchet coupling | Isolate a stopped, reversed, or slower input | Simple iron, spring, and pawl mechanism | Core block |
| Flywheel assembly | Smooth short interruptions and piston strokes | Standard mill and steam-engine equipment | Core block |
| Centrifugal clutch | Start and stop a machine branch at a set speed | Fully mechanical, documented in the nineteenth century | Core control block |
| Flyball governor | Sense shaft speed and operate a throttle, clutch, or brake | Common steam-age control | Core control block |
| Priority clutch bank | Shed non-critical loads as the shaft slows | Governor, cams, rods, and ordinary clutches | Core control block |
| Spring-applied trip brake | Stop a branch after loss of control or an unsafe condition | Weights, springs, friction lining, and a latch | Core safety block |
| Slip clutch or shear coupling | Protect a drivetrain from a jam | Simple replaceable or adjustable parts | Core safety block |
| Variable-ratio friction drive | Trade torque and speed as the input changes | Late-nineteenth-century cones, belts, and friction wheels | Later control block |
| Weight-storage drum | Store power for longer than a flywheel at the cost of height | Clock, hoist, and windlass technology | Early-to-middle storage |
| Weighted hydraulic accumulator | Store substantial power and deliver it on demand | Victorian hydraulic machinery | Large late workshop system |
| Mainspring control motor | Move a valve, latch, or brake after shaft power is gone | Clockmaking technology | Control power, not machine power |
| Steam accumulator | Buffer steam demand rather than shaft rotation | Large late steam equipment | Optional thermal storage |

## Unreliable or mismatched inputs

### Overrunning ratchet coupling

**Implemented as the [Overrunning Transmission](Overrunning-Transmission).**

This is the best direct answer when an input stops or turns more slowly than the workshop shaft. A ratchet-and-pawl freewheel transmits torque in one direction, but lets the output overrun the input. More refined roller and sprag clutches do the same job, but a visible pawl is easier to build, animate, and understand at Gearwright's technology level. A [NASA description of a non-backdriveable freewheeling coupling](https://ntrs.nasa.gov/citations/19870007604) states the useful behavior directly: it transmits rotary force in one direction, disengages when the input stops, and prevents the output from back-driving the input. The Smithsonian's [Van Anden velocipede](https://americanhistory.si.edu/collections/object/nmah_843309) had a ratchet freewheel in its front hub in 1869, placing the simple form comfortably within the period.

Current behavior:

- The block has a marked input, output, and allowed direction.
- It locks when the input tries to turn the output faster in the allowed direction.
- It freewheels when the output is already faster, the input stops, or the input reverses.
- It adds a small resistance while locked and a smaller bearing loss while freewheeling.
- A visible pawl and a restrained click make its state readable. The sound should fade at high speed rather than become noise.
- It does not preserve speed. A workshop still needs storage if all useful inputs disappear.

Place one between each unreliable source and the large gear that merges the sources. A windmill that falls below the shared shaft speed then drops out instead of becoming a load. Sources at nearly the same speed may share load; a much faster source carries it until the others catch up.

A one-way coupling also belongs between a steam engine and a buffered workshop shaft. It prevents a coasting flywheel or another prime mover from forcing a stalled engine and feed pump backward.

### Centrifugal clutch

A centrifugal clutch can keep a branch disconnected until its input reaches a useful minimum speed. Weights move outward as speed rises and press friction surfaces together. When speed falls, springs release them. Thomas Weston's 1879 [automatic friction-brake clutch patent](https://patents.google.com/patent/US212337A/en) describes centrifugal weights operating friction disks as either a clutch or a brake.

This would let a quern, pump, or conveyor start automatically when enough speed is available and disconnect before it drags the entire network to a stall. It should have an adjustable engagement speed and a small difference between engagement and release speeds so it does not chatter at the threshold.

This clutch is not a substitute for an overrunning coupling. A friction clutch can slip and heat when its output is driven faster by another source. The overrunning coupling handles speed mismatch; the centrifugal clutch decides whether a branch should run.

### Fast-and-loose pulley

If Gearwright adds belt drives, a fast-and-loose pulley is a readable alternative to a boxed clutch. One pulley is fixed to the machine shaft and the adjacent pulley spins freely. A fork shifts the moving belt between them. The [Smithsonian's countershaft and belt shifter](https://www.si.edu/object/counter-shaft-and-belt-shifter%3Anmah_845995) documents how early shops distributed one source through line shafts, countershafts, leather belts, and stepped pulleys. The [Lowell National Historical Park overview](https://www.nps.gov/lowe/learn/photosmultimedia/mill_power_drives.htm) describes the nineteenth-century move from geared mill shafts to faster and more forgiving leather belting.

A trip rod, float, governor, or cam could operate the shifter. This makes a good physical model for automatic machine isolation, but it should wait until belts have uses beyond acting as a single clutch recipe.

### Variable-ratio friction drive

If the source slows but still has enough power, a transmission can trade available torque and speed to keep a branch useful. Opposed cone pulleys can change the effective belt diameters, while a friction wheel moved across a disk can vary ratio continuously and reverse on the other side of the centre. An 1895 [variable-speed friction-gear patent](https://patents.google.com/patent/US546060A/en) used adjustable concave and convex pulleys with a belt between them.

A flyball linkage could adjust the ratio as output speed changes. This should be a later, expensive control block: it needs a limited ratio range, friction loss, belt or lining wear, and a maximum transmitted torque. It can hold a target output only while the source has enough power somewhere in its ratio range. When total power is inadequate, it must slow down or shed load rather than invent torque.

## Power storage

### Flywheel assembly

Gearwright now implements the compact E4 [Small Flywheel](Small-Flywheel) as the first version of this mechanism. It uses the vanilla mechanical network and buffers short interruptions. Overspeed damage, housings, and larger flywheel assemblies remain design work.

A flywheel stores kinetic energy in a rotating mass. Adding torque accelerates it; drawing torque slows it. Stored energy follows `E = 1/2 Iω²`, so speed matters strongly. The US Department of Energy's [energy-storage roadmap](https://www.energy.gov/sites/prod/files/2020/12/f81/Energy%20Storage%20Grand%20Challenge%20Roadmap.pdf) notes that flywheels respond quickly and have long cycle life, but are heavy, self-discharge through losses, and need containment for safety. Historic stationary steam engines used the same basic wheel without modern motors or vacuum housings.

For Gearwright, a flywheel should:

- absorb surplus torque while the connected shaft accelerates;
- return that energy when source torque falls below load;
- lose speed gradually to bearings and connected machinery;
- expose states such as **charging**, **steady**, **coasting**, **empty**, and **overspeed**;
- have a material-dependent safe speed and a protective housing or guard;
- add inertia and bearing loss even when it is not doing useful work.

It should bridge gusts, water-flow changes, clutch shifts, and machine strokes. It should not run a workshop through a long calm unless it is physically enormous. A fixed-duration or fixed-speed output would hide the mechanism and imply energy from nowhere.

A steam engine needs a flywheel even when the workshop has separate storage. A single piston produces uneven torque and has dead-centre positions where piston force cannot turn the crank. A period engineering text, [*Farm Motors: Steam and Gas Engines*](https://upload.wikimedia.org/wikipedia/commons/5/5c/Farm_motors%2C_steam_and_gas_engines_%28IA_farmmotorssteamg00pott%29.pdf), describes the flywheel as making rotation more uniform and carrying the engine over dead centre.

### Weight-storage drum

A powered windlass raises a weight. A ratchet holds it, and controlled descent returns power through a drum and gear train. Weight-driven clocks prove that the materials and mechanisms are much older than the steam age; this 1849 [Smithsonian weight-driven clock](https://americanhistory.si.edu/collections/object/nmah_852073) retains its weight, pulley, and winding crank.

This option has useful building costs:

- capacity grows with weight and available drop height;
- maximum torque depends on weight and drum radius;
- a governor or escapement limits discharge speed;
- the hanging weight gives a clear charge indicator;
- a brake and ratchet must catch the load when output disconnects;
- a broken chain or overspeeding weight is an obvious hazard.

It suits a tall mill, mine headframe, or clock tower. It should have separate winding and output shafts, each with one-way control, so the simulation never invents a simultaneous charge-and-discharge loop.

### Weighted hydraulic accumulator

A pump forces water into a cylinder beneath a heavily loaded ram. The raised ram stores energy and maintains pressure; releasing water through a hydraulic motor or piston returns work. Tower Bridge explains how its steam engines pumped water into six accumulators, which later supplied high-pressure water to engines that turned the bridge cogs: [How does Tower Bridge work?](https://www.towerbridge.org.uk/stories/how-does-tower-bridge-work). The Science Museum Group also holds a 1900 [Armstrong-type accumulator model with trip gear](https://collection.sciencemuseumgroup.org.uk/objects/co58732/hydraulic-accumulator-1900).

This is the best mundane long-buffer candidate. It should be a visible multiblock with a pump, weighted cylinder, valves, pressure pipe, and rotary or reciprocating output engine. Its ram height shows charge. It costs metal, seals, clean working fluid, and floor space, and it loses energy in the pump, valves, and output motor.

The pump technology can be shared with boiler-feed machinery, but the fluids should not be interchangeable by default. A closed hydraulic power circuit and boiler feedwater have different jobs, contamination risks, and pressure behavior.

### Mainspring control motor

Coiled springs made clocks compact and portable from the fifteenth century onward, according to the Smithsonian's [history of wagon-spring clocks](https://americanhistory.si.edu/collections/nmah_852086). A large spring barrel is plausible, but its best role is control power: winding a trip latch, closing a valve, or applying a brake after the main shaft has stopped.

It should not be a compact workshop battery. Spring steel is expensive, delivered torque changes as the spring unwinds, and a broken spring should need repair. A small reserve measured in control actions rather than machine-work seconds would give it a distinct purpose.

### Storage options to defer

- **Compressed-air receiver:** late-nineteenth-century industry used compressed-air machinery; the National Park Service documents [compressed-air mining machines patented in 1877](https://home.nps.gov/neri/learn/historyculture/kaymoor-coal-mining-methods-at-kaymoor.htm). A compressor, receiver, and air motor could store workshop power, but leaks, heat loss, and pressure-vessel safety overlap heavily with hydraulics and steam. It becomes worthwhile if pneumatic drills, hammers, or controls are also planned.
- **Pumped header pond:** pumping water uphill and later running it through a waterwheel is simple and easy to read, but it is a landscape-scale system rather than a gear block. It may be valuable for settlements with enough vertical space.
- **Steam accumulator:** this stores hot pressurised water and releases flash steam during peak demand. Spirax Sarco's [steam accumulator guide](https://www.spiraxsarco.com/learn-about-steam/the-boiler-house/steam-accumulators) describes it as accepting surplus steam at low demand and releasing steam when demand exceeds boiler capacity. It fits Gearwright's heat-transfer systems and could buffer a steam engine, but it is thermal storage, not direct shaft storage.

## Automatic brakes, clutches, and trips

### Flyball governor

A flyball governor is a speed sensor with mechanical output. Rotating weights move outward and shift a sleeve or lever. That motion can partly close a steam throttle, move a clutch, or trigger a brake. An 1844–45 [Siemens and Woods steam-engine governor](https://collection.sciencemuseumgroup.org.uk/objects/co51286/governor-for-steam-engines) used rotating weights and a friction mechanism to regulate the engine throttle.

The governor should normally regulate the source instead of wasting energy in a brake. At low speed it can ask for full steam or water flow; above the target it reduces admission. If the source is already fully open and the shaft is still slow, the governor cannot help. An emergency overspeed trip can apply a brake or open the main clutch at a second, higher threshold.

### Spring-applied brake and trip clutch

The safe default states should be **brake applied** and **clutch open**. A spring or hanging weight supplies the movement. A latch, control rod, or rotating governor holds the normal running state. Loss of the control signal then stops or isolates the machine without needing a player or electrical power.

This brake belongs on a dangerous machine branch, not necessarily on the shared storage shaft. Applying it to the main flywheel every time wind drops would deliberately throw away the stored energy.

A general trip input would let one clutch or brake respond to several mundane sensors:

| Sensor | Mechanical signal | Example use |
| --- | --- | --- |
| Flyball governor | Shaft above or below a set speed | Engage at working speed; trip on overspeed |
| Float and lever | Tank, boiler, or hopper level | Start a pump; stop a dry machine |
| Pressure diaphragm or bellows | Steam, water, or air pressure | Open a relief path; isolate an engine |
| Weighted hopper plate | Material present or bin full | Pause a feeder or conveyor |
| Tension rod or trip rope | Belt break, jam, or remote stop | Drop a latch immediately |
| Cam drum or escapement | Counted turns or elapsed steps | Run a batch for a fixed cycle |
| Fusible link | Excess temperature | One-shot fire or boiler trip |

Critical trips should latch and require a deliberate reset after the hazard is cleared. Routine controls such as a full hopper or low working pressure may reset automatically with a short delay. This avoids rapid on-off oscillation.

### Priority clutch bank

One governor can shed loads in stages as the shared shaft slows. The lowest-priority clutch opens first, then the next, leaving a feed pump, cooling pump, or other critical branch connected. As speed recovers, branches reconnect in the opposite order with separate restart thresholds. Edward Huber's 1896 [centrifugal governor patent](https://patents.google.com/patent/US553852A/en) automatically engaged a threshing-machine feeder only after the driven pulley reached its set speed and disengaged it below that speed.

This block would solve many unattended low-power cases without storage. It should expose two or three clearly numbered branch outputs, a target speed, and a restart delay. It does not keep every machine at full speed; it preserves the most important work by stopping less important work.

### Slip clutch and shear coupling

A spring-loaded friction clutch slips above its torque setting. It protects shafts from a jam and can recover automatically, but converts excess power to heat and wear. A shear pin is cheaper and clearer: it breaks as a mechanical fuse, fully disconnects the branch, and must be replaced. [Machine Design's overview of torque limiters](https://www.machinedesign.com/automation-iiot/article/21827195/torque-limiters-tame-overloads) compares shear pins, friction limiters, and detent mechanisms.

Both are useful:

- use a slip clutch where brief, routine jams are expected;
- use a shear coupling where continued slipping would be dangerous or hide a serious fault;
- never let a replacement pin of arbitrary material silently change the trip threshold.

## Rotation from a steam engine

A future workshop steam engine needs more than a boiler and an output axle. A readable minimum system is:

`water tank -> feed pump and check valve -> boiler -> throttle -> cylinder and crank -> flywheel -> automatic coupling -> workshop shaft`

A governor reads engine speed and moves the throttle. Separate safety devices watch water level and pressure. Exhaust either vents or enters a later condenser and condensate-return system.

### Boiler-feed choices

The feed device must push water against boiler pressure. A plain elevated tank can prefill a cold boiler, but it cannot remain the only feed once the boiler is pressurised.

| Feed method | Advantage | Cost or failure case |
| --- | --- | --- |
| Crank- or eccentric-driven feed pump | Cheap, visible, and proportional to engine turns | Cannot feed while the engine is stopped; needs a prefilled boiler and water reserve for startup |
| Independent steam feed pump | Continues feeding while the main engine is stopped or its clutch is open | Consumes steam and adds another reciprocating machine |
| Live-steam injector | Compact and has no rotating drive train | Consumes steam, needs suitable pressure and water conditions, and is less obvious to players |

Henry Worthington developed an independent direct-acting feed pump because a main engine that idled could no longer maintain boiler water. ASME's [history of the Worthington pump](https://www.asme.org/wwwasmeorg/media/resourcefiles/aboutasme/who%20we%20are/engineering%20history/landmarks/final-mariners-asme-brochure-red.pdf) dates the first version to 1840 and explains that a steam piston and water-pump piston shared a rod. Henri Giffard's live-steam injector is also period-appropriate; the Science Museum Group dates its [sectioned Giffard injector](https://collection.sciencemuseumgroup.org.uk/objects/co206321/giffard-live-steam-injector) to 1858.

The first implementation should use the shaft-driven pump because it makes the parasitic power cost visible. The boiler must be filled before lighting, and its normal water reserve must carry it until the engine and pump are turning. The independent pump and injector can be later upgrades that solve the cold-start and stopped-engine cases in different ways.

### Engine-side rotation blocks

- **Crank, connecting rod, and valve gear:** convert piston motion to rotation and time steam admission. A simple single-cylinder engine can stop on dead centre. A starting lever, barring wheel, or two cylinders at different crank angles prevents a random-looking refusal to start.
- **Engine flywheel:** smooths each stroke and carries the crank through dead centre. This is part of a functioning piston engine, not an optional high-capacity storage upgrade.
- **Governor and throttle:** hold a selected no-load or working speed by reducing steam admission when speed rises. They cannot compensate for inadequate boiler pressure.
- **Automatic output coupling:** a centrifugal clutch waits until the engine has a stable speed; an overrunning stage then prevents the workshop shaft from back-driving a slow or stopped engine.
- **Torque trip:** disconnects the engine on a seized output so the throttle can close instead of feeding a stalled cylinder indefinitely.
- **Lubricator and drain:** create visible maintenance and deal with bearing friction and condensate rather than treating the engine as a sealed power block.

### Unattended water and pressure control

A normal-level float may start the feed pump or open its control valve. A separate low-water trip should close the fire's air damper, close the steam stop valve, and open the engine clutch. A 1874 [automatic boiler-feed regulator patent](https://patents.google.com/patent/US149011A/en) used a float and steam-operated plunger to run a feed pump as the water fell.

Low water must remain a serious latched fault. The National Board's [low-water cutoff guidance](https://www.nationalboard.org/index.aspx?ID=380&pageID=164) requires automatic fuel cutoff at the bottom of the visible gauge range and regular testing. It also notes that solid fuel retains heat after airflow is cut, so closing a damper is not an instant cure. The engine should enter a cooling state and refuse an automatic restart until water and temperature are safe.

A pressure relief valve remains independent of the governor and clutch. A fusible plug can be a final, consumable defence: the Science Museum Group's [1862 fusible plug](https://collection.sciencemuseumgroup.org.uk/objects/co8624232/fusible-plug-for-preventing-boiler-explosions) melts when exposed by low water and vents steam into the firebox. It should not replace the level gauge, float control, relief valve, or normal maintenance.

Useful machine states include **cold**, **heating**, **ready**, **starting**, **running**, **water feed blocked**, **steam starved**, **output overloaded**, **overspeed trip**, and **low-water trip**. Each state should be visible on the machine and have a stable status code for automation.

## Lore-native options

These are speculative uses of established Vintage Story materials, not claims about canon.

### Temporal inertia regulator

The [Temporal gear](https://wiki.vintagestory.at/Spawn_points) description says it maintains a constant level of inertia even when resisted. A rare late-game regulator could therefore resist changes in shaft speed much more strongly than a mundane flywheel.

It should not be an infinite motor. It would not start a stationary shaft and would never return more energy than the network previously put into it. Possible costs are temporal instability, a limited safe torque, loss of alignment, or consumption of the gear after severe overload. Its advantage is compact regulation, not free power.

### Resonant governor and trip latch

Vintage Story has Jonas parts named a finely balanced oscillator and a consummately crafted gearbox; the [Jonas parts page](https://wiki.vintagestory.at/Jonas_part) lists both. A salvaged resonant governor could detect a narrower speed band than a flyball governor and operate a clutch only while a machine is correctly tuned. A Jonas trip latch could remember an overspeed or low-water fault after the rest of the mechanism stops.

These parts suit precision controls, emergency latches, and late upgrades. Using them as generic power sources would erase the need for wind, water, steam, and storage.

## Suggested development order

1. Add the overrunning ratchet coupling so weak inputs and coasting outputs can be isolated.
2. Add real shaft inertia and a guarded flywheel with charge, coast, and overspeed states.
3. Add the flyball governor, centrifugal clutch, priority clutch bank, spring-applied brake, and a small set of mechanical trip inputs.
4. Build any rotational steam engine around a feed pump, check valve, engine flywheel, governor, output coupling, relief valve, and latched low-water trip.
5. Add the weight-storage drum for longer low-technology backup, then consider a variable-ratio friction drive.
6. Add weighted hydraulic and steam accumulators only when pipes, valves, pumps, and pressure have enough other uses to justify the larger system.

This order solves the immediate wind and water problems with mechanisms that remain useful when steam rotation arrives.
