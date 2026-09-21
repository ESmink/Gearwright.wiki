# Automatic Bellow

Automatic Bellow supplies air to a vanilla forge using Gearwright's [Reciprocating Drive Shaft](Lateral-Crank).

## Placement

Point the nozzle directly into an adjacent vanilla forge at the same height. Add fuel and light the forge. Place a drive shaft one block below the rear half of the bellows, with the axle crossing its width. Supply mechanical power through either end of that shaft. The bellows or shaft can be placed first.

You can put the shaft one block above the rear half instead. The linkage then connects directly to the top board. Its oak posts and braces extend the regular stand, with horizontal beams across the top of the base.

Only one connection is used. If aligned shafts are present above and below, the lower shaft takes priority, even when stopped. Remove the lower shaft to use the upper one. The two shafts remain independent; the bellows does not transfer power between them.

## Operation

With a lower shaft, the bottom chamber pumps air into the upper chamber. Its weighted top board falls as air leaves the nozzle, keeping air flowing during the intake stroke and briefly after the shaft stops. The top board follows the stored air rather than a fixed opposite crank motion.

With an upper shaft, the top board pumps directly. The lower board rises as air passes into the upper chamber, then drops and opens its intake to refill on the return stroke. This produces pulses of air. Both arrangements work in either rotation direction, and the linkage changes automatically when the selected connection changes.

Faster pumping moves more air per second. The forge applies its normal heating effect and fuel use; blowing air does not ignite an unlit forge. Air flows directly from the nozzle into the neighboring block. There is no extra connector to place.

A pump can share the shaft's opposite face. Both devices draw power from that shaft; a stalled pump can stop the bellows too.

## Troubleshooting

- If the linkage is missing, check that the shaft is at the rear half and crosses the bellows' width.
- If the upper shaft turns but the bellows does not move, check for an aligned lower shaft. It retains priority even while stopped.
- If the bellows moves without heating the forge, check that its nozzle faces the forge and that the forge has burning fuel.

In creative mode, find **Automatic Bellow** in the **Gearwright** or **General** tab. Its item code is `gearwright:automatic-bellow-north`; placement chooses the facing direction.

The old vanilla Large Bellows no longer connects to Gearwright shafts. Replace it with Automatic Bellow. Existing stacks and placed blocks are not converted automatically.

For adding generators or consumers in code, see [Air Interface](Air-Interface).
