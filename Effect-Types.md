# Effect Types

The effects array is the functional core of the skill. You can mix and match multiple effects in a single skill.

| Attribute Modifiers | [`jd_skill_tree:attribute`](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#attribute-modifiers-jd_skill_treeattribute) |
| --- | --- |
| Mining Speed | [**`jd_skill_tree:mining_speed`**](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types#mining-speed-jd_skill_treemining_speed) |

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

| **Parameter** | **Type** | **Description** |
| --- | --- | --- |
| type | String | Must be `jd_skill_tree:mining_speed`. |
| value | Float | The percentage bonus. 0.5 = 50% faster. |

```json
{
  "type": "jd_skill_tree:mining_speed",
  "value": 0.1
}
```