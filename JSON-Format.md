In this page I will display all components or so-called "parameters" of a spell in detail.

I assume you already know the basic syntax of JSON files, so I will not go over it again.

> Be very careful not to forget quotation marks, colons, and curly or square brackets.<br>Make sure to not write trailing commas.<br>Missing one of these can lead to your data pack not working correctly!

[Quoted from Minecraft Wiki](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack#Naming).
_______________
## Parameters of a Spell
A spell JSON must contains only one object, it contains only an array called `spells`.

Each object contained in the `spells` array is a spell. It must contain and only contain the following five parameters:

| Parameter Name | Data Type | Meaning | Examples |
|---|---|---|---|
| `item` | String | ID of the item you need to use to cast this spell. | "minecraft:apple" |
| `distance` | String | The farthest distance between the target of this spell and the caster of the spell.<br>It must be a number and can contain decimals. | "10.0" |
| `entity` | String | ID of a type of mob that can be affected by this spell. <br>If you want the spell targets to players, use `"#player#"`.<br>If this spell works on any mobs(and players), use `"#i_dont_care#"`. | "minecraft:pig"<br>"#player#"<br>"#i_dont_care#". |
| `nbt_to_check` | String | Name of an NBT tag. Only when the target has this tag, or the target has this tag under the "ForgeData" tag (from version 1.1.0 or above), does it can be affect by this spell.<br>If you want the spell works regardless of the target's NBT tags, use `"#i_dont_care#"`. | "NoAI"<br>"#i_dont_care#" |
| `actions` | Array | It contains several JSON objects, Each object is referred to as an "action" in the following paragraphs. | - |
## Parameters of an Action
All parameters of an action are strings.

The JSON format states that when you need to use quotation marks in a string, you must write it as `\"`.

Each action object must contain a parameter `action_type`,

which specifies the type of the action, and determines what other parameters are needed for this action object.

In the following table, the first column from the left, "Action Type", is the value of the "action_type" parameter,

while the other columns on the right are the other action parameters corresponding to it.
| Action Type | Parameters | Meaning | Examples |
|---|---|---|---|
| "potion" | `potion_id` | Number ID of a potion effect, "1" is for Speed effect.<br>For vanilla potion effect IDs, see [this table](https://minecraft.fandom.com/wiki/Effect#:~:text=effects%2C%20except%20Wither.-,Effect%20list,-In%20Java%20Edition) | "1" |
|  | `duration` | How many **ticks** should the potion effect lasts. "100" for 100 ticks or 5 seconds. Decimals are not allowed. | "100" |
|  | `amplifier` | Level of this potion effect, count from zero.<br>For example, when `potion_id` is "1" and `amplifier` is "0", the spell will give Speed I. <br>While when `potion_id` is "1" and `amplifier` is "1", the spell will give Speed II. | "0" |
| "exec_command" | `command` | A command, do not start with `/`. This command will be executed **by server**. <br>If you want the command to select the spell target as its target, use `#target`.<br>For example, `kill #target` will kill the spell target.<br>NOTE: You can use relative coordinates `~`,but remember it behaves the same as a Command Block do. | "give @e apple 64"<br>"tp #target ~ ~80 ~" |
| "nbt" | `nbt_string` | raw NBT.  | "{Saddle: 1b}"<br>"{Health: 100.0}" |
| "attribute" | `namespace` | Namespace of an Attribute. For vanilla Attributes, it is "minecraft". If you want to modify an attribute added by some mod, check its document. | "minecraft" |
|  | `attribute_id` | For vanilla attributes ID and their meaning, See [this](https://minecraft.fandom.com/wiki/Attribute#:~:text=base%20set%201024-,Attributes,-An%20individual%20attribute).<br>If you want to modify an attribute added by some mod, check its document. | "generic.max_health" |
|  | `operation` | Only three types of operation is allowed: "multiply_base", "multiply", "add". See [this](https://minecraft.fandom.com/wiki/Attribute#:~:text=identify%20the%20modifier.-,Operations,-A%20modifier%27s%20operation). | "multiply_base"<br>"multiply"<br>"add" |
|  | `amount` | A number parameter. Decimals are allowed. For its meaning, See [this](https://minecraft.fandom.com/wiki/Attribute#:~:text=add%20(-,amount,-%2B/%2D)%3A%20Saved%20as%20operation). | "100.0" |
|  | `stackable` | It determines whether the attribute modifications caused by your spells is stackable or not.<br>If you set it to "true" and you use this spell multiple times on a target, this attribute of the target will be modified just as many times.<br>If you set it to "false", this attribute of the target will only be modified once, no matter how many times you use this spell on a target. | "true"<br>"false" |