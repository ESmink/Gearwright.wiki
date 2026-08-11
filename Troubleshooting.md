# Troubleshooting

Look at a pipe to read its open ports, content, stored amount, pressure, and network status. Check the device at the end of the line as well as the source.

| Problem | What to check |
| --- | --- |
| No liquid enters from a barrel | The Copper Pipe Nozzle must touch the barrel, the barrel must be unsealed and non-empty, and the liquid must match any content already in the pipes. Put the barrel above the nozzle to provide pressure. |
| Adjacent pipes do not connect | Both touching faces need open ports. Use a wrench on the closed face. |
| Water disappears | Find a side- or downward-facing open port or nozzle aimed at air. Close the port with a wrench or add a copper plate flange. |
| A top outlet appears to do nothing | Top outlets are overflows. They keep the pipe's normal 10 L and release only excess liquid. |
| The network reports different or mismatched contents | Separate the networks or drain one completely before connecting them. A network never mixes two contents. Check containers and Creative Pipe Sources too. |
| The network reports different sources | Two unlike sources are trying to fill the same empty network. Disconnect or reconfigure one source. |
| The network is waiting for chunks | An open connection reaches an unloaded chunk. Load the connected pipe route to resume it. |
| A sprinkler does not turn | It needs liquid, at least 1 kPa at its pipe, and farmland one to four blocks below. Steam does not pass through it. |
| A sprinkler has too little reach | Read its local pressure. Reach increases at 25, 50, and 75 kPa. Raise the water source, shorten the route, close leaks, or reduce other active branches. |
| An Irrigator Pipe cannot be placed | The run must be horizontal and must have enough solid ceiling positions to leave no more than three consecutive unsupported pipes. Also check for a content mismatch at either end. |
| An Irrigator Pipe broke after building changes | A required ceiling support was removed. Restore a valid support layout before replacing the pipe. |
| Crops die after irrigation | The network carried something other than fresh water. Drain it fully before filling it with fresh water. |
| Steam will not enter a barrel or irrigation device | This is intentional. Steam only works with Gearwright-aware gas equipment and air vents. |
| Pipes creak at high pressure | Creaking starts around 100 kPa as a warning. Pipes do not break from pressure in this release. |
| A Creative Pipe Source does not fill the line | Right-click it, choose content that matches the network, and set pressure above 0 kPa. |

## Useful status messages

- **Pipe network is empty:** connect a usable source or fill the adjacent unsealed container.
- **Pipe network is settling pressure and contents:** wait for the line to fill; check for leaks if it never settles.
- **The network has no pressure:** raise or refill the source, increase the Creative Pipe Source setting, or close an outlet.
- **No usable liquid container is connected:** check the nozzle's adjacent block and unseal a barrel.
- **Steam cannot enter a Vintage Story liquid container:** vent it or use a Gearwright gas device instead.
