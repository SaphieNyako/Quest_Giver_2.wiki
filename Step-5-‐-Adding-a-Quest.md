[Previous: Adding Quest Lines](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Adding-Quest-Lines)

## Root Quest Line

A Quest Line has Multiple Quests. 
A Quest Line should always start with a `root.json`

**Example:**
````
{
  "icon": "minecraft:book",
  "start": {
    "description": {
      "translate": "This is the start of the quest. Giving option to accept or decline the Quest Line."
    },
    "title": {
      "translate": "Root QuestLine Starts"
    }
  }
}
````
**Note:** The root file only has a `"start"` and no `"complete"`

This will have an accept and decline button. Once a player clicks accept they can continue the questline.
Accepting saves the quest line on the player data.

<img width="500" height="280" alt="2026-05-14_17 51 50" src="https://github.com/user-attachments/assets/46e70854-792c-4a6a-8305-c6c2605f7e3f" />


## End Quest
(Optional) **added in 1.5.0+**

As every questline has a Root a questline can also have an `end.json`
If the questline doesn't have an end file it will show nothing after the last quest has been completed.
So this is optional.

**Example:**
````
{
  "icon": "minecraft:bone",
  "start": {
    "description": {
      "translate": "This is the end of the Wolfie quest. Thank you for helping Wolfie out."
    },
    "title": {
      "translate": "Wolfie QuestLine Ends"
    }
  }
}
````


## Quest Setup

After the `root.json` come all the other quests of the questline.
These quest can have any name unlike the `root.json` file. 

**example quest json setup:**
````
{
  "parent": "quest_giver:root",
  "icon": "minecraft:iron_sword",
  "start": {
    "description": {
      "translate": "Give a sword to the Quest Giver."
    },
    "title": {
      "translate": "Gift Example"
    }
  },
  "tasks": [
    {
      "id": "quest_giver:gift",
      "item": {
        "item": "minecraft:iron_sword"
      }
    }
  ],
  "complete": {
    "description": {
      "translate": "Thank you for giving the sword!"
    },
    "title": {
      "translate": "Gift Example"
    }
  },
  "rewards": [
    {
      "id": "quest_giver:item",
      "item": {
        "count": 1,
        "item": "minecraft:experience_bottle"
      }
    }
  ]
}
````

[Quest Giver Setup Examples](https://github.com/SaphieNyako/Quest_Giver_2/tree/project/neoforge/1.21/src/main/resources/data/quest_giver/quest_lines/example_quest)

## Parent
(Mandatory)

`"parent"` is the link to the previous quest.

If the parent quest is done this quest will be it's follow up.

**Note:** There can be multiple quests with the same parent. 
````

── data
    └── quest_giver
        └── quest_lines
              └── your_quest_line_name
                     ├── root.json
                     ├── quest_01.json
                     ├── quest_02.json
                     ├── quest_03.json
````

The parent of `quest_01.json` would be: "parent": ````"parent": "quest_giver:root" ````

The parent of `quest_02.json` would be: "parent": ````"parent": "quest_giver:quest_01" ````

## Icon
(Mandatory)

`"icon"` is the item that should be displayed if there are multiple selectable quests.

<img width="500" height="280" alt="2026-05-14_12 45 07" src="https://github.com/user-attachments/assets/f4910dc9-eb34-43d0-bf3d-7c2eda02996b" />

`"icon": "minecraft:iron_sword"` will display a iron sword.

## Start
(Mandatory)

A quest has a "start" and a "complete" section.


````
"start": {
    "description": {
      "translate": "Give a sword to the Quest Giver."
    },
    "title": {
      "translate": "Gift Example"
    }
  }

````
`"start"` has a "descirption" and a "title".

<img width="500" height="280" alt="2026-05-14_17 52 00" src="https://github.com/user-attachments/assets/8173bd0c-253e-421e-a56b-8dc363462a02" />

`"descriptionn"` shows the quest text with `"translate"`. This could describe what you want the player to do.

`"title"` the title will be shown above the quest window. This also has `"translate"` to show the text.

`"translate"` is a String. It can also have a link to a lang file. This can also be [formatted](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Text-Formatting).

## Complete
(Mandatory)
````
"complete": {
    "description": {
      "translate": "Thank you for giving the sword!"
    },
    "title": {
      "translate": "Gift Example"
    }
  }
````
`"complete"` also has a "descirption" and a "title".

<img width="500" height="280" alt="2026-05-14_17 52 14" src="https://github.com/user-attachments/assets/eaa69d61-5de1-4391-b0b2-06e34b6abdae" />

`"description"` shows the quest text with `"translate"`. This could describe what happens after the player completed their task.

`"title"` the title will be shown above the quest window. This also has `"translate"` to show the text.

`"translate"` is a String. It can also have a link to a lang file. This can also be [formatted](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Text-Formatting).

## Task
(Mandatory)

There are many task already added by the Quest Giver Mod:
* `"craft"`
* `"gift"`
* `"item_stack"`
* `"kill"`
* `"pet"`
* `"tame"`
* `"biome"`
* `structure"`
* `"special_task"`

The `"id"` is followed up by the indication of what task option.
````
"id": "quest_giver:gift"
````

### Craft

If the player crafts the requested item with a **vanilla minecraft Crafting Table** the quest will be completed
Other ways of creating an item could be added by Modders by making a custum made Task.
Additionally you can add `"times"` for how many times this task should be done to be completed.


````
"tasks": [
    {
      "id": "quest_giver:craft",
      "item": {
        "item": "minecraft:smoker"
      }
    }
  ]
````
### Gift

If the player right clicks the NPC with the requested item the quest will be completed.
Additionally you can add `"times"` for how many times this task should be done to be completed.

(5.6.0) Set a specific `"entity"` for you gift task using

````
"tasks": [
    {
      "times": 2
      "id": "quest_giver:gift",
      "item": {
        "item": "minecraft:iron_sword"
      }
      "entity": "your_mod:your_mob"
    }
  ]
````
### Item Stack

If the player has the required amount of items as a stack in their inventory the quest will be completed. 

````
"tasks": [
    {
      "amount": 2,
      "id": "quest_giver:item_stack",
      "item": {
        "item": "minecraft:cooked_beef"
      }
    }
  ]
````

### Kill

If the player killed the `"entity"` that is referrenced a certain amount of `"times"` the quest will be completed. 

````
"tasks": [
    {
      "entity": "minecraft:sheep",
      "id": "quest_giver:kill",
      "times": 3
    }
  ]
````
### Pet

If the player right clicks the entity referrenced at `"type"` without holding an item the quest will be completed.
Additionally you can add `"times"` for how many times this task should be done to be completed.


````
"tasks": [
    {
      "id": "quest_giver:pet",
      "type": "minecraft:wolf"
    }
  ]
````
### Tame

This task will be completed if the entity referrenced at `"type"` is tamed.
Additionally you can add `"times"` for how many times this task should be done to be completed.


````
"tasks": [
    {
      "type": "minecraft:wolf",
      "id": "quest_giver:tame"
    }
  ]
````

### Biome

If the player moves into the `"biome"` the quest will be completed.

````
"tasks": [
    {
      "biome": "minecraft:meadow",
      "id": "quest_giver:biome"
    }
  ]
````
### Structure

If the player moves into the space of the `"structure"` the quest will be completed.

````
"tasks": [
    {
      "structure": "minecraft:shipwreck",
      "id": "quest_giver:structure"
    }
  ]
````
### Complete Quest
**added in 1.5.0+**

If a player completes a certain `"quest"` in another `"questline"` this Task will be completed.


````
"tasks": [
    {
      "id": "quest_giver:complete_quest",
      "quest_line": "wolf_quest",
      "quest": "quest_wolfie_03"
    }
  ]
````


### Special Task

Modders can add special Tasks. 
(link)

## Reward
(Optional)
There are two reward options already added by the Quest Giver Mod:
* `"item"`
* `"command"`

The `"id"` is followed up by the indication of what reward option.
````
"id": "quest_giver:item"
````

### Item

After completing the quest the player will get an item. 
**Note:** This doesnt have a nbt option (yet).

````
"rewards": [
    {
      "id": "quest_giver:item",
      "item": {
        "count": 1,
        "item": "minecraft:experience_bottle"
      }
    }
  ]
````

### Command

When the quest is done a command will run.
[Commands Wiki](https://minecraft.wiki/w/Commands)

**Note:** The command will run from the player. 
Find the player that completed the quest with @s
````
"rewards": [
    {
      "id": "quest_giver:command",
      "command": "Insert Command String"
    }
  ]
````
````
"rewards": [
    {
      "id": "quest_giver:command",
      "command": "effect give @s minecraft:speed 30 1"
    }
  ]
````
### FTB Command Reward

[FTB Commands](https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252fdocs.feed-the-beast.com%252fmod-docs%252fmods%252fsuite%252fQuests%252fDeveloper%252fCommands%252f)

 

````
"rewards": [
    {
      "id": "quest_giver:command",
      "command": "ftbquests change_progress @s complete-all"
    }
  ]
````

### Custom Rewards

Modders can make Custom Reward Options