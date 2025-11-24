Welcome to the developer documentation for **JD Skill Tree**. This mod is designed to be fully data-driven, meaning the entire skill tree, costs, and effects can be customized or completely overwritten using standard Minecraft Datapacks.

## 1. File Structure & Location


Skills are loaded via the standard Data Pack system. To add or modify skills, you must place JSON files in the following directory structure:

```
YourDatapack.zip
└── data
    └── <namespace>
        └── skills
            └── <skill_name>.json
```

- **Namespace:** You can use `jd_skill_tree` to overwrite default skills, or your own namespace (e.g., `mypack`) to add new ones.
- **Skill ID:** The filename becomes the ID. For example, `iron_skin.json` in the namespace `mypac`k becomes `mypack:iron_skin`.

## 2. [Skill JSON Format](https://github.com/JammingDino/Skill-Tree/wiki/Skill-JSON-Format)

Every skill file represents a single node in the skill tree. The page above outlines the structure of each file. `<skill_name>.json`

## 3. [[Effect Types](https://github.com/JammingDino/Skill-Tree/wiki/Effect-Types)

The effects array is the functional core of the skill. You can mix and match multiple effects in a single skill. The page above outlines the structure of each different effect you can have within your skill.

## 4. **Tree Topology & Prerequisites**

The GUI automatically arranges skills based on the `prerequisites` array.

### 1. Root Skills

If `prerequisites` is empty `[]` (or omitted), the skill is considered a **Root Skill**.

- Root skills are placed in the centre circle of the GUI.
- You can have multiple root skills.

### 2. Branching

You can define parent-child relationships by adding the Parent's ID to the Child's `prerequisites` list.

- **One Parent:** The child radiates outward from that parent.
- **Multiple Parents:** The child will position itself centrally between the parents (creating a "merge" node). *Note: The player must unlock ALL parents to unlock the child.*

## 5. Debugging and Testing

### Hot-Reloading

The mod supports standard data pack reloading.

1. Edit your JSON file.
2. Run `/reload` in-game.
3. Re-open the Altar GUI to see changes.
- *Note: If the JSON is invalid, the skill will simply vanish from the tree. Check the server console/logs for parsing errors.*

### Commands

Use these commands to test progression without grinding XP:

- **Grant a specific skill:**
    
    `/skill grant @p <namespace>:<skill_id>`
    
- **Revoke a skill:**
    
    `/skill revoke @p <namespace>:<skill_id>`
    
- **List unlocked skills:**
    
    `/skill list @p`
    
- **Get Skill ID suggestions:**
    
    Press `TAB` after typing `/skill grant @p` to see a list of all successfully loaded skill IDs.
    

### Console Errors

If a skill fails to load, search the `latest.log` for:

`[jd_skill_tree] Failed to parse skill:`

This will usually tell you if a field name is wrong or a comma is missing.

## 6. Exporting

By this point you should have a datapack, which is working and functional, now you can leave it as is, just a datapack, but sometimes a *mod* is much easier to deploy at scale, and easier to share and for others to use. So I have made a tool to help with this: [Datapack-Converter](https://github.com/JammingDino/Datapack-Converter) which convert a datapack into a mod.