# Item Attribute System

The Item Attribute System lets you enhance items with custom modifiers using commands and permission nodes—no GUIs required. Attributes are stored in the item's NBT under the `"RPGCore"` tag, with separate sub-tags for standard attributes, magic attributes, and requirements. They can be on held items or armors.

---

## Overview

Attributes modify various aspects of gameplay, including damage, defense, health, and special magic effects. The system supports three primary components:

- **Standard Attributes:**  
  Stored under the `"Attributes"` tag. These include flat values and percentage modifiers for things like Health, Main Attack Damage, and Neutral Damage.

- **Magic Attributes:**  
  Stored under the `"Magic"` tag. These require an additional `magicID` parameter and include keys such as Magic Damage, Magic Boost, Magic Defense, and Magic Resistance.

- **Requirements:**  
  Attached under the `"Requirements"` tag, these conditions determine whether the attributes take effect (e.g., active quests).

---

## NBT Structure

Each item's NBT data is organized as follows:
RPGCore 
- ├─ Attributes // Non–magic attribute values (e.g., main_attack, health) 
- ├─ Magic // Magic attribute values (organized by attribute key and magicID) 
- └─ Requirements // Conditions for attributes to be active

---

## Commands

All attribute commands are managed via the `/kam attribute` command. The available sub-commands include:

### List Attributes
`/kam attribute list [page]`
Permission: `cnpc.kamkeel.attribute.list`
- **Description:** Lists all registered attributes (both standard and magic).
- **Usage:** Optionally specify a page number.
- **Permission:** `cnpc.kamkeel.attribute.list`

### Apply Attribute
`/kam attribute apply <attribute> <value> [magicID]`
Permission: `cnpc.kamkeel.attribute.apply`
- **Standard Attributes:**  
  Example:  `/kam attribute apply main_attack 5`
  Applies a flat bonus of 5 to the `main_attack` attribute on your held item.
- **Magic Attributes:**  
  Example: `/kam attribute apply magic_damage 3 101`
  Applies a magic attribute with a value of 3 to the `magic_damage` attribute using magic ID `101`.

### Remove Attribute
`/kam attribute remove <attribute> [magicID]`
Permission: `cnpc.kamkeel.attribute.apply`
- **Standard Attributes:**  
  Example: `/kam attribute remove main_attack`
  Removes the `main_attack` attribute from your held item.

### Manage Requirements
`/kam attribute requirement <apply|remove> <requirement> [value]`
  Example: `/kam attribute requirement apply quest_active 2`
  Applies a requirement (such as an active quest) with the specified value.

## Viewing ToolTips

CNPC+ provides a detailed tooltip for items with attributes. To view the tooltip:
- **Keybind:** Hold down the CNPC+ key while hovering over an item.
- **Tooltip Contents:**  
  - **Base Attributes:** Primary values like Health, Main Attack Damage, Neutral Damage.
  - **Modifiers:** Percentage boosts such as Main Attack Boost and Neutral Boost.
  - **Stats & Info:** Additional data such as Critical Chance and Critical Damage.
  - **Magic Attributes:** Details of magic-based attributes, including Magic Damage, Magic Boost, Magic Defense, and Magic Resistance, along with their associated magic IDs.
  - **Requirements:** Displays any applied requirements and indicates whether they are met.

This dynamic tooltip helps players quickly assess the attribute effects on their equipment.

## Attribute Damage Calculator

Damage in CNPC+ is calculated by combining physical, magic, and neutral components. The system is configurable—you can disable attributes entirely or adjust the impact of critical hits via settings.

1. **Main Attack Calculation**  
   - **Purpose:** Boost your base (physical) damage.  
   - **How it Works:**  
     - Adds a **flat bonus** (*mainAttack*) to your damage.
     - Applies a **percentage boost** (*mainAttackBoost*) to your base damage.
   - **Simplified Formula:**  
     ```
     modifiedDamage = baseDamage * (1 + mainAttackBoost) + mainAttack
     ```
     *Example:* For a base damage of 10, a 20% boost (0.20), and a flat bonus of 5:  
     ```
     modifiedDamage = 10 * 1.20 + 5 = 12 + 5 = 17
     ```

2. **Magic Damage Allocation**  
   - **Purpose:** Convert a portion of the modified damage into magic damage.  
   - **How it Works:**  
     - A **split ratio** determines what fraction of your modified damage goes to each magic type.
     - Any **extra magic bonuses** are added.
     - The remainder is treated as **leftover damage**.
   - **Simplified Formulas:**  
     ```
     magicDamage = modifiedDamage * splitRatio + extraMagic
     leftoverDamage = modifiedDamage * (1 - totalSplitRatio)
     ```

3. **Neutral Damage Calculation**  
   - **Purpose:** Enhance the leftover damage using neutral attributes.  
   - **How it Works:**  
     - The leftover damage is increased by a **percentage boost** (*neutralBoost*) and a **flat bonus** (*neutralAttack*).
   - **Simplified Formula:**  
     ```
     neutralDamage = leftoverDamage * (1 + neutralBoost) + neutralAttack
     ```

4. **Final Damage and Critical Hits**  
   - **Purpose:** Combine the neutral and magic damage, then apply a critical hit multiplier if triggered.  
   - **How it Works:**  
     - If a critical hit occurs (based on *criticalChance*), then:
       ```
       finalDamage = (neutralDamage + magicDamage) * criticalMultiplier + criticalDamageBonus
       ```
     - Otherwise:
       ```
       finalDamage = neutralDamage + magicDamage
       ```
   - **Configuration:**  
     Critical hit impact is adjustable (e.g., via `ConfigMain.AttributesCriticalBoost`).

*Configuration Options:*  
- **Disable Attributes:** Can be toggled with a config (e.g., `ConfigMain.AttributesEnabled`).  
- **Adjust Critical Impact:** Modify parameters like `ConfigMain.AttributesCriticalBoost` to change critical hit effects.

This simplified breakdown shows that your final damage is determined by:
- Modifying the base damage with main attack bonuses,
- Splitting some of that damage into magic components,
- Enhancing any leftover damage neutrally, and
- Optionally boosting the total with critical hit multipliers.


## Built-In Attributes in CNPC+

The following attributes are built into CNPC+:

- **Health:**  
  - **Key:** `health`  
  - **Type:** Flat  
  - **Section:** Base

- **Main Attack Damage:**  
  - **Key:** `main_attack`  
  - **Type:** Flat  
  - **Section:** Base

- **Main Attack Boost:**  
  - **Key:** `main_attack_boost`  
  - **Type:** Percent  
  - **Section:** Modifier

- **Neutral Damage:**  
  - **Key:** `neutral`  
  - **Type:** Flat  
  - **Section:** Base

- **Neutral Boost:**  
  - **Key:** `neutral_boost`  
  - **Type:** Percent  
  - **Section:** Modifier

- **Critical Chance:**  
  - **Key:** `critical_chance`  
  - **Type:** Percent  
  - **Section:** Info

- **Critical Damage:**  
  - **Key:** `critical_damage`  
  - **Type:** Flat  
  - **Section:** Info

- **Magic Damage:**  
  - **Key:** `magic_damage`  
  - **Type:** Magic  
  - **Section:** Base

- **Magic Boost:**  
  - **Key:** `magic_boost`  
  - **Type:** Magic  
  - **Section:** Modifier

- **Magic Defense:**  
  - **Key:** `magic_defense`  
  - **Type:** Magic  
  - **Section:** Base

- **Magic Resistance:**  
  - **Key:** `magic_resistance`  
  - **Type:** Magic  
  - **Section:** Modifier

These built-in attributes are integral to the damage calculation and overall player statistics.

## Permission Nodes

Commands are protected by permission nodes generated using the following scheme:
- List Attributes: cnpc.kamkeel.attribute.list
- Apply Attribute: cnpc.kamkeel.attribute.apply
- Remove Attribute: cnpc.kamkeel.attribute.remove
- Manage Requirements: cnpc.kamkeel.attribute.requirement
