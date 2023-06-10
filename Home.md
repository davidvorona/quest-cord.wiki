Welcome to the quest-cord wiki!

## What is the Game?

The game is run by a controller (called *QuestLord* for now and in the code) who creates quests for parties of users on Discord, and takes their characters through a long-form, text-and-image-based, interactive adventure. Users can develop and level up characters as they overcome encounters created by the controller and explore their randomly-generated world.

## Integration with Discord

The controller uses server heuristics to generate parties and create quests. Alternatively, server admins can start a quest for a party of users.

The game is played via [quests](https://github.com/davidvorona/quest-cord/wiki/Quests), which each contain a party of user characters and exist within a world. A party always comprises users from the same server. Quests are intended to take place in an isolated channel in the party's server, but will work as long the channel's permissions are set correctly.

User interactions typically include the use of slash commands to respond to events in an [encounter](https://github.com/davidvorona/quest-cord/wiki/Encounters), handle [character](https://github.com/davidvorona/quest-cord/wiki/Characters) creation and management, and respond to various other events.

## Integration with ChatGPT

Prompts for input, narration, and description of user actions are all examples of what the game controller might say to a party during a quest. In some cases, these are simple strings filled in programmatically. In others, the controller utilizes ChatGPT to generate unique narration and respond to real user input.

## Design Breakdown

[QuestLord](https://github.com/davidvorona/quest-cord/wiki/Home) creates a [Quest](https://github.com/davidvorona/quest-cord/wiki/Quests) for a [Party](https://github.com/davidvorona/quest-cord/wiki/Parties) in a [World](https://github.com/davidvorona/quest-cord/wiki/Worlds),
where it runs their [Characters](https://github.com/davidvorona/quest-cord/wiki/Characters) through [Encounters](https://github.com/davidvorona/quest-cord/wiki/Encounters) until they die or win.

## The Compendium

The compendium is the library of resources that the controller can use to spawn things for ongoing quests. There are several compendium categories, including [Monsters](https://github.com/davidvorona/quest-cord/wiki/Compendium#monster), [Items](https://github.com/davidvorona/quest-cord/wiki/Compendium#item), [Spells](https://github.com/davidvorona/quest-cord/wiki/Compendium#spell), etc. To contribute to the compendium, you must commit to the repository.

You can refer to the [Compendium wiki](https://github.com/davidvorona/quest-cord/wiki/Compendium) for the structures of different types of resources.