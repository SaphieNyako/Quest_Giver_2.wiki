[Previous: Prerequisites](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Prerequisites)

### Install Quest Giver

Modders will have to make a load option in their project(mod pack makers can ignore this part).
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

[Next: Adding Quest Lines](https://github.com/SaphieNyako/Quest_Giver_2/wiki/Adding-Quest-Lines)