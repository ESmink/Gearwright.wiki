# Pipes, Steam, and Sprinklers

Gearwright pipes store and move their contents. They work with Vintage Story liquids and with Gearwright steam. Steam uses the same network and pressure solver, but it is not a Vintage Story liquid: it has no bucket, open-barrel, or ordinary liquid-container form.

## Parts

- **Copper Pipe:** stores content and connects to adjacent pipes or pipe sources.
- **Glass window:** replaces one closed pipe face and shows the content inside the center and connected arms.
- **Copper Pipe Nozzle:** exchanges liquid with an adjacent unsealed container or discharges pipe contents into air.
- **Creative Pipe Source:** supplies a selected liquid or steam at a configured gauge pressure.
- **Steel Sprinkler:** installs on the bottom face of a pipe and consumes liquid according to that pipe's local pressure. Its legacy asset code remains `sprinkler-brass` for save compatibility.
- **Bronze Irrigator Pipe:** a straight 10 L pipe with three drilled irrigation outlets and ceiling supports.
- **Copper Plate Flange:** seals an enabled regular-pipe connection that faces air.
- **Gravity Drain:** deprecated. It is no longer craftable, is absent from creative inventory, and does not supply a network.

A face can hold one open pipe port or one attachment. A newly placed pipe opens only toward the block it was placed against. Crouch during placement to open the opposite face instead. If the opened face meets another pipe, that pipe opens its reciprocal face as part of the same placement. Use a wrench on a face to toggle its port. Both touching pipe faces must be open before the pipes exchange content.

Hold plain glass, a Copper Pipe Nozzle, or a Steel Sprinkler and right-click a free, disconnected face to install it. A sprinkler only fits on the bottom. To close an existing open connection, hold a copper plate and right-click the face while it points into air. This adds an eight-fastener flange. Sneak-right-click an attachment with an empty hand to remove it; the revealed face becomes an open port.

Pipe placement and attachment removal are refused when the change would connect two filled networks carrying different contents. Empty networks accept the first valid content supplied to them. A filled network ignores sources and liquid containers containing another substance and reports the mismatch instead of mixing or deleting either substance.

## Stored state

Every pipe records:

- content identity;
- content amount;
- temperature in degrees Celsius;
- gauge pressure in kPa;
- dominant flow direction and throughput;
- recent flow through each installed nozzle.

A pipe has a physical volume of 10 L. Liquids cannot exceed that volume. Gas amount is measured in standard litres, so compressed steam can exceed 10 standard litres inside the same 10 L space.

Temperature moves with transferred content. Contents entering the same pipe are mixed by amount. Steam pressure rises when more standard litres are compressed into a pipe and when its temperature rises. Steam supplied by the Creative Pipe Source enters at 100°C. This version has no phase changes, pipe heat loss, or pressure failure.

## Hydraulic sound

Liquid moving through a pipe produces a local water sound. A working nozzle adds its own flow sound, an active sprinkler adds a spray, and an active Irrigator Pipe adds the watering recording. The recordings, volume, and pitch vary over time. Pipe and nozzle volume follows litres per second. Sprinkler and irrigator volume follows each device's pressure-scaled performance. The irrigator never selects the sprinkler recording.

Hydraulic ambient volumes and their positional reference distances are twice the original tuning. Ordinary operation is limited to roughly two blocks around the source. The audible radius begins to grow only above 75% of the audio intensity scale and reaches 16 blocks at extreme flow or pressure. Eight litres per second remains the extreme-flow reference. These sound values do not change the hydraulic calculation.

Pipes begin occasional warning creaks at 100 kPa. Creaks become louder, higher, and more frequent through 150 kPa, and only the upper part of that band can be heard at a distance. The warning is globally rate-limited on each client so a large pressurized network does not play every pipe at once. The 150 kPa value is an audio guide for the planned failure system; pipes do not break from pressure in this version.

## Deterministic pressure steps

The server advances pipe networks five times per second. Each step has two phases:

1. Snapshot every loaded pipe's amount, temperature, and pressure. Plan all connection transfers from that snapshot.
2. Scale the plans so no liquid receiver exceeds 10 L and no donor sends more than its allowed fraction. Commit the scaled changes together.

No connection observes a neighbor that has already changed during the same step. Results do not depend on the order in which pipes were found. Planning costs one pass over the pipes and their connections and can be parallelized later without changing the result.

If any open connection reaches an unloaded chunk, the connected component waits instead of treating the missing section as an empty pipe. Stored contents remain in their individual pipes while it waits.

## Liquid pressure, gravity, and suction

A pipe carrying liquid gets its local pressure from its fill level, pressure generated by sources or containers, and the pressures reported by adjacent pipes in the preceding step. A full pipe transmits pressure much better than a nearly empty one.

Gravity is included in the hydraulic potential used for transfer. One vertical block of water column contributes about 9.8 kPa. Liquid therefore falls through vertical pipes and spreads through the lowest available horizontal pipes. A full column reports more pressure at its bottom than at its top.

Empty and nearly empty pipes have a small bounded negative gauge pressure. This suction helps an empty lower path pull the final millilitres out of adjacent pipes instead of leaving a permanent thin residue. Transfer is capped each step, so the suction cannot duplicate content or make a long network settle in one unbounded operation.

### Water towers

Put an unsealed water container above the pipe network and attach a nozzle to its bottom. Run a filled pipe column downward from that point. The column's lower pressure rises by about 9.8 kPa per block of height.

An underground branch can push water back upward while its outlet remains below the water level in the elevated container. Once an outlet rises above that level, the available water-column pressure no longer balances the height and flow stops. Pipe restrictions and partial filling make the transition gradual rather than instant.

## Copper Pipe Nozzle

The nozzle operates automatically.

Against an unsealed block implementing Vintage Story's liquid source or sink interfaces, it compares the liquid pressure at the nozzle with the pipe pressure. It takes from the container when the container side is higher and inserts into the container when the pipe side is higher. The container's surface height relative to the nozzle supplies its hydrostatic pressure. Sealed barrels are blocked.

A nozzle on a steam network does not interact with a Vintage Story liquid block, even when that block is empty. Steam requires Gearwright-aware gas equipment.

A side- or downward-facing nozzle aimed at air behaves like a permanently empty output inventory for liquids. It continuously removes liquid reaching it. This is an intentional deletion outlet.

An upward-facing nozzle aimed at air is an overflow instead. It retains the 10 L that fit inside the pipe and deletes only incoming liquid beyond that capacity. The solver temporarily gives that receiver overflow room, commits all planned inputs, and then discharges the excess in the same step. It does not lower the stored liquid surface merely because the nozzle points upward.

Steam does not pool below an opening. Any air-facing nozzle vents only the standard litres above the amount that fits at atmospheric pressure and the steam's current temperature. It leaves atmospheric-pressure steam in the pipe.

Flow particles use a brightened, translucent version of the color sampled from the content stored in the pipe. Outgoing content produces a visible particle jet. Its launch speed scales with flow and reaches four times the base speed at the visual ceiling; this does not change hydraulic throughput. Incoming particles appear throughout a short randomized cone in front of the fitting. Each particle follows a zero-gravity path to the center of the nozzle opening and expires as it arrives. Moving liquid also produces the quiet flow-scaled nozzle sound described above. Pipe placement, pipe removal, attachment installation, and attachment detachment each use a distinct sound.

## Open pipe outlets

An enabled regular pipe port that faces an air block is an atmospheric outlet without requiring a nozzle. Its hollow arm is rendered with the pipe's actual liquid level or steam visibility, so the contents can be seen directly through the opening.

Side and bottom openings spill liquid at the same pressure-driven rate as an air-facing nozzle. A top opening is an overflow and retains the 10 L that fit in the pipe. Any open face vents only steam above atmospheric pressure. Close the face with a wrench to stop the outlet, or place a pipe with a matching open face to extend the network.

## Inspection windows

The static blue-gray pane remains on the selected face. The content renderer occupies the pipe's real hollow center and each connected arm behind it.

For liquids, the renderer calculates one horizontal surface that contains the pipe's stored fraction. The visible level rises as the pipe fills. A downward or upward connection changes the interior volume below or above the center, so low liquid can sit in a lower arm before reaching a center window.

Steam occupies the whole connected interior. Its white water-derived texture starts faint and becomes more opaque as the stored standard litres rise. The geometry is rendered inside the pipe rather than drawn as a window-facing card, so opposite and angled windows show the same fill state.

While content moves, its atlas texture scrolls across the interior surfaces in the dominant world-space flow direction. Both the sending and receiving pipe use the same direction, toward the pressure deficit. Scroll speed is derived from the pressure-driven transfer rate and displayed at twenty times the original visual scale, so pressure differences remain easy to read. UVs wrap inside the content's own atlas region instead of translating the liquid geometry.

## Creative Pipe Source

Right-click the source to select any containable Vintage Story liquid or Gearwright steam and set 0-1000 kPa. Zero stops the source. A positive setting adds content to adjacent pipes until their local pressure reaches the configured value. Steam amount is calculated from the configured pressure and its 100°C supply temperature.

Multiple sources configured for the same content act as pressure boundaries. Pressure is not added as an abstract network score. A source configured for another content is blocked while the network remains filled.

## Sprinklers

A sprinkler uses the local pressure and liquid stored in its pipe. Steam cannot pass through it.

Fresh water raises farmland moisture. Other Vintage Story liquids still spray, but a crop exposed to them becomes a dead crop on its next growth attempt. Coverage is circular. For each covered horizontal position, the sprinkler uses the first farmland block found one to four blocks below its pipe.

| Local gauge pressure | Target performance | Fresh-water use | Circular reach |
|---:|---:|---:|---:|
| 1-24 kPa | 1-24% | 48-235 L/day | 1 block |
| 25-49 kPa | 25-49% | 240-336 L/day | 2 blocks |
| 50-74 kPa | 50-74% | 339-413 L/day | 3 blocks |
| 75-99 kPa | 75-99% | 416-478 L/day | 4 blocks |
| 100+ kPa | 100% | 480 L/day | 4 blocks |

The rotor and four visible jets turn together. Each droplet gets a random horizontal speed between zero and the pressure-scaled maximum needed to show the current range. Their brightened color is sampled from the liquid stored in the sprinkler's pipe, with lower opacity than ordinary nozzle flow. The soft sprinkler recording rises slightly in pitch and volume with performance. Liquid use is removed from that pipe, so an undersupplied branch can lose pressure and stop even while another branch remains full.

## Bronze Irrigator Pipes

Irrigator Pipes are hydraulic pipes, not sprinkler attachments. Each stores 10 L and connects only through its two ends. It immediately follows the horizontal direction you are looking when placed. An unconnected end shows the rounded cap; connected ends show a coupling. The pipe never treats its closed endpoint as an air outlet.

The three holes share one station. One points down and the other two point sideways, perpendicular to the pipe's run. The pipe services the soil column below itself and the two neighboring columns on those sides. It finds the first farmland one to four blocks below each target. Fresh water raises moisture only to the pressure-scaled target and never beyond 80%. Full output needs 20 kPa and consumes 72 L/day; lower pressure follows the same square-root flow curve as the sprinkler. While active, the pipe plays the watering recording with volume and pitch scaled by this performance. Other liquids mark crops for death on their next growth attempt, and steam cannot irrigate.

The pipe must hang below a solid ceiling. A standalone pipe shows both snug wooden support yokes. In a longer straight run, no pipe shows more than one support; the layout prefers the two endpoints and adds supports wherever needed so no supported span crosses more than three unsupported pipes. Placement is refused when adding the pipe would make that rule impossible to satisfy. If a ceiling block is removed later and makes an existing run invalid, the first problematic pipe breaks off as an item and the remaining runs are checked again.

The support wood is oak.

## Save change

This rework is the maintainer-authorized hydraulic schema 4 to schema 5 break. Installed attachments and unrecognized fields are retained. The old bufferless network liquid, aggregate pressure, status, flow-direction, settlement-time, and fractional pump caches are removed because they cannot be interpreted as per-pipe stored contents. Existing pipes begin the new simulation empty. The deprecated Gravity Drain remains identifiable but no longer participates as a source.

Schema 5 migrates to schema 6 for explicit pipe ports. Every free face on an existing schema-5 pipe is opened so its previous automatic connections remain available. Faces occupied by windows, sprinklers, or nozzles remain closed. Newly placed schema-6 pipes use the placement direction and wrench rules above.

Schema 6 migrates additively to schema 7. The Copper Plate Flange adds attachment value 4. Irrigator Pipes add their straight-axis orientation, visible support mask, and selected support-plank code. Existing attachments, ports, contents, and unknown fields are retained.
