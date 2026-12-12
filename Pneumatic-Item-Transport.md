# Pneumatic Item Transport

Move solid items and tools between ordinary single wooden chests. A sender draws from the supply chest when a receiver requests a batch. Add routers to branch the line and filter what each output carries.

## Build a first line

Start a [Rift Generator](Rift-Machinery) and keep every Sender, Receiver, Smart Receiver and Router within 24 blocks of a stable ring in the same claim. Their temporal gears draw shaft power while they work. A loss of stabilization pauses the mechanism with its parcel in place. Tubes and accumulators use air alone.

1. Place two ordinary single wooden chests with room above them.
2. Place a **Pneumatic Sender** above the supply chest and a **Pneumatic Receiver** above the destination chest. Right-click once to lock each machine's position and tube direction. Release, look in the direction for its chest branch, then right-click again. Follow the purple arrow; for a downward branch, look down while holding sneak.
3. Join the sender's outlet to the receiver's inlet with **Pneumatic Glass Tubes**. Follow the placement arrows. Start with a short line.
4. Put a **Pneumatic Accumulator** at the sender's input, with its large glass collar facing the sender.
5. Point an [Automatic Bellow](Automatic-Bellow) into one of the accumulator's three air sockets. Drive it with a [Reciprocating Drive Shaft](Lateral-Crank).
6. Put stones or other supported items in the supply chest and run the bellow. The receiver requests batches of up to eight items whenever its chest has room.

Recipes are in the handbook. In creative mode, find all six pneumatic parts in the **Gearwright** tab.

Lightly tinted glass lets you follow packages through the tubes and see the moving parts inside the machines. The glass stays transparent from the sides and through the open collars at each end.

## Keep a chest stocked

Replace the ordinary Receiver with a **Pneumatic Smart Receiver** to maintain up to four item targets. Place it with the same two-click controls, then right-click with an empty hand, or sneak-right-click while holding an item, to open its menu.

You can make the Jonas oscillator and gearbox for a Smart Receiver on the [Clockmaker’s Comparator](Jonas-Manufacture).

Choose a sample from your hotbar or backpack for each row, enter how many to keep, and press **Apply**. The samples stay in your inventory. Each row shows how many are in the chest, how many are coming, and how many are still needed. Use one row per item variant. A target of zero pauses that row; **Clear sample** removes it.

The Smart Receiver requests only the missing quantity, in batches of up to eight. It counts already reserved and travelling items, so a target of 17 arrives as batches of 8, 8 and 1. Taking items out makes it request replacements. Lowering a target leaves surplus in the chest. It requests for its inventory branch; cargo can still pass through the main tube.

Each new order makes the Jonas printer stamp a row and advance it onto the visible paper. It prints as much of the item's displayed name as fits, followed by a small **x** and the quantity ordered in that batch. The grain and printed rows travel together and wrap around the exposed take-up reel. The printer pauses without air and resumes with its saved position and receipts. Older saves begin recording named receipts with their next order. It needs no paper refills. The ordinary receiving gate still accepts cargo that the chest can hold, including unsolicited deliveries.

The recipe combines a Receiver, a finely balanced oscillator, a consummately crafted gearbox, a cupronickel plate and parchment. Check the handbook for the crafting layout.

If a row reports no supply, check the sample variant, sender stock and router filters. For a full destination, free space in the chest. Keep existing delivery routes loaded; an unloaded route can still contain a reserved batch.

## Air supply

The accumulator's leather reservoir rises as it fills. Three bellows driven from below at **one revolution per second each settle around half full**. Faster shafts build a fuller reserve; driving from above supplies slightly more air per revolution. A full accumulator releases air four times as fast as a half-full one, so filling the upper half needs much more shaft speed.

After charging, one lower-driven bellow at 1 RPS can supply a simple 128-tube line; three can supply 512 tubes with light traffic. Longer routes, more moving batches and router branches need more air. When the bellows stop, the stored reserve keeps the line running briefly and weakens as it empties.

Blue specks show airflow through powered tubes and bends. Keep the entire route and both chests loaded by staying nearby. Only the bellows needs a driven shaft; the accumulator, sender, receiver and router need no separate axle, gear insertion or fuel.

## Sound cues

Listen within two blocks for soft, changing airflow through supplied equipment.
A Sender's tooth contacts and quieter guide motion follow the rack lifting its
tray, then the wooden tray stop, air launch, and lighter empty return. A Receiver
has a geared rhythm, a sliding gate, a wooden item catch and leather roller
compression. A Router has gate contacts, brass carriage motion and a settling
stop as it prepares and routes a batch. These varied mechanical sequences
carry up to five blocks and pause when the mechanism stops. A plain outlet
gives a sliding and settling cue after the whole batch enters its chest.

## Direction and elbows

Use your look direction, including up or down, to aim placement. Normally the outlet points opposite your view; hold sneak to point it along your view. Placing against an existing outlet fixes the new inlet to that connection; for tubes, your aim chooses the exit and can form an elbow. Only an outlet meeting an inlet connects. Touching a sealed side does not connect.

For senders and receivers, first choose the tube direction, then use your look direction to choose the chest branch. Both stages use the same sneak control. The branch can point below, beside or above the tube, on any face perpendicular to it. Follow the purple arrow rather than trying to interact with the chest. **Ctrl and right-click** cancels placement; changing slots or moving out of reach also cancels it.

| Interaction | Result |
| --- | --- |
| Wrench right-click a tube | Cycle its outlet, including up and down; this creates a straight section or an elbow |
| Sneak and wrench right-click a tube | Swap input and output |
| Wrench right-click a sender or receiver | Cycle the straight mainline through all six directions |
| Sneak and wrench right-click a sender or receiver | Cycle the four inventory directions perpendicular to the mainline |
| Wrench right-click the accumulator | Rotate its horizontal tube outlet |
| Empty-hand right-click a sender or receiver | Show inventory and operating status |
| Wrench right-click a router | Rotate its port arrangement and filters |
| Sneak and wrench right-click a router | Change the face its base mounts against |

Wait for a machine to finish its current delivery before redirecting it. If rotating a sender or receiver also moves its chest branch, use sneak-wrench to choose the branch again.

A receiver can finish a line or sit along it. Packages for a later receiver pass through.

## Receiving at the main outlet

Point the main outlet of a tube, sender or receiver into an adjacent ordinary single wooden chest. It receives automatically, in any direction; a separate receiver is optional at that end. A brass fitting appears at the chest connection.

A sender can supply from its branch chest and receive through its main outlet, including transferring directly between those two chests. A receiver with chests on both its branch and main outlet takes turns supplying them. If one is full, the other can continue.

## Routers

Mount a **Pneumatic Router** on a floor, wall or ceiling. Four tube connections surround its base. Connected pipes determine which ports are inputs and outputs. Adjacent routers follow the direction away from their incoming supply; connect the supply pipe first and check the editor's input/output labels.

The strongest air input feeds the low glass bypass. Its air is shared between the outputs; connecting more inputs does not add their airflow together. More outputs leave less air for each branch.

The carriage prepares before a package arrives and carries one batch at a time. With enough air, transit takes **one second**, compared with half a second through a straight tube. Items enter and leave at the same **two blocks per second** as tubes, pausing for the table to turn. Several busy inputs can queue behind the router.

### Open the editor

Right-click with an empty hand, or **sneak and right-click while holding a placeable item**. Count the brass marks on each connection: one through four match the editor's port buttons. Selecting a port highlights it on the machine. Choose an output, edit its settings, then press **Apply**.

### Filter an output

Each output accepts up to eight rules; inputs have no filters. With no rules, an output accepts any supported item. By default, all include rules must match. **Any include** lets any one include rule match. An **Exclude** rule always blocks its matches.

**Choose inventory sample** picks from your hotbar or backpack without using the item. For material filters, the picker starts with all the sample's tags, such as `(block:metal OR metal:copper)`. Choose one tag or edit the list. Use `block:metal AND metal:copper` to require both.

Within a rule, **AND** requires both values and **OR** accepts either. AND runs first: `a OR b AND c` means `a OR (b AND c)`. Parentheses are optional and change that order; `(a OR b) AND c` requires `c` too. **Any include** still controls how separate rules combine.

Put double quotes around a single value containing spaces, parentheses or the words AND/OR. If the editor reports an invalid list, correct it before applying.

| Rule | Example or meaning |
| --- | --- |
| Exact item or block | Only the sampled type and variant |
| Same mod as sample | Items and blocks from the sample's mod |
| Is an item / Is a block | Separate items from placeable blocks |
| Material type | Sample tags such as `block:metal`, `metal:copper`, `wood:oak` or `rock:granite` |
| Tool type | Any tool, or a sampled type such as Pickaxe |
| Has food value | Food that is supported for transport |
| Burns as fuel | Items with a fuel burn duration |
| Has a smelting result | Goods that can be smelted |
| Can stack | Stack limit above one |
| Remaining durability | Minimum percentage, 0–100. For worn tools below 50%, include Tool type and exclude Remaining durability 50 |
| Item or block code pattern | `game:ore-*`; `*` matches text and `?` one character |
| Has named attribute | Advanced filter for a property on the item or its type |

### Choose a route

Output priorities run from **1 to 3**, with **3 highest**. The router prefers the highest matching priority that can reach the receiver requesting the item. A package already travelling keeps its route while that route remains usable.

| Policy | Behavior among outputs at the winning priority |
| --- | --- |
| Priority | Prefer a direct route, using fewer routers where possible |
| Round robin | Alternate equal-priority paths to this receiver, skipping busy paths when one is free |
| Forced round robin | Alternate equal-priority paths to this receiver, queueing behind the selected path |

Filters determine what a receiver can request and what can leave the router. All three policies keep the package's intended receiver; another available chest does not take its delivery.

## Stopped deliveries

Right-click an endpoint with an empty hand to read its status. Machines also need the players who placed them to have access to the route and chests.

| What you see | What to check |
| --- | --- |
| Nothing leaves the supply chest | Connect a receiving chest with room. Check tube direction, air supply and router filters |
| Items slow down or stop in tubes | Charge the accumulator, shorten the line or run the bellows faster. Stay near the whole route |
| A batch waits behind another | Give the next section or router time to clear |
| Destination is full | Make room in its chest |
| Upper router gear flashes | The route or filters changed. Restore a valid path to the intended receiver; the router checks again once per second |
| A destination chest was replaced | The waiting batch belongs to the old chest. Break the section holding it to recover the items |
| Access is denied | Check land permissions and chest locks for the players who placed the machines |

Ordinary tubes wait for their broken connections to be restored. Routers can find a different path to the same receiver and resume automatically. Saving and restarting keep waiting batches. Breaking an occupied section drops its items.

Breaking a pneumatic machine removes its complete model, including moving gears, gates, rollers and printer parts. Nearby terrain refreshes automatically, including across chunk borders, with a final refresh after pending terrain work finishes. Accumulators and transport sections also clear their models when their chunks unload.

## Supported storage and goods

- Use ordinary single wooden chests. Other inventories, aged chests and decorated chests are unsupported.
- Solid items and tools can travel; tools keep their durability. Liquid containers, containers with contents, and goods that spoil or change over time are unsupported.
- Receivers request whatever their chests can accept. Use router filters to choose goods; stock targets are not available.
- Large builds share a limit of 1,024 loaded pneumatic parts and 64 travelling batches.
