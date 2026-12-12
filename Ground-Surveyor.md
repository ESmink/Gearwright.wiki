# Worldspike

Worldspike drives a weighted striker into a ground shoe and sends one survey result to a nearby [Cartography Table](Cartography-Table). The 3×3×3 frame is available in the general and Gearwright creative tabs. Its placement point is the bottom center. Leave one block clear in each horizontal direction and three blocks of height. The seven-stop selector bolts to the front beam at ground level. One thick semicircular body carries a metal sight ring on each face. The two lever arms meet just beyond the rim in a single red grip, so both rings frame the same survey.

## Fit and wind

Keep the Worldspike and its destination table each within 24 blocks of a stable [Rift Generator](Rift-Machinery) in the same claim. The axle winds the ram independently. The strike and table arm draw on the rift. If power fails during a strike, restore it and interact with the Worldspike to deliver the saved report.

1. Right-click the Worldspike while holding a temporal gear. The gear slides flat into the holder beneath the granite ram. In survival this takes one gear from your hand.
2. Connect a powered Wooden Axle end-to-end with the exposed input shaft, two blocks from the placement point and one block up. A north-facing frame has its input on the west side. An aligned Reciprocating Drive Shaft also works. In creative, a Creative Motor at its default settings can wind the ram through the wooden axle.
3. Wind the granite ram for about one loaded hour at high shaft speed and torque. The pointer beside the ram shows how far it has risen. Slower drives take longer. The ram keeps its height when the drive stalls or the machine unloads.

The wooden input follows the angle and direction of the connected shaft, including the phase setting on a Reciprocating Drive Shaft. Each small pinion drives a wheel with four times as many teeth. After three such pairs, a worm turns the 24-tooth wheel at the foot of the lifting screw. It takes 1,536 turns of the input shaft to turn the screw once. Split bronze nuts lift the granite and its iron shoe. Releasing the nuts drops the ram and crushes the temporal gear against the ground shoe. The drive stays assembled. Insert a fresh gear to wind it again.

## Choose a survey

Put a loaded Cartography Table you can use within 16 blocks. Right-click the Worldspike. Click a picture, drag the red handle, or use the left and right arrow keys. The ring on the lever frames the selected survey. Select **Release striker** when the ram reaches full height and a result is available.

Each stone picture contains samples of the whole family. **Sedimentary** includes chalk and limestone. **Metamorphic** covers slate and phyllite. **Igneous** includes granite, andesite and basalt. **Special** includes salt, all three marble colors, obsidian, suevite and travertine. The wagon selects **Merchants** and the broken arch selects **Ruins**. The three clay nodules select **Surface clay**, including red clay, blue clay and fire clay. The stone families follow the [Vintage Story rock chart](https://wiki.vintagestory.at/Rock#Stone_Type_and_Use_Chart).

Each strike reports the closest eligible site in the selected category. Distances are horizontal.

| Dial setting | Maximum range from the Worldspike |
| --- | ---: |
| Sedimentary stones | 10,000 blocks |
| Metamorphic stones | 10,000 blocks |
| Igneous stones | 10,000 blocks |
| Special stones | 1,536 blocks |
| Merchants | 10,000 blocks |
| Ruins | 1,536 blocks |
| Surface clay | 1,536 blocks |

Any pin on the receiving table or visible on the operator’s map rules out sites within 10 blocks. A special-stone survey pin rules out the same stone within 1,000 blocks. A red marble pin still allows green and white marble nearby. A clay survey pin rules out all colors of clay within 50 blocks. Keep the pin to skip that site on the next strike. If no site qualifies, the ram keeps its gear and charge.

For layered rocks the survey predicts the world's geological provinces from the seed. The dial shows when the first prediction is in progress. Each stone has one candidate site per province, as close to its center as the seeded layer permits. The survey checks the rock column when the terrain is loaded. A province can contain several stones. Small formations such as marble lenses still use deposit records from terrain generated with Gearwright, and salt domes use the native density map.

Surface clay surveys mark an actual clay block near the middle of a loaded patch. Merchant surveys use living traders inside their camp bounds and remember confirmed camps when their traders unload. A merchant’s death or removal clears its record. Previously generated camps can be remembered the next time their traders load. Ruin surveys check surviving blocks against the recorded schematic and use its name on the pin. Clay and ruins require loaded terrain. Surveys never generate terrain.

The stone icon uses the rock's color. Clay uses a vessel in the deposit's color, merchants use a gold trader icon, and ruins use a masonry-colored ruin icon. Copying a pin to your map carries its color and icon with it.

The table recenters on an off-screen survey pin at its current zoom. Copy or release the pin like any shared marker. If the table becomes unavailable during a strike, restore access to that table and right-click Worldspike to send the saved report.

## Test the last part of a wind

Run `/gearwright debug worldspike` in game with the `controlserver` privilege. It sets the nearest loaded Worldspike in your dimension to **99.5%** and fits a test gear if the holder is empty. At reference speed the final wind takes 18 seconds. Release the striker from the dial as usual. The command reports the machine coordinates and respects claims and pending reports.
