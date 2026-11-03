# Logic & Industrial Automation

> Power circuits, logic gates, repeaters, pistons, hoppers, and harvesters.

## Industrial Logic Suite (v2.17.0)

Voxel Frontier includes a deterministic, bounded digital logic and automation engine. Circuits operate with **0 to 15 signal strength levels** and simulate at 10 Hz synchronously with the world clock.

```text
[Daylight Sensor] ──► [Power Wire (Signal 15)] ──► [Repeater (Delay 2 Ticks)] ──► [Piston]
                                                                                     │
[Storage Chest]   ◄── [Directional Hopper]     ◄── [Auto-Harvester] ◄────────────────┘
```

## Components Reference

### 1. Power Wires & Signal Transmission
* **Power Wire**: Low-profile surface wire transmitting signals up to 15 blocks. Signal attenuates by 1 per block travelled.
* **Levers**: Toggle switch delivering a continuous signal of 15.
* **Buttons**: Momentary pulse switches (Stone: 10 ticks / 1.0s; Wood: 15 ticks / 1.5s).
* **Pressure Plates**: Floor plates activated by intersecting living players or mobs. Dropped items are not part of this activation check.

### 2. Logic Gates & Signal Conditioning
* **Repeater**: Re-amplifies signal back to 15 and introduces adjustable delays (1 to 4 ticks). Prevents backward signal flow.
* **NOT Gate (Inverter)**: Inverts incoming signal state.
* **AND Gate**: Discrete block outputting signal 15 only when both designated inputs are active.
* **OR Gate**: Outputs signal 15 when either input is active.

### 3. Sensors
* **Daylight Sensor**: Outputs signal proportional to sun angle and sky clearance.
* **Crop Sensor**: Checks mature crops in the facing 3×3 area and outputs a signal while mature crops are detected.
* **Observer**: Watches the block behind its facing direction and emits a front pulse scheduled for **2 logic ticks (0.2 seconds)** when that state changes.

### 4. Actuators & Mechanical Transport
* **Power Lamp**: Emits light level 15 when powered.
* **Pistons & Sticky Pistons**: Mechanically pushes up to **12 contiguous blocks**. Sticky pistons pull one adjacent block back when retracting.
* **Directional Hopper**: transfer device that pulls from storage above and pushes toward its nozzle. It has no separate 27-slot inventory. Powering a hopper freezes item transfer.
* **Auto-Harvester**: While powered, checks the **front 3×3 area** on a four-tick schedule and transfers admitted harvests into a container below. Right-click toggles replanting; replanting consumes real seeds from the harvest or attached container. It preserves transaction ownership when output space or terrain admission fails.

## Related Pages

- [Farming & Agriculture](Farming)
- [Blocks & Items](Blocks-and-Items)
- [Crafting Guide](Crafting)

← [Building and Decoration](Building-and-Decoration) • [Wiki Home](Home) • [Transportation](Transportation) →

## Sources and scope

[src/Automation.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Automation.cpp) · [include/AutomationContent.inc](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/AutomationContent.inc).
