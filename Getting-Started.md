### Install Quest Giver

Modders will have to make a load option in their project, mod pack makers can ignore this part.
Either by using Maven or droping the mod in the workspace folder. 

[Maven](https://www.cursemaven.com)

### Example Structure
````
├── assets
│   └── quest_giver
│       └── textures
│           └── gui
│               ├── your_background_name_background_01.png
│               ├── your_background_name_background_02.png
│               ├── your_background_name_background_03.png
│               ├── your_background_name_button.png
│               └── your_background_name_button_small.png
│                   └── entries
└── data
    └── quest_giver
        ├── quest_lines
        │    └── your_quest_line_name
        │        ├── root.json
        │        ├── quest_01.json
        │        ├── quest_02.json
        │        ├── quest_03.json
        │
        ├── quest_line_links.json
        ├── quest_line_names.json
        └── special_task_actions.json
````
### Quest Line Name

**Note:** A quest line holds multiple quests. 
So you can have multiple quest lines with multiple quests. 
But the quests in a quest line follow each other up.

Decide on a name for your questline and add it to the `quest_line_links.json` file.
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

### Linking the Quest Line

Now you want to link this quest line to a Entity/NPC
In the `quest_line_links.json` file you can do this as in the following example
````
[
  {
    "quest_line_id": "example_quest_line",
    "entity_id": "minecraft:villager",
    "name": "Bob"
  }
]
````
**Note:** When right clicking a villager named Bob it will now open a quest window.
The `"name"` is not manditory, but that would mean all villagers will have the same quest line.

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