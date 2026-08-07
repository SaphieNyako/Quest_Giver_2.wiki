[Previous: Getting Started](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Step-3-%E2%80%90-Getting-Started)

## Quest Line Name

**Note:** A quest line holds multiple quests. 
So you can have multiple quest lines with multiple quests. 
The quests in a quest line follow each other up.

Decide on a name for your questline and add it to the `quest_line_names.json` file.
In this example we use `example_quest_line` but it can be what ever you want.

````
{
  "names": [
    "example_quest_line"
  ]
}
````
And add a map named simular to the `quest_lines` folder

````
└── data
    └── quest_giver
        └── quest_lines
             └── example_quest_line

````

You can add additional quest lines.

````
{
  "names": [
    "example_quest_line",
    "addition_quest_line"
  ]
}
````
````
└── data
    └── quest_giver
        └── quest_lines
             ├── example_quest_line
             └── additional_quest_line

````

## Linking the Quest Line

Now you want to link this quest line to a Entity/NPC
In the `quest_line_links.json` file you can do this as in the example below.

**Note:** For Modders there is an additional way to do this via the QuestGiverAPI.

````
[
  {
    "quest_line_id": "example_quest_line",
    "entity_id": "minecraft:villager",
    "name": "Bob"
  }
]
````
 When right clicking a villager named Bob it will now open a quest window.

**Note:** The `"name"` is not manditory, but that would mean all villagers will have the same quest line.

example multiple quest lines:

````
[
  {
    "quest_line_id": "example_quest_line",
    "entity_id": "minecraft:villager",
    "name": "Bob"
  },
  {
    "quest_line_id": "additional_quest_line",
    "entity_id": "minecraft:turtle"
  }
]
````

## Custom Background
(Optional)

You can add your own custom background.
If you leave `"background_name"` out Quest Giver will use the default images.

````
{
    "quest_line_id": "example_quest_line",
    "entity_id": "minecraft:villager",
    "name": "Bob"
    "background_name": "my_own"
  }
````
The string after `"background_name":` has to match the prefix of the `my_own`_background_01.png
The image should match with the png provided.

Since this was based of my own images you have to make something simular. 
Overlapping the image in a editing program should work. 

[Images](https://github.com/SaphieNyako/Quest_Giver_2/tree/project/neoforge/1.21/src/main/resources/assets/quest_giver/textures/gui)

````
├── assets
   └── quest_giver
       └── textures
           └── gui
               ├── my_own_background_01.png
               ├── my_own_background_02.png
               ├── my_own_background_03.png
               ├── my_own_button.png
               └── my_own_button_small.png
                   
````

<img width="500" height="280" alt="2026-05-13_10 39 18" src="https://github.com/user-attachments/assets/467b638d-09d9-4f73-82c6-5b5b06306cc6" />


## Interaction Item
(Optional) **added in 1.5.0+**
You can add an interaction item to the Quest Link file using `"interaction_item"`.
This way you can avoid overwriting interaction, like for example villager trading.

**Example:**
````
[
  {
    "quest_line_id": "wolf_quest",
    "entity_id": "minecraft:wolf",
    "name": "Wolfie",
    "scale": 1.0,
    "interaction_item": "quest_giver:quest_scroll"
  },
  {
    "quest_line_id": "villager_quest",
    "entity_id": "minecraft:villager",
    "name": "Bob",
    "interaction_item": "quest_giver:quest_scroll"
  }
]
````

[Next: Adding a Quest](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Step-5-%E2%80%90-Adding-a-Quest)