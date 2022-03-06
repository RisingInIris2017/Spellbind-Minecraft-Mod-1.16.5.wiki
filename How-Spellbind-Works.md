When you enter a Minecraft save, or when you execute vanilla `/reload` command,

Spellbind will load your custom datapacks and search them for a directory called `spellbind_spells`.

Then all JSONs in it will be loaded and read.
________________
For illustration purposes, let's take the [`example_spell.json`](https://github.com/RisingInIris2017/Spellbind-Minecraft-Mod-1.16.5/blob/master/src/main/resources/data/spellbind/spellbind_spells/example_spell.json) for an example.

Spellbind mod adds it to its own datapack, and this datapack is loaded by your Minecraft game by default,

so that you can test how it works easily.

For convenience, I put it here.
```json
{
  "spells": [
      {
        "item": "minecraft:apple",
        "distance": "10.0",
        "entity": "minecraft:pig",
        "nbt_to_check": "NoAI",
        "actions": [
          {
            "action_type": "potion",
            "potion_id": "1",
            "duration": "100",
            "amplifier": "1"
          },
          {
            "action_type": "exec_command",
            "command": "title @a title {\"text\": \"MARYT Studio\"}"
          },
          {
            "action_type": "nbt",
            "nbt_string": "{Saddle: 1b}"
          },
          {
            "action_type": "attribute",
            "namespace": "minecraft",
            "attribute_id": "generic.max_health",
            "operation": "multiply_total",
            "amount": "20.0",
            "stackable": "false"
          },
          {
            "action_type": "exec_command",
            "command": "tp #target ~ ~8 ~"
          }
        ]
      },
      {
        "item": "minecraft:sweet_berries",
        "distance": "3.0",
        "entity": "#i_dont_care#",
        "nbt_to_check": "#i_dont_care#",
        "actions": [
          {
            "action_type": "exec_command",
            "command": "title @a title {\"text\": \"MARYT Studio\", \"color\": \"green\"}"
          },
          {
            "action_type": "attribute",
            "namespace": "minecraft",
            "attribute_id": "generic.max_health",
            "operation": "add",
            "amount": "200.0",
            "stackable": "false"
          },
          {
            "action_type": "nbt",
            "nbt_string": "{Health: 100.0}"
          },
          {
            "action_type": "exec_command",
            "command": "tp #target ~ ~20 ~"
          }
        ]
      }
  ]
}
```
In the `spells: []`, there are two pairs of `{}`, standing for two different spells.

Within each, there are 5 entries called `"item"`, `"distance"`, `"entity"` ,`"nbt_to_check"`, they are what we called "criteria".

Finally there is `"actions"`. it is followed by a pair of `[]`, which contains some pairs of `{}`. Each of them is what we called an "action".

Every action contains a `"action_type"`, and some other entries.

Briefly, when you finishes using the `"item"`, if you are looking at an `"entity"` and the distance between it and you is not greater than `"distance"`,

and it has the `"nbt_to_check"` NBT tag, you will instantly apply all of actions on that entity, one by one.

In this way, your spell is performed.
_________
At the end of this page, I would like you to guess what effects the two spells have.

You may test it in your game, and then I will explain the function and usage of each entry in detail on the JSON Format page.