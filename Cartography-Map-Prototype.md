# Cartography Map Prototype

**Status:** Administrator-placed experiment.

This tests the actual game map on a plain surface in the world. The [Cartography Table](Cartography-Table) now provides a placeable machine with its own saved view and marker library. This older command prototype remains available separately.

## Place and use

1. As a server administrator, aim at a solid block in the normal world and run `/gearwrightmap place`.
2. Open the normal world map once so explored terrain is available in its cache.
3. In first-person view, aim at the raised surface. Click to share your explored map. Hold the left mouse button and move the mouse to pan; turn the wheel to zoom. Two wheel notches double or halve the map width. The minimap can stay open.
4. Right-click a hollow personal marker to register it on the table. Right-click a filled marker to release it, or left-click it to copy it to your map.
5. Use `/gearwrightmap status` to inspect the shared center and width. Use `/gearwrightmap remove` to clear the surface.

The surface faces the player who places it. Stand on that side and within six blocks to operate it. Claims and intervening blocks restrict interaction. Placing another surface replaces the first one.

## Shared view

The server controls the center and scale. Clicking, dragging or zooming selects that player's explored terrain as the shared source. Accepted changes and the source's visible terrain image are sent to everyone, including players who join later.

Everyone sees the same terrain from the last operator's map. Unknown areas use a plain warm paper color. Open or pan the ordinary map to populate more terrain. Newly generated map pixels can appear without waiting for the game to write its disk cache. The image moves immediately during gestures, with extra terrain buffered beyond every edge so small pans stay filled while a replacement arrives. Other viewers smoothly follow the server's shared view. The last complete image stays available if its source player leaves; another player's left click, drag or zoom selects a new terrain source.

The visible terrain and a small surrounding margin are shared. The source's map database remains on their client. The prototype respects the game's map permission.

## Shared markers

Your ordinary world-map markers appear as hollow icons on your view of the surface whenever they fall within its visible area. Aim at a hollow or filled icon to see its name beside the crosshair. Personal markers stay private until you right-click one to register it. Its icon fills in, and everyone can see the shared marker. No menu opens.

Left-click a filled marker to create a normal personal waypoint. A white message names the marker and confirms the copy once the server accepts it. It appears in the same place as the game's error messages. Right-click the marker to release it from the table. If you still have a personal original or copy there, it becomes hollow again on your view. Dragging from an icon pans without copying it. These actions require being in front of the table within six blocks and having claim use access.

Shared markers keep independent copies of their position, name, notes, color and icon. Editing or deleting a personal original or copy leaves the table marker intact. If you delete your local marker, left-click the filled marker to get a fresh copy. Releasing a table marker leaves all personal originals and copies intact.

Filled markers are shared; hollow previews come from your own native marker list and remain private. Player positions stay private. The shared library holds 256 markers; titles may contain up to 128 characters and notes up to 2,048. The surface previews up to 2,048 supported permanent personal markers. Machine-generated markers are future work.

## Automatic sleep

The live map wakes when a player approaches within 32 blocks. It stays awake while someone is within 40 blocks and sleeps ten seconds after the last viewer leaves. A sleeping surface shows its plain paper backing. Terrain processing pauses and the live image resources are released.

The server keeps the last complete image, center, zoom and terrain source. Returning viewers recover that view automatically, even if the last operator has left the server. If the source is still online, its map can update for nearby viewers while that player is elsewhere. `/gearwrightmap status` reports whether the surface is awake or asleep.

## Limits

Only one prototype surface exists per running server. The surface disappears on restart and replaces no blocks. Its shared marker library is saved with the world and returns when an administrator places a new prototype surface; removing the surface also retains that library. Personal copies use the game's normal waypoint saving.

Its width ranges from 16 to 16,384 blocks. At wide zoom levels, small terrain features lose detail. It uses a plain inclined rectangle rather than either proposed table design.

See [Surveying and Chemistry](Surveying-and-Chemistry) and [Workshop Machines](Workshop-Machines).
