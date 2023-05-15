# Quests

Quests are the largest component in the controller's arsenal. Quests are created by the controller to hold a world and a party to explore that world. A quest begins when the users create their characters, and it ends when they win or their characters are all killed.

Through the quest, the controller creates [encounters](https://github.com/davidvorona/quest-cord/wiki/Encounters) for the party. *At this stage in development, all gameplay takes place within encounters, though this is likely to change as new types of events are added that do not qualify as encounters.*

## How are Quests Created?

Quest creation can happen in two major ways. The first is an admin manually starting one for a party of selected users. This section talks primarily about the second method.

When the bot is added to a server, it begins by reading message history within its accessible channels and uses these heuristics to create a more seamless questing experience. For example, its primary method of creating parties is find groups of users that interact often, and then start the quest when they're all interacting on the server at the same time. Another method (in servers less willing to give permissions) would be to occasionally post "jobs" to channels of higher activity that users can click on to sign up - and which serve as entry into a quest. *There are definitely more methods of quest creation that should be discussed.*

Ultimately, quest creation should be seamless and tailor itself to the server, insofar as it has sufficient permissions to do so.

## World Creation

The first thing that happens when a quest is created is the controller spawning a new world. The world is a randomly generated assortment of biomes, surrounded by an uncrossable ocean.

## Character Creation

When the quest is created, it does not technically start until the users in the party each create a [character](https://github.com/davidvorona/quest-cord/wiki/Characters). Users will pick basic user details, including a character class, and a character will be created at level 1.

## First Encounter

Once the world and characters are created, the quest begins with an [encounter](https://github.com/davidvorona/quest-cord/wiki/Encounters), the primary building block of gameplay.