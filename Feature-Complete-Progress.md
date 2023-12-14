Status: Open to developers and alpha playtesting.

After combat skills and the last f2p quests we'll be moving into a beta phase to attract more players who wish to participate in playtesting, some early polish will be necessary. We won't leave beta until members content is complete.

Content is written to our best understanding of mechanics and we aim to implement all possible types of bugs as features. This means tick manipulation is possible, but does not mean we encourage it.

```
TODO

Engine
- Zone loc bug
- Zone obj receivers
- Player interaction refactor: rare goblin ap bug, east fm easter egg mechanic
- Friend server
- Remove inv shop items over time
- Obj respawn bug
- Hunt afk timer (deaggro)
- Hunt rate limit
- Hunt loc/obj/npc support
- NPC mode refactor
- Differentiate modal vs overlay for protection
- Run energy
- Player following (content or engine?)

Client
* Multiple sound effects can play at once currently
- Touch controls/input

Content for F2P-complete
- Multicombat
- Defining and setting hunt modes on NPCs
- NPCs ranged/magic combat
- Player ranged combat calculations
- Tutorial island (WIP)
- Dragon slayer (WIP)
- map_members checks
- Triple checking rates and drop tables, misc interactions, current quests code
- Random events

Content for P2P-complete
- Duel arena, minigames etc
- Quests
- Drop tables misc interactions etc same type of effort as F2P
```

## Areas

Need to go through all of these and check for missing interactions + npc/obj spawns, and add map_members checks to all content to disable features on free worlds. As part of the area refinement the NPCs inside should also be given their appropriate hunt modes, so they can be aggressive towards players

* Lumbridge
* Draynor Village
* Al-Kharid
* Desert
* Varrock
* Dig Site
* Edgeville
* Barbarian Village
* Port Sarim
* Rimmington
* Falador
* Taverly
* Wilderness
* Catherby
* Entrana
* Karamja
* Seers' Village
* East Ardougne
* West Ardougne
* Fishing Guild
* Tree Gnome Stronghold
* Barbarian Outpost
* Tree Gnome Village
* Yanille
* Gu'Tanoth
* Tutorial Island

## Drop Tables

Working through some f2p tables;

* Chicken
* Cow
* Duck
* Man
* Rat
* Goblin

## Minigames

Completed:
* Treasure Trails

Remaining:
* Duel Arena
* Gnomeball
* Party Room
* Shooting Range
* Fishing Trawler

**17% complete: 1 out of 6**

## Quests

When you log in, quests that are greyed out are not feature complete. Red means you can start it.

### Free-to-Play Quests

Complete:
* Black Knight's Fortress
* Cook's Assistant
* Demon Slayer
* Doric's Quest
* Ernest the Chicken
* Goblin Diplomacy
* The Knight's Sword
* Imp Catcher
* Pirate's Treasure
* Prince Ali Rescue
* The Restless Ghost
* Romeo & Juliet
* Rune Mysteries Quest
* Sheep Shearer
* Shield of Arrav
* Vampyre Slayer
* Witch's Potion

Remaining:
* Dragon Slayer

**94% complete: 17 out of 18**

### Members Quests

Complete:
* Druidic Ritual
* Fishing Contest
* Lost City
* Monk's Friend
* Scorpion Catcher
* Tribal Totem
* Alfred Grimhand's Barcrawl (unlisted miniquest)

Remaining:
* Big Chompy Bird Hunting
* Biohazard
* Clock Tower
* Digsite Quest
* Dwarf Cannon
* Family Crest
* Fight Arena
* Gertrude's Cat
* The Grant Tree
* Hazeel Cult
* Hero's Quest
* Holy Grail
* Jungle Potion
* Legends Quest
* Merlin's Crystal
* Murder Mystery
* Observatory Quest
* Plague City
* Sea Slug Quest
* Sheep Herder
* Shilo Village
* Temple of Ikov
* The Tourist Trap
* Tree Gnome Village
* Underground Pass
* Watch Tower
* Waterfall Quest
* Witches House

**20% complete: 7 out of 35**

## Skills

Free to Play skills: 15 out of 15  
Members skills: 4 out of 4

Random events: 0 implemented

### Agility

* Barbarian Course
* Gnome Course
* Wilderness Course
* Shortcuts

### Combat

* melee: implemented
* ranged: implemented - damage calculation TODO
* magic: implemented

### Cooking

* Cakes
* Dough
* Meat, Oomlie Bird Meat
* Pies
* Pizza
* Stew
* Ugthanki Kebab
* Wine
* Gnome Cooking
* Cooking Guild

### Crafting

* Battlestaves
* Gem Cutting
* Cape Dyeing
* Glass Blowing
* Jewellry Stringing
* Leather, Studded Leather
* Pottery
* Spinning Wheel: Wool, Flax
* Crafting Guild

### Firemaking

* Lighting logs, dropping ashes

### Fishing

* Cage/Harpoon fishing
* Lure/Bait fishing
* Net/Bait fishing
* Net/Harpoon fishing
* Oily Fishing Rod
* Fishing Guild

### Fletching

* Arrows, Ogre Arrows
* Bolts
* Bows
* Darts

### Herblore

* Brewing
* Grinding
* Identifying

### Magic

* Combat
* Autocasting
* Utility spells
* Teleports

### Mining

* Mining Copper, Tin, Clay, Iron, Coal, Silver, Gold, Mithril, Adamantite, Runite
* Blurite
* Rune Essence
* Gem Rocks

### Prayer

* Pray at altar
* Bury bones
* Prayer toggling

### Runecraft

* Locating and entering with Talismans
* Air, Mind, Water, Earth, Fire, Body, Cosmic, Chaos, Nature rune crafting

### Smithing

* Smelting Gold Jewellry, Silver Jewellry, Glass, `Bronze, Iron, Steel, Silver, Gold, Mithril, Adamantite, Runite` Ore
* Smithing Dagger, Sword, Scimitar, Longsword, 2h Sword, Axe, Mace, Warhammer, Battleaxe, Chainbody, Platelegs, Plateskirt, Platebody, Med Helm, Full Helm, Square Shield, Kiteshield, Dart Tips, Arrowheads, Knives, Wire, Studs, Nails
* Combining Dragon Square Shield halves

### Thieving

* Trapped Chests
* Locked Doors
* Pickpocketing `Man, Woman, Farmer, Guard, Paladin, Hero, Knight, Gnome, Watchman, Rogue`
* Stalls `Tea, Silk, Bakers, Gem, Fur, Spice, Silver`

### Woodcutting

* Cutting `Normal, Burnt, Achey, Oak, Willow, Maple, Yew, Magic` trees

## Systems

Remaining:
* Login Server (sharing saves across worlds)
* Friend Server (PMing on same world / across worlds)
* Hiscores
* A few zone update details: receiver-based obj drops, fixing bugs
