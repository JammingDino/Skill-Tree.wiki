| Field name | Type | Description | Required | Example Value |
| --- | --- | --- | --- | --- |
| The name of the file | String | The name of the skill not shown in the GUI but seen as its internal reference | Yes | `mining_speed_1.json` |
| name | String | The display name of the skill shown in the GUI | Yes | `Mining Speed I` |
| description | String | The text shown in the skill's tooltip. | Yes | `Increases mining speed by 3%` |
| icon | Identifier | The item ID for the icon used in the GUI. | Yes | `minecraft:wooden_pickaxe` |
| tier | Integer | The skill altar tier required to see this skill. | Yes | `1` |
| cost | Integer | The number of experience levels needed to unlock. | Yes | `5` |
| prerequisites | List<Identifier> | A list of skill IDs that must be unlocked first. | No | `"prerequisites": [mypack:previous_skill_id"]` |
| effects | List<Object> | A list of effect objects applied when unlocked. | No | `"effects": [{"type": "jd_skill_tree:mining_speed","value": 0.2}]` |

```json
{
  "name": "Mining Mastery",
  "description": "Increases mining speed by 20%.",
  "icon": "minecraft:golden_pickaxe",
  "tier": 1,
  "cost": 5,
  "prerequisites": [
    "mypack:previous_skill_id"
  ],
  "effects": [
    {
      "type": "jd_skill_tree:mining_speed",
      "value": 0.2
    }
  ]
}
```