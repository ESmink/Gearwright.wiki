# Cartography Table

If a waypoint's map icon is unavailable, the table shows a circle in the waypoint's color.

The Cartography Table is available in the creative inventory and receives reports from Worldspike.

The Cartography Table stores shared map markers and displays explored terrain in the world. Three temporal gears beneath the desk directly drive the shoulder, forearm and stamp rods. A braced rear crossrail and an underside header support all three pylons. Upper clutches, brakes and belts control the arm, with a short helical cam stroke for the stamp. Keep a stable [Rift Generator](Rift-Machinery) within 24 blocks in the same claim for marker work. Reading, panning and zooming the map are manual.

## Place the table

The placement ghost shows the desk and its arm before you click. Walk around the target block to change the facing. A red ghost means the table cannot be placed there. Check the space over both halves as well as the two floor positions.

Find **Cartography Table** in the general or **Gearwright** creative tab. Place it in the normal world with two blocks of width, two blocks of height and one block of depth clear. Any facing variant can be placed; the desk turns toward you. The frame, moving mechanism and map stay aligned in every direction. All four occupied cells must be loaded, free of obstructions and accessible under the claim's building permissions.

Each table saves its own map center, zoom and marker library. Breaking or picking a table carries that state in its item; replacing it restores the view and markers. Tables have independent libraries.

## Move the map

Open your ordinary world map once to populate its explored-terrain cache. Stand in front of the table within six blocks, in first person. Left-drag its surface to pan and turn the wheel to zoom. Two wheel notches double or halve the width, between 16 and 16,384 blocks across. Claim use access and a clear line of sight are required.

Everyone sees the same center, zoom and terrain from the last operator's explored map. Placing a fresh table selects the placer's terrain. Clicking, dragging or zooming selects that operator as the source. The terrain image moves immediately, with a small margin beyond the visible edges to keep small pans filled while the next image arrives. Unexplored areas show plain warm paper.

The last complete image remains available during the server session if its source leaves. After a restart or table unload, the saved view and markers return; click the surface to select a terrain source again. The table does not save or merge players' terrain databases. Open or pan the ordinary map to make more terrain available. The game's map permission still applies.

When a visible marker is registered, copied or released, the arm reaches its position, presses the stamp, lifts and folds behind the upper paper edge. A full cycle takes about 1.4–2 seconds; the stamp lowers, holds and returns in 0.4 seconds. The folded arm, supported drives and map shelf remain visible while parked, leaving the paper clear. Marker changes apply immediately. While the arm is moving or withdrawing, further marker actions skip their animation. Nothing waits to play after it returns to rest. The next action at rest starts a fresh cycle.

Quiet gear and bearing contacts, clutch seats, cam movement and a damped paper-and-wood stamp follow the arm's actual movement. The sounds reach up to five blocks and stop at rest. Withdrawal follows the reversed movement; late arrivals do not replay missed contacts.

You can keep navigating while it works. Changing the view during an approach makes the arm retrace its path to rest. If it has already begun lifting, it finishes returning normally. Personal marker actions leave pan and zoom under your control. Machine delivery can recenter an off-screen marker, preserving the current zoom.

## Receive a Worldspike report

Place a [Worldspike](Ground-Surveyor) within 16 blocks. A completed survey sends a cyan pin to the nearest accessible loaded table. Everyone looking at the table sees the shared pin. If the pin is off-screen, the view recenters at its current zoom.

## Share and copy markers

Your personal world-map markers appear as hollow icons whenever they fall within the table's visible area. These previews stay private. Aim at an icon to see its name beside the crosshair.

- **Right-click a hollow marker** to register it on this table. It fills in and becomes visible to everyone.
- **Left-click a filled marker** to copy it to your personal map. A white message in the game's normal error-message area confirms the copy and names it.
- **Right-click a filled marker** to release it from this table. Personal originals and copies remain intact.

Dragging from an icon pans without copying. No menu opens.

Shared markers hold independent copies of position, name, notes, color and icon. Editing or deleting a personal original or copy leaves the table marker intact. If you delete your local marker, copy the filled marker again to get a fresh one. Releasing a shared marker never deletes anyone's personal copy.

Each table holds up to 256 markers, with titles up to 128 characters and notes up to 2,048 characters. The surface previews up to 2,048 supported permanent normal-world personal markers. Player positions remain private. Personal copies use the game's normal waypoint saving.

## Automatic sleep

The live map wakes when a player approaches within 32 blocks. It stays awake while someone remains within 40 blocks and sleeps ten seconds after the last viewer leaves. Sleeping shows plain paper and releases the live image resources while terrain processing pauses. The server retains the last complete image during the session. If its source is still online, that player's client can supply updates while they are elsewhere.

The older administrator [Cartography Map Prototype](Cartography-Map-Prototype) remains available as a separate experiment. Its saved shared-marker library is unchanged and is independent of placed tables.

See [Surveying and Chemistry](Surveying-and-Chemistry) and [Workshop Machines](Workshop-Machines).
