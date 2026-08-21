# Portal Flux Energy (WIP)

> **Status: Work in Progress**  
> Playable for testing. Balance, GUI, and recipes may still change.

Portal Flux is an **Forge Energy (FE)** system: multiblock reactor → energy cell → charger → tools.

## Multiblock: 5×5×5 hollow reactor

Build a hollow cube:

| Part | Where |
|------|-------|
| **Flux Casing** | All edges & corners |
| **Reinforced Flux Glass** | Face interiors |
| **Flux Controller** | Front face center (opens GUI) |
| **Flux Energy Port** | Rear face center (FE output, faces outward) |
| **Flux Coils ×4** | Remaining face centers |
| **Air** | Inner 3×3×3 chamber |

Right-click any part of a valid structure to open the controller GUI. Use the **Hologram** button to preview layers / mark wrong blocks (red).

## Coil tiers (important)

The **weakest** of the four coils sets reactor output.

| Tier | FE/t (base) | How to unlock |
|------|-------------|---------------|
| T1 Basic | 160 | Default coil |
| T2 Advanced | 320 | **Advanced Coil Upgrade** |
| T3 Quantum | 640 | **Quantum Coil Upgrade** |

### How to upgrade (1.2.3+)

1. Hold the upgrade item.
2. **Right-click any reactor part** (coil, casing, glass, port, or controller).
3. All matching coils upgrade at once (1 item per coil). Keep 4 upgrades for a full tier.
4. **Shift + right-click** a single coil to upgrade only that one.
5. You get an action-bar message, sound, and particles.

## Reactor GUI

- **Fuel** — portal catalysts / ingots (see fuels in-game)
- **Coolant** — Flux Coolant Cells (auto-used when hot)
- **Modules** — Output / Efficiency / Cooling / Capacity (one each)
- **Power** — 25% / 50% / 75% / 100%
- **AUTO** — stop generation when storage is full
- **Hologram** — cycle structure overlay

At **1000** heat the reactor safely shuts down until it cools to **550**.

## Machine chain

1. **Flux Reactor** generates FE into its buffer / port  
2. Pull FE from the **Energy Port** with cables  
3. Store in **Flux Cell**  
4. Charge tools in **Flux Charger**  
5. **Portal Flux Pickaxe** spends FE instead of durability  

## Modules

| Module | Effect |
|--------|--------|
| Output | +25% FE/t (more heat) |
| Efficiency | +25% fuel lifetime |
| Cooling | +5 heat dissipation / tick |
| Capacity | +1,000,000 FE buffer |

---

[Русский](Portal-Flux-Energy-RU) · [Home](Home-EN)
