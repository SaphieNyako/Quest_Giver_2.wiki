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

Decide on a name for your questline.
And add it to the `quest_line_links.json` file.
````
{
  "names": [
    "example_quest"
  ]
}
````
And a map named simular to the `quest_lines` folder
````
└── data
    └── quest_giver
        ├── quest_lines
        │    └── example_quest

````