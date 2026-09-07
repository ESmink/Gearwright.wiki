# Overrunning Transmission

The Overrunning Transmission is a one-way automatic coupling for Vintage Story mechanical power. Use it between an unreliable source and a shared workshop shaft. It lets the source drive the workshop when it is faster, then freewheels when the workshop overtakes it.

## Placement

Place the block inline by clicking the axle on the source side. That side becomes the input; the opposite side is the output. Break and replace the block from the other end if the input is on the wrong side.

The input and output are permanent, separate Vanilla mechanical networks. Connecting or disconnecting either side does not make the block merge or split those networks.

## Operation

- The ratchet engages when the input is measurably faster than the output in their current operating direction.
- Once locked, it is slightly sticky. A small output-side speed lead is corrected instead of opening the ratchet, preventing chatter around equal speed.
- The ratchet releases when the output leads by 0.012 local speed, about 5.7 RPM at a direct 1:1 shaft connection.
- The server tracks angular lag from the locked tooth. Correction increases as the input tooth advances into a pawl, reaches full strength at 12% of one tooth pitch, and can use up to four times the ordinary contact response to prevent visible tooth phasing under output load.
- Every correction remains bounded and applies equal-and-opposite speed changes to the two networks. The transmission does not create momentum.
- Reverse rotation works automatically. The driving input establishes the handedness; if the input is stopped, the moving output supplies it while freewheeling.
- The fifteen sloped brass tooth faces and all three tin-bronze pawls mirror together. The frame, hubs, shafts, and network angles do not mirror.
- Another mechanical path that already joins both ends bypasses the coupling.
- The block stores no energy. Add a [Small Flywheel](Small-Flywheel) if the workshop must coast through a loss of input.

The input wheel has four oak supports, a continuous oak ring, and fifteen brass ramps and locking shoulders. The output carrier uses three broad oak arms, tin-bronze joint braces, three simple contact sticks, and separate leaf springs. Fifteen teeth divide evenly across the three arms, so every pawl reaches the same tooth phase at the same time.

The two rotors follow their live mechanical-network angles. During overrun, pawl lift comes from their directed relative angle rather than a canned animation: each contact stick climbs gradually, reaches its peak late, drops quickly after clearing the tooth, and carries its follower cap with it. The leaf spring flexes by a smaller amount. This remains correct when either side changes speed, stops, or reverses.

## Crafting

The block uses a vanilla Transmission and Wooden Axle, one Brass Plate, one Tin Bronze Plate, resin, fat, and a hammer. Brass is used for the smooth ramps and locking shoulders. Tin bronze is the lowest suitable tier for the impact-loaded pawls, springs, fasteners, and bearing shells. Brass teeth never run directly against brass pawls.
