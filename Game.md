# App06 - Group project.
*[Link for BlueJ Template]()*    
*[Link for IntelliJ Ultimate IDEA Template]()*
## Description 
This game had a quite unique game play, although I used monster names from various games that I played.

### The action takes place in a post-apocalyptic world.
The player finds itself in a fortress, a place where humans are hiding themselves from the outside evil.
While exploring the fortress, the player will find various items and gold(game currency) hidden in bags and barrels.
There are a few soldiers and 'humans' in the fortress. They will communicate with the player, and give him tasks:
## Tasks:
<ol>
<li>An old lady will ask the player to find her missing husband remains

![Old Lady's Quest](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Old%20Lady%20Quest.JPG)
</li>
<li>A farmer will ask the player to kill the monsters that destroyed his farm

![Farmer's quest](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/farmer's%20quest.JPG)
</li>
<li>A jeweller will ask the player to find some materials for his new projects

![Jeweller's quest](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/jeweler's%20quest.JPG)
</li>

<li>A biologist will ask the player to collect flowers

![Biologist's quest](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/biologist%20quest.JPG)
</li>

<li>A drunk man will give the player a teleport stone, which will allow him to fast-travel to known locations

![Before drunk](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Drunk-person-dialogue.JPG)

![After Drunk](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Drunk-person-dialogue-after.JPG)
</li>

<li>Soldiers will give hints of the maps locations</li></ol> 

## Activating a quest will change the person's image on the map.

## Other Characters:

In the fortress, you will find a shop, a blacksmith, and a nurse.
<ol><li>The shop allows the player to buy potions and lucky chest keys.

![Shop](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Shop.JPG)
</li>
<li>The blacksmith allows the player to improve it's items

![Blacksmith](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Blacksmith.JPG)
</li>
<li>The nurse will heal the player

![Hospital](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Hospital.JPG)
</li>
Outside the fortress:
<li>The stable - situated in town - will allow the player to buy a horse that will improve it's power and speed(Not yet implemented)</li>
<li>A corpse - (dessert) - interacting with this will read a note, giving the player more clues.

![Corpse](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Corpse-dessert.JPG)

![jurnal](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/jurnal-dessert.JPG)
</li>
</ol>

## Main Goal:

At the centre of the fortress, a church is located. This is where the player starts the game.
Next to the player, in the centre of the church, there is a stand. 
When the player interacts with this, a message is displayed: *You need to find the mythical stone and place it here*.

![goal](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/final-goal.JPG)

That is the main goal of the game.
The player must fight monsters, collect gold, improve it's items, and destroy the Red Dragon, the strongest monster in the game.
This monster will have a 30% chance to drop the mythical stone, so more attempts might be required.

## The Red Dragon:

The Red Dragon is situated at level 6 of the Tower, one of the game maps. In the tower, the player must slay all the monsters in the room in order to advance to the next level.

![T6](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/tower-6.JPG)

When all the monsters are dead, a teleporter will appear. Interacting with it, the player will be sent to the next floor, where it will face  stronger monsters.
The Tower is not on the quick-teleport list. In order to enter the tower, the player must cross through the Spider Cave and kill the Spider Queen.
Once the spider Queen is dead, the teleporter will appear.

If the player kills the Red Dragon, he will be sent back to the spider cave.

# Features:

## Maps:

### There are 7 maps in total.
Each one of them have 47 rows x 35 columns, except the Tower, which has an approximate 17 rows X 17 columns, shaped more like a circle.

<ol>
<li><strong>Fortress</strong> - The first map

![Fortress1](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Fortress.JPG)

![fortress2](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/fortressBlueJ.JPG)
</li>
<li><strong>Town</strong> - West of the fortress, this map represents the outside of the fortress and it's connection with the outside - the forest.

![Town](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Town-map.JPG)
</li>
This map contains the first and weakest monsters of the game: Black Bears, White Tigers, Ape Throwers.
For each species, there is a leader. 
<ol><li><strong> Bera</strong> - is the strongest bear of all.</li>
<li><strong>Tigris</strong> - the strongest tiger</li>
<li><strong>Ape King</strong> - the king of the apes</li></ol>

North of the town there is a teleport which leads to the Forest - a new map.


<li><strong>Forest</strong> - A maze. This map is connected to two other maps: <strong>Dessert</strong> and <strong>Mountain</strong>.

![Forest](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Forest.JPG)

![forest2](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Forest2-BlueJ.JPG)
</li>

The forest contains the same monsters as above, and two teleporters in north-east and south which the player must find.
 
<li><strong>Mountain</strong> - in this map, the player must kill the <strong>Nine Tails</strong>. A strong, cursed fox with nine tails

![mountain](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Mountain.JPG)

![mountain2](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Mountain-blueJ.JPG)
</li>

Killing this, will allow the player to enter the spider cave.
In this map, the player will find: Polar Bears, Yeti, Abominable Snowman, and the Nine Tails Fox.

<li><strong>Dessert</strong> - a plain map, that leads to the spider cave.

![dessert](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Dessert-map.JPG)
</li>
The monsters in this map are Poison Spider, Red Scorpions, Albino Snakes.

<li><strong>Spider Cave</strong> - home of the <strong>Spider Queen</strong>

![spider cave](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/spider-cave-map.JPG)
</li>
The player must explore the cave and kill the queen to access the tower.
The cave contains the same monsters as the dessert.

<li><strong>Tower</strong> - a special map</li>
in the tower, there are the following monsters:
<ol><li><strong>Level 1</strong> - White Tigers

![T1](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Tower%20lvl1.JPG)
</li>

<li><strong>Level 2</strong> - Poison spiders

![T1](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Tower%20lvl-2-3.JPG)
</li>
<li><strong>Level 3</strong> - Demons

![t2](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/tower-3.JPG)
</li>
<li><strong>Level 4</strong> - Cursed Vampires

![t3](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/tower-4.JPG)
</li>
<li><strong>Level 5</strong> - Witches, Death

![t4](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/tower-5.JPG)
</li>
<li><strong>Level 6</strong> - Red Dragon

![t5](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/tower-6.JPG)
</li></ol>
</ol>

# Items

There are over 20 items in the game.

~15 out of them can be picked up by the player.

6 other are the player's items:
<ol>
<li><strong>Steel Sword</strong> - given to the player at the start of the game</li>
This will give the player bonus attack.
<li><strong>Steel Armour</strong> - given to the player at the start of the game</li>
This will give the player bonus defence.
<li><strong>Hellen's Gift</strong> - given to the player at the start of the game</li>
This will give the player bonus health.
<li><strong>HP Potion</strong> - 15 given to the player at the start of the game, can be purchased at the shop.</li>
This will heal the player.
<li><strong>Potus's Ring</strong> - can be obtained by completing the old Lady's quest</li>
This will give the player chance of double hit.
<li><strong>Spirit Trinket</strong> - can be obtained by completing the jeweller's quest</li>
This will give the player chance of evasion(dodge an attack).
</ol>

### The player's items can be improved at the blacksmith.

![Blacksmith](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Blacksmith.JPG)
### After completing the old lady and/or jeweller quest, the items will be activated and the enhance option will appear at the blacksmith.

![blacksmith2](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/blacksmith-2.JPG)

### The player receives a teleport stone after talking to a drunk man in the Fortress.
After obtaining the stone, an option of quick teleport will appear.
Using this option, will allow the player to quick-travel between discovered maps.
The Tower map will not be one of the options. 

![teleport](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/quick-teleport-option.JPG)

![teleport2](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/quick-teleport-options-full.JPG)

## Other Game items:
<ol>
<li>CHEST  ⛋   </li>
<li>CHEST KEY  ⚿   </li>
<li>FLOWER BLUE  ⚙ </li>
<li>FLOWER PURPLE  ⚛ </li>
<li>FLOWER RED  ⚘ </li>
<li>FLOWER WHITE  ⚜ </li>
<li>FLOWER YELLOW  ⚚ </li>
<li>FOX_KEY  ⚴ </li>
<li>GOLD  $ </li>
<li>REMAINS ⛆ </li>
<li>MYTHICAL STONE  ⍟ </li>
<li>POTION  ⚱ </li>
<li>SNOW FRAG  ☃ </li>
<li>SPIDER KEY  ⚵ </li>
<li>STAR FRAG ⚝ </li>
<li>TOWER KEY  ⚷ </li>
</ol>

## Quick Fight

Every collision with a monster type object will activate a quick-fight function.
If the player loses, he will be teleported back to the initial position, with full health.
if the player wins, he will continue it's journey.

## Help command
Typing 'help' during gameplay will print a list of commands.

## Interactions
Once a game character appears in the player's visual field, a short description will appear on the screen.
This will help the player understand the game.

## Quests
Typing 'quest' during gameplay will print a list of active quests.

![quest](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/quests.JPG)

## Show/hide items and player stats
The player can chose weather or not the stats or items will appear on the screen during gameplay.

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/show-items-command.JPG)

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/items-2.JPG)

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/show-stats-command.JPG)

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/items-3.JPG)

## Player Location
One of the help features is allowing the player to track it's progress through the map.
The game records the player's surroundings after each move, and displays the progress through 'see location' command.

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Map-location.JPG)

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/spider-cave-location.JPG)

## Heal
The player can use potions by typing 'potion' at any point of the game.

## Database
The player can see a list of game characters and a short description of each character by typing 'see database' at any point of the game.

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/database.JPG)


## Monsters
The player can see details of the game monsters including the attack power/health/ defence and also each drop.

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/monsters.JPG)

## Drop chance
Each monster has a chance of dropping an item or gold after death.
The drop will be spawned on the map around the player.

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Mountain222.JPG)

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Town-drop.JPG)

![](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Town-drop-2.JPG)

## Inventory
The player can see a list of items collected through the gameplay.

## Reduced Visual Field
The visual field of the player is only 7x7 squares.
The reason for this is to make the player explore the surroundings. 

## Player's image
When player's health drops below 50%, the representation of the player will change into a skeleton.
if the health is restores by any methods, the image will be changed again.

## Score
The player gains points for each kill or gold he obtains.

# Diagrams
## Class Diagram

![Class Diagram](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Class.JPG)

## Case Diagram

![Use Case](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/UseCase.jpg)

## UML Diagram

![UML](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Top-Level%20Package.png)


# Testing

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | Go through walls  | "w" towards wall | Error message | Error message | |    
| 02 | Go through trees | "a" towards trees | Error message | Error message | |    
| 03 | Go through people | "w" towards people | Nothing | Nothing | Nothing will happen unless the person is interactive.| 
| 04 | Go through people  | "w" towards people | Display interaction | Display interaction | |    
| 05 | Go through monsters | "w" towards monster | Attack | Attack | |
| 06 | Attack higher level monster  | "w" towards monster | Lose fight| Lose fight | |    
| 07 | Attack lower level monster  | "w" towards monster | Win fight Add score | Win fight, score ++ | |    
| 08 | Go through various items | "s" towards item | Pick item | Pick item | |    
| 09 | Go through teleport | "w" towards teleport | Teleport | Teleport | |
| 10 | Quick Teleport  | "teleport" from anywhere | Display list of known locations | Display list of known locations | |    
| 11 | Quick Teleport | "teleport" -> select destination | Teleport | Teleport | |    
| 12 | Enhance weapon | "Enhance weapon" from blacksmith | weapon level ++ | weapon level ++, gold amount -- | |
| 13 | Unlock Ring | Finish quest 'Husband Remains" | Unlock item Ring | item unlocked | |    
| 14 | Unlock Bracelet | Finish Quest 'Jeweller' | Unlock item Bracelet | item unlocked | |    
| 15 | Unlock Teleport stone | Talk to drunk person | unlock item teleport stone | item unlocked | |
| 16 | Unlock Quests  | Talk to any interactive person | set quest active | Quest added to quest list | |    
| 17 | Finish Quests | Collect materials | set quest inactive | Quest removed from list | |    
| 18 | Use Potion | "Potion" from anywhere | health restored, potion amount -- | health restored, potion amount -- | |
| 19 | Buy Potions | "buy potion" from shop menu | select quantity, potion amount ++, gold amount -- | potion amount ++, gold amount -- | |    
| 20 | Progress through Tower | Clear the floor | Spawn teleport | teleporter spawned | |    
| 21 | Finish Tower | Kill Red Dragon on 6th floor | Teleport to Spider Cave | Teleport to spider cave | |
| 22 | Kill monsters  | attack monsters | another monster appears | another monster appears | |    
| 23 | Collect Mythical Stone | Move towards stone | Display message | Message displayed | |    
| 24 | Go through Stone spot | Move Towards stone spot | display message | Message displayed | |
| 24 | Check first interaction | Get the shop in the visual field | display first interaction | Message displayed | |
| 24 | Check second interaction | Get the shop in the visual field | nothing should happen | nothing happens | |
| 25 | Change Person image from active to inactive  | Talk to any interactive person | change image | image changed | |
| 26 | Change player image  | Health drops to 50% | image change | image is changed | |


# Evaluation
<ol>
<li>Add more equipment type items</li>
<li>Add methods to equip/discard items</li>
<li>Add price to items so they can be sold</li>
<li>Add more maps</li>
<li>Add more quests</li>
<li>Find a good balance between player's stats/ monster stats/ player growth rate</li>
<li>Add level growth to player</li>
<li>Add a MonsterAI class - it will calculate the distance between each monster inside the visual field and player, and will find the quickest way for the monster to attack the player.</li>
<li>Add a horse to the stable. The horse will allow the player to move 2 spaces at once, and will make the player stronger</li>
<li>Add graphics using java.awt and java.swing packages</li>
<li>Add timer from java.swing. The monsters would be able to move by each second instead of waiting turns</li>
<li>Split the Game class into other classes(~1400 lines of code atm)</li>
<li>Make a class for each monster that will inherit values from actor class. This way we can personalise the item drop/ gold drop/ behaviour</li>