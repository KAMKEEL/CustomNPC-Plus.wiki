# Ability System

The Ability System in CustomNPC+ lets you create and use combat abilities on both NPCs and Players. Abilities include melee attacks, energy projectiles, defensive moves, movement skills, and fully custom script-driven abilities — all with visual telegraphs, cooldowns, and combo chaining.

---

## Overview

- **Abilities:** Combat actions with configurable damage, range, cooldowns, wind-up times, and visual telegraphs. Both NPCs and Players can use them.

- **Chained Abilities:** Sequences of abilities executed as a combo with configurable delays between each step.

- **Ability Hotbar:** A HUD carousel where players assign and select abilities from up to 12 slots.

---

## Ability Types

CustomNPC+ includes **26 built-in ability types**:

### Melee
| Type | Type ID | Description |
|---|---|---|
| **Slam** | `ability.cnpc.slam` | Leap toward target with AOE damage on landing |
| **Heavy Hit** | `ability.cnpc.heavy_hit` | Powerful single-target melee strike |
| **Cutter** | `ability.cnpc.cutter` | Spinning melee attack |
| **Charge** | `ability.cnpc.charge` | Rush toward target at high speed |

### Energy / Projectile
| Type | Type ID | Description |
|---|---|---|
| **Projectile** | `ability.cnpc.projectile` | Generic projectile attack |
| **Orb** | `ability.cnpc.orb` | Energy projectile orb |
| **Disc** | `ability.cnpc.disc` | Spinning disc projectile |
| **Laser** | `ability.cnpc.laser_shot` | Laser shot |
| **Beam** | `ability.cnpc.beam` | Energy beam attack |
| **Sweeper** | `ability.cnpc.sweeper` | Wide sweeping energy attack |
| **Slicer** | `ability.cnpc.slicer` | Energy slicer projectile |

### Movement
| Type | Type ID | Description |
|---|---|---|
| **Dash** | `ability.cnpc.dash` | Quick evasive sidestep |
| **Teleport** | `ability.cnpc.teleport` | Instant teleportation (**NPC Only**) |

### AOE / Zone
| Type | Type ID | Description |
|---|---|---|
| **Shockwave** | `ability.cnpc.shockwave` | Ground-based AOE shockwave |
| **Vortex** | `ability.cnpc.vortex` | Vortex / whirlwind |
| **Hazard** | `ability.cnpc.hazard` | Environmental hazard zone |
| **Trap** | `ability.cnpc.trap` | Deployable trap zone |
| **Effect** | `ability.cnpc.effect` | Apply potion effects to targets |

### Defensive
| Type | Type ID | Description |
|---|---|---|
| **Guard** | `ability.cnpc.guard` | Defensive blocking stance |
| **Counter** | `ability.cnpc.counter` | Counter-attack on incoming damage |
| **Dodge** | `ability.cnpc.dodge` | Evasive dodge |
| **Shield** | `ability.cnpc.shield` | Protective energy shield |
| **Dome** | `ability.cnpc.dome` | Protective energy dome |
| **Wall** | `ability.cnpc.wall` | Energy wall barrier |

### Custom
| Type | Type ID | Description |
|---|---|---|
| **Custom** | `ability.cnpc.custom` | Fully script-driven — define all behavior via scripting hooks |

> **Note:** All types are available to both NPCs and Players except **Teleport**, which is NPC-only.

---

## Ability Properties

These properties are configurable on every ability through the GUI or scripting:

### General
| Property | Description |
|---|---|
| **Name** | Unique identifier used for commands and file naming |
| **Display Name** | Cosmetic name shown in GUIs (falls back to Name if empty) |
| **Enabled** | Whether the ability is active and usable |
| **Allowed By** | Who can use this ability: `NPC Only`, `Player Only`, or `Both` |

### Timing
| Property | Description |
|---|---|
| **Cooldown** | Ticks before the ability can be used again (20 ticks = 1 second) |
| **Wind Up** | Preparation/charging phase before the ability fires |
| **Interruptible** | Can the ability be interrupted by damage during wind-up? |
| **Dazed** | Stun duration (in ticks) if interrupted during wind-up |

### Range & Targeting
| Property | Description |
|---|---|
| **Min / Max Range** | Distance in blocks for ability activation |
| **Targeting Mode** | `Aggro Target`, `Self`, `AOE Self`, `AOE Target` |
| **Target Filter** | Who gets affected in AOE: `Allies`, `Enemies`, `All` |

### Movement & Rotation
| Property | Description |
|---|---|
| **Lock Movement** | Freeze caster movement during: `None`, `Wind Up`, `Active`, or `Both` |
| **Rotation Mode** | `Free` (normal), `Locked` (frozen facing), `Track` (follows target) |
| **Rotation Phase** | When rotation mode applies: `None`, `Wind Up`, `Active`, or `Both` |
| **Track Speed** | How fast tracking follows the target (0 = instant) |

### Combat
| Property | Description |
|---|---|
| **Ignore I-Frames** | Bypasses target invulnerability frames |
| **Invulnerable Mode** | When the caster is invulnerable: `None`, `Wind Up`, `Active`, or `Both` |
| **Weight** | How likely an NPC is to pick this ability (higher = more likely) |

### Burst Mode
| Property | Description |
|---|---|
| **Burst Enabled** | Fire the ability multiple times in rapid succession |
| **Burst Amount** | Number of shots per burst |
| **Burst Delay** | Ticks between each burst shot |

### Toggle Mode
| Property | Description |
|---|---|
| **Toggle States** | Number of toggle states (0 = not toggleable, 1+ = toggleable) |

### Magic Data
| Property | Description |
|---|---|
| **Magic Types** | Associated magic type IDs for damage splitting (works with the Attribute System) |
| **Damage Splits** | Ratio of damage allocated to each magic type |

---

## Execution Phases

Every ability follows this lifecycle:

```
IDLE → WINDUP → ACTIVE → Complete
                  ↓ (if interrupted)
                DAZED
```

| Phase | What Happens |
|---|---|
| **IDLE** | Not executing |
| **WINDUP** | Charging up — telegraph is visible, can be interrupted |
| **ACTIVE** | Executing — damage and effects happen |
| **DAZED** | Stunned after being interrupted during wind-up |

**Flow:**
1. Ability starts → telegraph spawns, wind-up animation plays
2. Wind-up ends → ability executes (ACTIVE phase)
3. Targets are hit → damage applied
4. Ability completes → cooldown begins
5. *(If interrupted during wind-up → enters DAZED state instead)*

---

## Telegraph System

Telegraphs are visual warnings shown during the wind-up phase, previewing where an ability will land.

<img width="854" height="480" alt="2026-03-09_14 45 10" src="https://github.com/user-attachments/assets/e5f4a541-bdf4-4623-8e8f-f280a3ebd960" />

### Shapes
| Shape | Parameters | Description |
|---|---|---|
| **Circle** | Radius | Filled circle area |
| **Ring** | Radius, Inner Radius | Donut shape |
| **Line** | Length, Width | Rectangle |
| **Cone** | Length, Angle | Fan / wedge shape |
| **Point** | — | Single point indicator |
| **Square** | Radius (half-size) | Filled square |
| **None** | — | No telegraph |

### Telegraph Settings
- **Show Telegraph** — Enable/disable visibility
- **Wind Up Color** — Color of the telegraph
- **Telegraph Active Ticks** — How long it's visible
- **Sync With Duration** — Match timing to ability duration

---

## Cooldown System

- **Global Cooldown:** Using any ability triggers a shared cooldown for all abilities.
- **Per-Ability Cooldown:** Only the used ability goes on cooldown (enable per ability).
- **Ignore Cooldown:** Some abilities can skip cooldown entirely.

The HUD shows cooldown progress with a color overlay: **Red** (just started) → **Orange** → **Yellow-Green** → **Green** (ready).

---

## Player Abilities

### Unlocking Abilities
Players receive abilities through commands (see [Commands](#commands)). Once unlocked, abilities appear in the player's ability list and can be assigned to hotbar slots.

### Ability Hotbar

The Ability Hotbar is a HUD carousel with **12 assignable slots**.

<img width="854" height="480" alt="2026-03-09_14 47 06" src="https://github.com/user-attachments/assets/23ca5e9d-d799-4a28-8af0-034eeb7eead5" />

- **Cycle** through abilities using keybinds or scroll wheel + HUD key
- **Double-press** within 10 ticks to cancel an active ability
- Only filled slots appear in the carousel

### Keybinds

Configure these in Minecraft's **Settings → Controls** menu:

| Keybind | Default | Action |
|---|---|---|
| **Ability HUD Key** | Left Alt | Hold to show hotbar (when not set to always show); hold + scroll wheel to cycle |
| **Ability Next** | Unbound | Cycle to the next ability |
| **Ability Previous** | Unbound | Cycle to the previous ability |

### Configuring the Hotbar HUD

You can customize the hotbar appearance through the **in-game HUD Editor**:

**How to open:**
1. Press the **CNPC+ Inventory Key** (default: `N`)
2. Click the **Settings** tab
3. Click **Edit** next to "HUD"

<img width="854" height="480" alt="2026-03-09_14 45 50" src="https://github.com/user-attachments/assets/ef766e3c-756d-4890-b6ec-8ff75c57c2ef" />

**In the HUD Editor you can:**
- **Drag** the hotbar to reposition it anywhere on screen
- **Resize** by dragging the corner handle (50% to 300% scale)
- **Click setting buttons** to toggle options:

| Button | Options | Description |
|---|---|---|
| **Orientation** | Vertical / Horizontal | Direction the hotbar displays |
| **Texture** | Circle / Square | Shape of the ability slots |
| **Slots** | 3 / 5 / 7 | How many slots are visible at once |
| **Text Position** | Above or Below (horizontal) / Left or Right (vertical) | Where ability names appear |
| **Show** | Always / Hold Key | Always visible or only when holding the HUD key |
| **Text** | Shown / Hidden / Held | When ability names appear (always, never, or only when holding HUD key) |

### Assigning Abilities to the Hotbar

1. Press the **CNPC+ Inventory Key** (default: `N`)
2. Click the **Abilities** tab
3. Drag abilities from your unlocked list into the 12 hotbar slots

<img width="854" height="480" alt="2026-03-09_14 47 52" src="https://github.com/user-attachments/assets/fa76ac78-c0e9-435a-975e-b2e47af3d309" />

### Player Ability Conditions

Certain conditions can restrict when a player can activate an ability:

| Condition | Description |
|---|---|
| **HP Threshold** | Requires health above/below a percentage or flat value |
| **Item Check** | Requires holding or wearing a specific item |
| **Quest Completed** | Requires completing a specific quest |
| **Has Effect** | Requires having a specific CustomEffect active |

---

## NPC Abilities

NPCs use abilities differently from players:

- NPCs have **multiple ability slots** and the system picks one via **weighted random selection**
- **Conditions** determine when an NPC will use specific abilities during combat
- Configure through the NPC editor: **Advanced → Abilities**

<img width="854" height="480" alt="2026-03-09_14 48 08" src="https://github.com/user-attachments/assets/570a5a7b-b534-43a9-93b7-e28e80907ec8" />
<img width="854" height="480" alt="2026-03-09_14 48 15" src="https://github.com/user-attachments/assets/b6f56d19-6f0e-4ccc-83a4-ee2fdc18be51" />

### NPC Ability Conditions

| Condition | Description |
|---|---|
| **HP Threshold** | Trigger when NPC health is above/below a percentage |
| **Hit Count** | Trigger after the NPC has been hit a certain number of times within a time window |
| **Item Check** | Trigger based on held item or equipment |

> **Note:** `Quest Completed` and `Has Effect` conditions are player-only and will not work on NPCs.

---

## Chained Abilities

Chained Abilities let you link multiple abilities into a combo sequence.

<img width="854" height="480" alt="2026-03-09_14 49 50" src="https://github.com/user-attachments/assets/38d66620-5239-4ebd-bb84-bbd853e18642" />

### Properties
| Property | Description |
|---|---|
| **Name** | Unique identifier |
| **Display Name** | Cosmetic name |
| **Enabled** | Whether the chain is active |
| **Wind Up All** | Each ability in the chain uses its own wind-up |
| **Cooldown** | Chain-level cooldown (shared across the full combo) |
| **Min / Max Range** | Range requirements |
| **Allowed By** | `NPC Only`, `Player Only`, or `Both` |
| **Weight** | Selection weight for NPC random selection |

### Chain Entries
Each step in the chain specifies:
| Property | Description |
|---|---|
| **Ability** | Which ability to execute |
| **Delay** | Ticks to wait before this step starts |
| **Inline** | Whether this step overlaps with the previous one |

### How Chains Work
- Conditions are checked **once** at the start of the chain
- Individual ability conditions are **skipped** during chain execution
- The entire chain shares a **single cooldown**

---

## Ability Icons

Abilities can have custom multi-layered icons for the HUD:

<img width="854" height="480" alt="2026-03-09_14 50 38" src="https://github.com/user-attachments/assets/57b440d6-47e8-4fdf-9e7a-31db25267a42" />

- Up to **3 texture layers** per icon, each with its own texture, UV coordinates, and tint color
- **Animation** support with configurable frame count and timing
- **Per-state icons** for toggle abilities (different icon per toggle state)
- If no custom icon is set, a default fallback icon is used

---

## Commands

All ability commands use `/kam ability`. Requires **operator level 2** or the permission node `cnpc.kamkeel.ability`.

### List Custom Abilities
```
/kam ability list
```
Lists all custom abilities with their type IDs.

### List Ability Types
```
/kam ability types
```
Lists all registered ability types.

### Get Ability Info
```
/kam ability info <name or uuid>
```
Displays info about an ability: name, type, cooldown, wind up, range, telegraph, and allowed by.

### List Built-In Player Abilities
```
/kam ability prebuilts
```
Lists all built-in abilities available for players.

### Give Ability to Player
```
/kam ability give <player> <ability>
```
Gives an ability to a player. The ability must allow player usage.
- Example: `/kam ability give Steve slam`

### Remove Ability from Player
```
/kam ability remove <player> <ability>
```
Removes an ability from a player.
- Example: `/kam ability remove Steve slam`

### Give Chained Ability
```
/kam ability giveChain <player> <chain>
```
Gives a chained ability to a player.
- Example: `/kam ability giveChain Steve combo1`

### Remove Chained Ability
```
/kam ability removeChain <player> <chain>
```
Removes a chained ability from a player.

### List Player's Abilities
```
/kam ability player <player>
```
Lists all abilities unlocked for a player. The selected ability is marked with `>`.

### Reload Abilities
```
/kam ability reload
```
Reloads all abilities and chained abilities from disk.

### Delete Custom Ability
```
/kam ability delete <name>
```
Deletes a custom ability by name.

---

## Scripting

All ability types fire script events that you can hook into for custom behavior. The **Custom** ability type (`ability.cnpc.custom`) has no built-in behavior — everything is defined through these hooks.

### Script Events

| Hook Name | Cancelable | When It Fires |
|---|---|---|
| `abilityStart` | Yes | Ability begins (enters wind-up) |
| `abilityExecute` | Yes | Wind-up ends, ability enters active phase |
| `abilityTick` | No | Every tick during execution |
| `abilityHit` | Yes | Ability hits a target |
| `abilityComplete` | No | Ability finishes |
| `abilityInterrupt` | No | Interrupted by damage during wind-up |
| `abilityToggle` | Yes | Toggle ability changes state |
| `abilityToggleTick` | No | Every 10 ticks while toggle is active |

### Available Objects

**In all events:**
| Object | Type | Description |
|---|---|---|
| `entity` | IEntityLivingBase | The caster |
| `player` | IPlayer | The caster (if player, otherwise null) |
| `npc` | ICustomNpc | The caster (if NPC, otherwise null) |
| `ability` | IAbility | The ability being used |

**In `abilityHit`:**
| Object | Type | Description |
|---|---|---|
| `target` | IEntityLivingBase | The entity that was hit |
| `damage` | float | Damage dealt (modifiable) |
| `knockback` | float | Knockback applied (modifiable) |
| `knockbackUp` | float | Upward knockback (modifiable) |

**In `abilityToggle`:**
| Object | Type | Description |
|---|---|---|
| `oldState` | int | Previous toggle state |
| `newState` | int | New toggle state |

**In `abilityTick`:**
| Object | Type | Description |
|---|---|---|
| `phase` | int | Current execution phase |
| `tick` | int | Current tick within phase |

### Custom Ability Properties (Scripting API)

Custom abilities (`ability.cnpc.custom`) have additional properties you can configure via the API:

| Method | Description |
|---|---|
| `getDurationTicks()` / `setDurationTicks(int)` | Duration of the active phase |
| `getTelegraphShapeType()` / `setTelegraphShapeType(int)` | Telegraph shape (0=Circle, 1=Ring, 2=Line, 3=Cone, 4=Point, 5=Square, 6=None) |
| `getTelegraphActiveTicks()` / `setTelegraphActiveTicks(int)` | How long the telegraph displays |
| `getTelegraphRadius()` / `setTelegraphRadius(float)` | Radius for Circle/Ring/Square |
| `getTelegraphInnerRadius()` / `setTelegraphInnerRadius(float)` | Inner radius for Ring |
| `getTelegraphLength()` / `setTelegraphLength(float)` | Length for Line/Cone |
| `getTelegraphWidth()` / `setTelegraphWidth(float)` | Width for Line |
| `getTelegraphAngle()` / `setTelegraphAngle(float)` | Angle for Cone |

---

## Permission Nodes

| Permission | Description |
|---|---|
| `cnpc.kamkeel.ability` | Access to all `/kam ability` commands |
| `cnpc.kamkeel.*` | Universal access to all `/kam` commands |
| `customnpcs.global.ability` | Create/edit/delete custom abilities (GUI) |
| `customnpcs.npc.advanced.abilities` | Edit NPC ability configuration (GUI) |
