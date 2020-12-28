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

![Old Lady's Quest](https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Old%20Lady%20Quest.JPG)</li>

<li>A farmer will ask the player to kill the monsters that destroyed his farm</li>
<li>A jeweller will ask the player to find some materials for his new projects</li>
<li>A biologist will ask the player to collect flowers</li>
<li>A drunk man will give the player a teleport stone, which will allow him to fast-travel to known locations</li>
<li>Soldiers will give hints of the maps locations</li></ol> 

## Activating a quest will change the person's image on the map.

## Other Characters:

In the fortress, you will find a shop, a blacksmith, and a nurse.
<ol><li>The shop allows the player to buy potions and lucky chest keys.</li>
<li>The blacksmith allows the player to improve it's items</li>
<li>The nurse will heal the player</li>
Outside the fortress:
<li>The stable - situated in town - will allow the player to buy a horse that will improve it's power and speed(Not yet implemented)</li>
<li>A corpse - (dessert) - interacting with this will read a note, giving the player more clues.</li>
</ol>
![Use Case Diagram] (https://github.com/andreicruceru95/App06-Group/blob/main/.jpg/Old%20Lady%20Quest.JPG)  

## Main Goal:

At the centre of the fortress, a church is located. This is where the player starts the game.
Next to the player, in the centre of the church, there is a hole. 
When the player interacts with this, a message is displayed: *You need to find the mythical stone and place it here*.

That is the main goal of the game.
The player must fight monsters, collect gold, improve it's items, and destroy the Red Dragon, the strongest monster in the game.
This monster will had a 30% chance to drop the mythical stone, so more attempts might be required.

## The Red Dragon:

The Red Dragon is situated at level 6 of the Tower, one of the game maps. In the tower, the player must slay all the monsters in the room in order to advance to the next level.
When all the monsters are dead, a teleporter will appear. Interacting with it, the player will be sent to the next floor, where it will face  stronger monsters.
The Tower is not on the quick-teleport list. In order to enter the tower, the player must cross through the Spider Cave and kill the Spider Queen.
Once the spider Queen is dead, the teleporter will appear.

If the player kills the Red Dragon, he will be sent back to the spider cave.

# Features:

## Maps:

### There are 7 maps in total.
Each one of them have 47 rows x 35 columns, except the Tower, which has an approximate 17 rows X 17 columns, shaped more like a circle.

<ol>
<li><strong>Fortress</strong> - The first map</li>
<li><strong>Town</strong> - West of the fortress, this map represents the outside of the fortress and it's connection with the outside - the forest.
This map contains the first and weakest monsters of the game: Black Bears, White Tigers, Ape Throwers.
For each species, there is a leader. 
<ol><li><strong> Bera</strong> - is the strongest bear of all.</li>
<li><strong>Tigris</strong> - the strongest tiger</li>
<li><strong>Ape King</strong> - the king of the apes</li></ol>

North of the town there is a teleport which leads to the Forest - a new map.


<li><strong>Forest</strong> - A maze. This map is connected to two other maps: <strong>Dessert</strong> and <strong>Mountain</strong>.</li>

The forest contains the same monsters as above, and two teleporters in north-east and south which the player must find.
 
<li><strong>Mountain</strong> - in this map, the player must kill the <strong>Nine Tails</strong>. A strong, cursed fox with nine tails</li>
Killing this, will allow the player to enter the spider cave.
In this map, the player will find: Polar Bears, Yeti, Abominable Snowman, and the Nine Tails Fox.

<li><strong>Dessert</strong> - a plain map, that leads to the spider cave.</li>
The monsters in this map are Poison Spider, Red Scorpions, Albino Snakes.

<li><strong>Spider Cave</strong> - home of the <strong>Spider Queen</strong></li>
The player must explore the cave and kill the queen to access the tower.
The cave contains the same monsters as the dessert.

<li><strong>Tower</strong> - a special map</li>
in the tower, there are the following monsters:
<ol><li><strong>Level 1</strong> - Poison spiders</li>
<li><strong>Level 2</strong> - Demons</li>
<li><strong>Level 3</strong> - Cursed Vampires</li>
<li><strong>Level 4</strong> - Witches, Death</li>
<li><strong>Level 5</strong> - Red Dragon</li></ol>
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
### After completing the old lady and/or jeweller quest, the items will be activated and the enhance option will appear at the blacksmith.

### The player receives a teleport stone after talking to a drunk man in the Fortress.
After obtaining the stone, an option of quick teleport will appear.
Using this option, will allow the player to quick-travel between discovered maps.
The Tower map will not be one of the options. 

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

## Show/hide items and player stats
The player can chose weather or not the stats or items will appear on the screen during gameplay.

## Player Location
One of the help features is allowing the player to track it's progress through the map.
The game records the player's surroundings after each move, and displays the progress through 'see location' command.

## Heal
The player can use potions by typing 'potion' at any point of the game.

## Database
The player can see a list of game characters and a short description of each character by typing 'see database' at any point of the game.

## Monsters
The player can see details of the game monsters including the attack power/health/ defence and also each drop.

## Drop chance
Each monster has a chance of dropping an item or gold after death.
The drop will be spawned on the map around the player.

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
