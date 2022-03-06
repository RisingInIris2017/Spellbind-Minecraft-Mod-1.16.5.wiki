There are two ways: load it by vanilla Minecraft method, or load it by some mods.

I will introduce the [Open Loader](https://www.curseforge.com/minecraft/mc-mods/open-loader) mod here because I am more familiar to it.

You can use any datapack loader mod you prefer, just following their document or guide.
______________
## Vanilla datapack
Firstly you need to create a datapack for your custom spells.

Locate to `.minecraft\saves\datapacks`(For singleplayer) or `\world\datapacks`(For multiplayer server).

Create a folder with a name of your choice, but only use lower case and `_`.

All directory and file should be named under this rule.

We use `spellbind_tutorial` for example.

Enter this folder, Create a `pack.mcmeta` file here. 

If you are new to datapack making, feel free to put the codes below into the .mcmeta file.
```json
{
  "pack": {
    "pack_format": 6,
    "description": "Your first custom spell"
  }
}
```
Please note this file is named "pack", and it's extension should be "mcmeta", other name are invaild.

Create `data` folder next to the `pack.mcmeta` file.

Then, create `spellbind` folder under it. Thirdly, create `spellbind_spells` folder under the `spellbind` folder.

Create a JSON file here. It is in this JSON that you write your own spells later.

Let's give it a name, `tutorial_spell.json` for example.

After you finish all steps above, you will get such a directory structure:
```
|-- datapacks
    |-- spellbind_tutorial
        |-- pack.mcmeta
        |-- data
            |-- spellbind
                |-- spellbind_spells
                    |-- tutorial_spell.json
```
Start your game, or execute `/reload` command in a running game.

Then you will find this datapack loaded.
_________________
## Open Loader
Quick and easy.

Install the Open Loader mod into your `mods` folder, and restart the game.

Then you will find `openloader` directory in your `.minecraft` folder, and a `data` folder in it.

Create `spellbind` folder in it. Put two things in the `spellbind` folder: a new `data` folder and `pack.mcmeta` file.

Then open the `data` folder, create a new `spellbind` folder. put a `spellbind_spells` folder in it.

Then put your JSON here.

After you finish all steps above, you will get such a directory structure:
```
|-- openloader
    |-- data
        |-- spellbind
            |-- pack.mcmeta
            |-- data
                |-- spellbind
                    |-- spellbind_spells
                        |-- tutorial_spell.json
```
____________________
By following one of the two ways, your Minecraft are prepared to add new spells.

Let's go to JSON Format page to learn about how to make your own magic spell.