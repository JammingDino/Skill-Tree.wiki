# Effect Types

The effects array is the functional core of the skill. You can mix and match multiple effects in a single skill.

| Effect | Effect ID|
| --- | --- |
| Attribute Modifiers | [`jd_skill_tree:attribute`](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#attribute-modifiers-jd_skill_treeattribute) |
| Mining Speed | [**`jd_skill_tree:mining_speed`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#mining-speed-jd_skill_treemining_speed) |
| Potion Effects | [**`jd_skill_tree:potion`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#potion-effects-jd_skill_treepotion) |
| Enchantment Bonus | [**`jd_skill_tree:enchantment`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#enchantment-bonus-jd_skill_treeenchantment) |
| Attack Knockback | [**`jd_skill_tree:attack_knockback`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#attack-knockback-jd_skill_treeattack_knockback) |
| Experience Multiplier | [**`jd_skill_tree:experience`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#experience-multiplier-jd_skill_treeexperience) |
| Swim Speed | [**`jd_skill_tree:swim_speed`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#swim-speed-jd_skill_treeswim_speed) |
| Lava Speed | [**`jd_skill_tree:lava_speed`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#lava-speed-jd_skill_treelava_speed) |
| Effect Immunity | [**`jd_skill_tree:effect_immunity`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#effect-immunity-jd_skill_treeeffect_immunity) |

---
## Attribute Modifiers (`jd_skill_tree:attribute`)

Directly modifies vanilla or modded entity attributes (Health, Damage, Speed, Luck, Reach, etc.).

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:attribute`. |
| attribute | String | - | The Resource Location of the attribute (e.g., `minecraft:generic.max_health`). |
| operation | String | addition | addition (Flat +), `multiply_base` (% of base), or `multiply_total` (Final multiplier). |
| value | Double | - | The numerical value to apply. |

```json
{
  "type": "jd_skill_tree:attribute",
  "attribute": "minecraft:generic.attack_damage",
  "operation": "addition",
  "value": 2.5
}
```
---
## **Mining Speed (`jd_skill_tree:mining_speed`)**

A custom effect that multiplies breaking speed for **all** blocks.

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:mining_speed`. |
| value | Float | - | The percentage bonus. 0.5 = 50% faster. |

```json
{
  "type": "jd_skill_tree:mining_speed",
  "value": 0.1
}
```
---
## Potion Effects (`jd_skill_tree:potion`)

Applies a vanilla or modded status effect to the player. The effect is reapplied continuously while the skill is unlocked, effectively making it permanent.

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:potion`. |
| effect | String | - | The Resource Location of the status effect (e.g., `minecraft:night_vision`, `minecraft:speed`). |
| amplifier | Integer | 0 | The power level of the effect. Note: 0 = Level 1, 1 = Level 2, etc. |
| hide_particles | Boolean | false | If `true`, the swirling potion particles will be hidden. |

```json
{
  "type": "jd_skill_tree:potion",
  "effect": "minecraft:speed",
  "amplifier": 1,
  "hide_particles": true
}
```
---
## Enchantment Bonus (`jd_skill_tree:enchantment`)

Adds "virtual" enchantment levels to items held or worn in specific slots. Useful for adding stats like Sharpness or Protection permanently.

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:enchantment`. |
| enchantment | String | - | The Resource Location of the enchantment (e.g., `minecraft:sharpness`, `minecraft:fortune`). |
| level_added | Integer | 1 | How many levels to add to the existing item. |
| slot | String | mainhand | The slot to affect. Options: `mainhand`, `offhand`, `helmet`, `chest`, `legs`, `boots`. |
| over_enchant | Boolean | false | If `true`, allows levels to exceed vanilla limits (e.g., Sharpness X) and ignores item compatibility checks. |

```json
{
  "type": "jd_skill_tree:enchantment",
  "enchantment": "minecraft:sharpness",
  "level_added": 1,
  "slot": "mainhand",
  "over_enchant": false
}
```
---
## Attack Knockback (`jd_skill_tree:attack_knockback`)

Modifies the knockback applied to enemies when the player attacks them.

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:attack_knockback`. |
| value | Float | - | The amount of knockback to add. Positive values push enemies away. **Negative values pull enemies toward you.** |

```json
{
  "type": "jd_skill_tree:attack_knockback",
  "value": -1.5
}
```
---
## Experience Multiplier (`jd_skill_tree:experience`)

Multiplies experience orbs collected by the player.

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:experience`. |
| value | Float | - | The percentage bonus multiplier. `0.5` = +50% XP gain. `-0.2` = -20% XP gain. |

```json
{
  "type": "jd_skill_tree:experience",
  "value": 0.5
}
```
---
## Swim Speed (`jd_skill_tree:swim_speed`)

Multiplies the player's movement speed while in water (both swimming and walking).

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:swim_speed`. |
| value | Float | - | The percentage bonus multiplier. `1.0` = +100% speed (Double speed). |

```json
{
  "type": "jd_skill_tree:swim_speed",
  "value": 0.5
}
```
---
## Lava Speed (`jd_skill_tree:lava_speed`)

Multiplies the player's movement speed while inside lava. Useful for "Nether Crawler" builds.

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:lava_speed`. |
| value | Float | - | The percentage bonus multiplier. `1.0` = +100% speed. |

```json
{
  "type": "jd_skill_tree:lava_speed",
  "value": 2.0
}
```
---
## Effect Immunity (`jd_skill_tree:effect_immunity`)

Prevents specific status effects from being applied to the player.

| **Parameter** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| type | String | - | Must be `jd_skill_tree:effect_immunity`. |
| effect | String | - | The Resource Location of the effect to block (e.g., `minecraft:poison`, `minecraft:wither`, `minecraft:hunger`). |

```json
{
  "type": "jd_skill_tree:effect_immunity",
  "effect": "minecraft:poison"
}
```