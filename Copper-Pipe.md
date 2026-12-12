# Copper Pipe

**Status:** Available in survival and creative play.

Copper Pipes each hold 10 L. They carry containable Vintage Story liquids and Gearwright steam, display local pressure and contents, and accept fittings on individual faces.

## Crafting

| Output | Materials | Tools |
| --- | --- | --- |
| 4 Copper Pipes | 1 copper plate and 2 tin or silver solder bars | Soldering iron and hammer |

The in-game handbook shows the crafting-grid arrangement.

## Connections

Aim at the block you want to extend. The placement ghost shows the arms and caps before you click, including any new arm on the pipe you clicked. Red means placement is blocked.

- Click a copper pipe to extend it. Its facing socket opens to meet the new section. A fitting keeps its socket closed.
- Place a pipe in a gap to join open ports pointing into it. This also works for corners and branches. The other closed pipes beside the gap stay closed.
- On a bare floor or wall, a first pipe opens toward the surface. If open ports already lead into the gap, the pipe picks those up and leaves the surface capped.
- Hold sneak while placing to open only the side facing away from the surface. Use this to run lines close together without joining them.

### Change a port

Right-click with a wrench. Aim at the hub to select a face or at any part of an arm, including the collar, to select that arm. Hold sneak to target the opposite port. This lets you reach the back of a pipe against a wall.

| Wrench preview | Result |
| --- | --- |
| Green plus | Opens the selected port |
| Red minus | Closes the selected port |
| Amber cross | The change is blocked. Check the fitting, claim and connected fluids. |

The wrench changes just the selected pipe. Two adjacent pipes exchange content only when both touching ports are open.

Opening a connection that would join filled networks with different contents is refused. A network normally carries one content at a time.

## Storage and readout

Each pipe has 10 L of nominal liquid volume. Small retained excesses store compression and raise pressure. A full pipe can keep carrying liquid when a connected outlet accepts the flow. Steam is measured in standard litres and may exceed 10 standard litres when compressed into the same volume.

Looking at a pipe shows its open ports, content, stored amount, temperature, gauge pressure, and network status. If a connected route crosses an unloaded chunk, the network waits until that route is loaded again.

Listen within two blocks for flowing liquid. Pressure creaks begin after five
seconds strictly above 500 kPa and stop when pressure returns to 500 kPa or
below. Check the outlet and drive. See [Fluid Pressure](Fluid-Pressure).

## Fittings

Plain glass, a [Copper Pipe Nozzle](Copper-Pipe-Nozzle), a [Steel Sprinkler](Steel-Sprinkler), or a copper plate flange can occupy a free face. See [Pipe Fittings](Pipe-Fittings) for placement and removal rules.

Glass makes a lightly tinted inspection window, whether the pipe is empty or full. You can watch its contents through the pane.

## Wooden supports

Right-click a pipe with one plank to fit wooden supports around the whole block. Any wood species works. This addon leaves all six faces available for ports and fittings.

Each pipe end gets a wooden collar. Each side and bottom without a pipe end gets one diagonal beam, dividing the frame into two triangles. The frame fills the block edges and meets neighboring frames continuously in all directions, including vertical stacks. Its edges also meet nearby walls and ground directly. The top planks fit into the upper frame, with open gaps between them. Unsupported pipe runs do not collapse.

The sparse top counts as solid ground for a barrel whenever there is no pipe block directly above. If the pipe continues upward into another pipe, the lower platform disappears. If the upward connection ends at a barrel, the middle plank is omitted so a Copper Pipe Nozzle can reach the barrel. Fit the upward nozzle before placing the barrel, and open any ports needed to connect the rest of the line.

## Insulated casing

Right-click a framed pipe with one more plank to add insulation: two planks in total. Narrow wooden boards line the inside of the frame, giving it a crate appearance. Pipe ends, nozzles and the sprinkler project through openings in the panels. The frame still meets neighboring frames at the block edges.

An insulated pipe counts as a full block for collision and attachments. It blocks daylight and seals rooms like a wooden wall, including floors and ceilings. Adding or removing the lining updates room detection immediately. An open frame alone does not seal a room.

Ports and face fittings keep working inside the casing. The panels cover inspection windows; remove the lining to see through them again. The upward nozzle can still connect to a barrel resting on the casing.

## Removing supports and fittings

Sneak-right-click an insulated pipe with an empty hand to remove its lining and recover that original plank first. Then sneak-right-click the exposed wood to remove the frame and recover its plank. Face fittings can be removed after the lining is off.

In survival, breaking a pipe returns its installed planks and face fittings. If your inventory is full when removing an addon, its item drops beside the pipe. Creative removal and breaking do not return addon items.

## Related pages

- [Fluid Transport](Fluid-Transport)
- [Fluid Pressure](Fluid-Pressure)
- [Steam and Heat](Steam-and-Heat)
- [Items and Blocks](Items-and-Blocks)
