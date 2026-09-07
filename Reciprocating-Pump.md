# Reciprocating Pump

**Status:** Available in survival and creative play.

The Reciprocating Pump is a one-block, single-acting piston pump driven by a [Reciprocating Drive Shaft](Lateral-Crank). It transports any liquid accepted by Vintage Story liquid containers and Gearwright steam.

## Placement

The pump can be placed on its own. The clicked placement face becomes its drive face; add a Reciprocating Drive Shaft there when the surrounding blocks are ready. The pump remains idle until that shaft is present and its axis lines up with the process pipes. Placing the pump beside a free compatible journal still aligns it automatically. The pump may face down, up, or sideways, and its two process pipes remain centered on opposite block faces in every orientation.

The copper-rimmed connection is the input. The complete bronze-rimmed connection is the output. Sneak while placing to swap the two sides.

When the drive shaft is above the pump and the pump has a solid block below it, a low oak cradle appears. The cradle is not rendered in unsupported side or upward installations.

## Pump cycle

The glass chamber has a 4 L swept volume and 0.05 L clearance at the bottom of the stroke.

| Stroke | Wet check state | Pipe action |
| --- | --- | --- |
| Upstroke | Inlet open, outlet closed | Chamber expansion applies negative pressure to the input network and draws content into the chamber. |
| Downstroke | Inlet closed, outlet open | Chamber contraction applies pressure to the output network and moves content out. |

The input pipe does not need to fill completely before the chamber can receive liquid. During an upstroke, available contents move from that pipe into the chamber as pressure and space allow. The glass level and chamber-content tooltip show the stored amount; the following downstroke moves it toward the output.

A short, charged supply line with positive pressure can fill each upstroke at higher shaft speeds. With three charged inlet pipes, the simulation fills the chamber each stroke at 0.5–4 revolutions per second with 20 kPa supply, and at 8 revolutions per second with 40 kPa. These figures assume the drive maintains that speed and the outlet can accept delivery. Longer runs and greater lift need more supply pressure. Gravity head from an elevated supply and active upstream pumping both help. Intake connections now pass 8 L/s per kPa for liquids and 1.6 standard L/s per kPa for gas. The discharge valve retains its previous rates of 2 and 0.4 respectively.

Delivery follows the piston as it contracts the chamber. A partly filled chamber first compresses the space above the liquid; delivery begins once its pressure exceeds the outlet pressure. It then releases only enough content to balance that pressure, retaining the rest for the continuing stroke. The output check does not pull delivered liquid back during intake. A single-acting pump still pauses delivery during its upstroke; individual output pipes can fall in level if they are draining farther downstream.

The chamber and connected pipes exchange fluid in the same pressure solve. The shaft, piston, connecting rod, wet checks, and chamber fill share one server presentation clock, published after the fluid update. A stopped drive shows the server's final position; it does not keep a smoothed angle beyond the stop. Water does not visually drain ahead of the piston crossing the empty space above it. Both rod bearings stay attached while the piston travels six model units between its end positions. The liquid reaches the basin's inner walls and floor. Its displayed level uses the stored amount relative to the current chamber volume, so a liquid-filled chamber meets the piston underside throughout the stroke. Partly filled chambers have a visible textured liquid top between the two window panes. Steam occupies the available chamber with lower opacity and has no liquid top.

Above or beside the shaft, the pump follows the same journal in its own mounting direction. Reversing the drivetrain reverses the journal, but expansion still selects the intake and contraction still selects the output. Wet checks open when fluid passes, not merely because the shaft is turning. Air checks close when the piston stops; an outlet wet check can still pass trapped pressure after an obstruction is removed.

## Pressure and resistance

Liquid is not discarded when the outlet cannot accept it. A full output pipe can pass delivery through a flooded line when a downstream outlet accepts it. If the line is sealed, disconnected or already overpressured, the shrinking chamber compresses the trapped content and raises back-pressure. Liquid is stiff: approximately 1% overfill of the available volume develops the pump's **1500 kPa service pressure**.

Below service pressure, drive resistance follows pressure and piston displacement. Above it, an additional quadratic overload makes resistance rise rapidly and continuously. At the same piston position, twice service pressure produces about ten times the rated-pressure load. Resistance remains finite: the drivetrain slows or stalls according to its available power, without an artificial angle lock. Forcing it farther compresses the stored contents instead of deleting them.

Resistance is evaluated throughout shaft movement, including short portions of the stroke near the bottom. A blocked pump can stop during compression even on a large or fast geared drivetrain. The stop position depends on the stored amount and drive power: a nearly empty chamber reaches its liquid later in the downstroke. The shaft and piston hold that position together. Positive pressure resists contraction, while vacuum resists expansion. Trapped positive pressure does not brake the piston after it passes bottom dead centre and starts expanding.

Once the outlet can receive fluid, a pressurized pump can drain and shed its load even while the piston is stationary. Only fluid actually transferred out is removed from the reservoir. Small residual amounts survive saving and loading. Older saves retain every stored litre even if the chamber contains more than its new 4 L swept volume; pipe storage also retains any pre-existing excess instead of trimming it. Networks containing an unsupported, read-only pipe state pause transfers to protect their contents.

Gas follows the same changing chamber volume but compresses according to its standard-litre amount and temperature. Pressure and load have finite numerical safety bounds well above the working range; 1500 kPa is the service rating, not a pressure clamp or relief valve.

## Natural source intake

A [Copper Pipe Nozzle](Copper-Pipe-Nozzle) pointed into a natural level-7 liquid source can supply liquid without removing the source block. It remains closed until the connected pipe reaches at least **-70 kPa gauge pressure**.

Dry intake pipes retain suction between simulation steps so it can reach a distant source. As water enters, the filled pipes recover pressure and move it toward the pump. Long runs and uphill intake take time to prime and can supply less than the full swept volume each cycle. Keeping the source close reduces that delay and flow loss.

Height does not create additional intake vacuum in passive pipes. Pump suction still pays about 9.8 kPa per block of lift from a lower source; downhill flow still benefits from gravity. After loading, suction is rebuilt from pump operation, without consuming or resetting stored liquid.

Pressure in kPa multiplied by volume in litres is work in joules. The -70 kPa threshold therefore reserves at least 70 J of mechanical work per litre of automatic source water. Gearwright reserves 60 J/L as the maximum future rapid-water-wheel return, so making source water automatically cannot be cheaper than recovering power from planned rapids.

## Crafting

The recipe uses copper and bronze plates, iron plates, glass, oak planks, and a Wooden Axle.

## Related pages

- [Reciprocating Drive Shaft](Lateral-Crank)
- [Copper Pipe](Copper-Pipe)
- [Copper Pipe Nozzle](Copper-Pipe-Nozzle)
- [Fluid Pressure](Fluid-Pressure)
