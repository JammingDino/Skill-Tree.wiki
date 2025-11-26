# Effect Types

The effects array is the functional core of the skill. You can mix and match multiple effects in a single skill.

| Effect | Effect ID|
| --- | --- |
| Attribute Modifiers | [`jd_skill_tree:attribute`](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#attribute-modifiers-jd_skill_treeattribute) |
| Mining Speed | [**`jd_skill_tree:mining_speed`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#mining-speed-jd_skill_treemining_speed) |
| Potion Effects | [**`jd_skill_tree:mining_speed`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#potion-effects-jd_skill_treepotions_effects)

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

## Potion Effects (`jd_skill_tree:potion`)

Applies a vanilla or modded status effect to the player. The effect is reapplied continuously while the skill is unlocked, effectively making it permanent.

Parameter | Type | Default | Description
-- | -- | -- | --
type | String | - | Must be `jd_skill_tree:potion`.
effect | String | - | The Resource Location of the status effect (e.g., `minecraft:night_vision`, `minecraft:speed`).
amplifier | Integer | 0 | The power level of the effect. Note: 0 = Level 1, 1 = Level 2, etc.
hide_particles | Boolean | false | If `true`, the swirling potion particles will be hidden.

```json
{
  "type": "jd_skill_tree:potion",
  "effect": "minecraft:speed",
  "amplifier": 1,
  "hide_particles": true
}
```