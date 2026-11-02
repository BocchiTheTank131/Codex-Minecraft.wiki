# Transportation & Boats

> Wooden boats, water buoyancy, hydrodynamic steering, and boarding.

## Craftable Wooden Boats (v2.14.0)

![Wooden Boats Fleet](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/transportation/boats.png)

*The six craftable wooden boat families resting on open water.*

## Boat Mechanics & Handling

Crafted from 5 matching Planks in an open U-shape across the six wood varieties (Oak, Birch, Spruce, Jungle, Acacia, Dark Oak).

* **Buoyancy & Hydrodynamics**: Boats feature fixed-step buoyancy simulation, hydrodynamic drag, and steering momentum.
* **Boarding & Exiting**:
  * **Board**: Right-click the wooden hull on open water.
  * **Steer**: Use `W`/`S` for acceleration/reverse and `A`/`D` to steer.
  * **Disembark**: Press `Left Shift` to request dismount. If no safe exit is found, you remain seated.
  * **Recovery**: Attacking an unoccupied boat recovers it as an inventory item.
* **Persistence**: Placed boats are persisted in world saves and maintain their heading and coordinates.

## Related Pages

- [Maps & Waypoints](Maps-and-Waypoints)
- [Crafting Guide](Crafting)
- [Controls](Controls)

← [Logic and Automation](Logic-and-Automation) • [Wiki Home](Home) • [Maps and Waypoints](Maps-and-Waypoints) →



## Sources and scope

[src/Transportation.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Transportation.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
