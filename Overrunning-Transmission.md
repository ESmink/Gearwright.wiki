# Overrunning Transmission

The Overrunning Transmission is a one-way automatic coupling for Vintage Story mechanical power. Use it between an unreliable source and a shared workshop shaft. It lets the source drive the workshop when it is faster, then freewheels when the workshop overtakes it.

## Placement

Place the block inline by clicking the axle on the source side. That side becomes the input; the opposite side is the output. Break and replace the block from the other end if the input is on the wrong side.

The input and output are permanent, separate Vanilla mechanical networks. Connecting or disconnecting either side does not make the block merge or split those networks.

## Operation

- The ratchet engages when the signed input speed leads the output in its allowed direction.
- While engaged, a bounded server-authoritative exchange slows the input and accelerates the output toward the same local shaft speed.
- If the output is faster, the input stops, or the input reverses, the ratchet freewheels and transfers no rotation.
- Another mechanical path that already joins both ends bypasses the coupling.
- The block stores no energy. Add a [Small Flywheel](Small-Flywheel) if the workshop must coast through a loss of input.

The oak input ratchet, output spider, and three tin-bronze pawls follow the two live mechanical-network angles. During overrun, each pawl rises and drops from the actual relative tooth phase rather than playing a fixed animation.

## Crafting

The block uses a vanilla Transmission and Wooden Axle, two Tin Bronze Plates, resin, fat, and a hammer. Tin bronze is the lowest metal tier used because the teeth, pawls, springs, and bearing shells take repeated impact.
