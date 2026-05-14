[Previous: Getting Started](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Getting-Started)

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


[Next: Adding a Quest](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Adding-a-Quest)