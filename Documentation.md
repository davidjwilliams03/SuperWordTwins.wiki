# SUPER WORD TWINS
## Final Report
 
Course: Comp 3609 - Game Programming
Group Members:
David Williams - 816037651
Gabrielle Seepersad – 816039269
Github Link: https://github.com/davidjwilliams03/SuperWordTwins

 

### Game Concept:
Super Word Twins is a 2D educational platformer that implements both vertical and horizontal scrolling, combining word-solving mechanics with movement-based gameplay. The player navigates an expansive map, featuring various threatening and bonus components, while collecting letter tiles to construct a target word derived from a given clue. The imagery of this game follows the theme of the Batman Universe.
The game is structured across two levels displaying increasing complexity. Level 1 introduces the core mechanics using static objects. It incorporates a variety of game programming concepts such as animations, collision detection and image effects. As the player explores the map, they will discover mystery boxes that can afford them benefits such as speed, revealing correct letter tiles and refilling their health bar. However, it is also possible to obtain negative effects such as slowing the player down. Letter tiles are also featured, displaying letters that are included and not included in the target word. The player should aim to capture letters they believe are included in the target word, while avoiding all other letters. To add difficulty to the level, the player will meet a variety of weapons that kill them should they come into contact. These include spikes on the floor of the map, spinning blades and axes that swing following a pendulum trajectory. Coins are also available to the player to add some level of instant gratification, and if enough coins are collected, the player has the opportunity to buy their way into Level 2 in the case that they do not solve the given riddle. 
Level 2 expands gameplay through dynamic movement patterns and enemy interactions. This level features more challenges including a greater number of weapons and other enemies are also introduced. The layout of the map is also more complex, making it more difficult for the player to find the correct letter tiles. Progression between levels is conditional, requiring successful completion of objectives in the preceding stage.
The design emphasizes modularity, real-time interaction, and integration of object-oriented and event-driven programming concepts covered throughout the course.

### How to Play: 
The player is loaded into a window that displays a start screen showing the controls for the game, text fields to track their progress throughout the game.
Read through the controls and hits the Start button.
The player is loaded into the map at the leftmost corner. Navigate through the map to reach the peak of the rightmost corner of the map to complete the level.
Take note of the clue given at the top of the screen and try to figure out the answer. The number of letters in the answer is given by the dashes in the column next to the clue.
While exploring the map, avoid ground spikes, pendulum axes and spinning blades as they lead to sudden death. 
Collect as many coins as possible as they can be used later to progress to level 2.
Collect mystery boxes as they potentially afford players special benefits or handicaps.
Collect letter tiles that correspond to letters that are a part of the answer to the clue and avoid incorrect letters. Coming into contact with an incorrect letter will cause the player to lose health. 
After arriving at the entryway at the end of the map, if the answer has been completed the player can progress to the next level. However, if the word is incomplete, the game is either over or the player can use their coins to progress if they have more than 15 coins.
In level 2, follow the instructions of level 1 but beware of other enemy sprites that may attack. A new clue is generated.
Attack and disarm enemies or avoid them. Being attacked by an enemy will lead to a loss of health. 
After arriving at the end of the level 2 map, if the answer to the new clue is completed, the player wins. Otherwise, they lose. 

### Controls: 
Up arrow: Climb
Right arrow: Run right
Left arrow: Run Left
Down arrow: Duck
Spacebar (click): Jump
Spacebar (hold): Hang from cielings
‘Z’: Punch
‘X’: Kick

### Classes Implemented:
1. GamePanel: Core game component that runs the main game loop via a thread. Renders all game entities and manages game state, riddle selection, and level progression.
Methods:
loadRiddles() - Reads riddles.csv and places riddles and answers in an array
chooseClue() - Randomly selects a riddle and returns its index as the chosen clue
getAnswer() - Returns the answer for the current riddle
getCoinsCollected() - Retrieves coin count from the tile map
 
2. Player: The player character that the user controls. Moves, jumps, climbs, detects collisions with tiles and traps and tracks health.
Methods:
collidesWithTile(int newX, int newY) - Returns Point of colliding
takeDamage(int amount) - Reduces health by amount specified
heal(int amount) - Restores health by amount specified
 
3. TileMap: Tile-based map structure. Stores tile images, types, and manages sprites, enemies, traps, collectibles.
Methods:
setTile(int x, int y, Image tile) - Sets tile image at grid position
setTileType(int x, int y, int type) - Sets tile type for collision
getTileType(int x, int y) - Retrieves tile type
isPixelSolid(int px, int py) - Checks if a pixel coordinate is solid (for collision)
pixelsToTiles(int px) - Converts pixel coordinate to tile coordinate
getCoinsCollected() - Returns coin count
draw(Graphics2D g2) - Renders tiles and all entities with camera offset

4. SoundManager: Manages all game sounds.
Sound Effects:
"background" - Background music (BatmanCropped.wav)
"boxeffect1", "boxeffect2" – mystery box collision
"coin" - Coin collection
"correct" - Correct letter guessed
"died" – player died, game over
"fall" - Fall impact
"hit" – for player attacks
"lostlife" - Health loss
"loadIn" – initial rendering of entities
"box" - Mystery box collected
"wrong" - Wrong letter guessed

5. Coin: Collectible coin that awards health points when the player touches it. Displays animated spinning coin effect, then disappears when player collides with it.
Methods:
collidesWithPlayer() – checks if player collects coin
disappear(int pixel) – makes coin disappear once collected
 
6. LetterTile: Letter puzzle tile representing an alphabet letter. Can be tinted/hidden to show only letters in the current puzzle answer. Disappears when correctly collected.
Methods:
isInAnswer(char[] ans) - Checks if letter is in answer array
disappear(int pixel) - tile disappears once player captures it
applyTint(int pixel, String colour) - Adds red/green tint to tile based on mystery box
 
7. MysteryBox: Contains random power-ups or handicaps. When collected, applies temporary effects like speed boost, slowdown, tinting, or enlargement.
Methods:
disappearBox(MysteryBox m) -disappears when collected by player
speedPlayer(int time) - Boosts player speed 
slowPlayer(int time) - Reduces player speed 
 
8. Enemy : Abstract parent class for all enemy types. Defines common enemy interface.
Goon: Walking enemy that moves back and forth within a fixed range.
 
9. PendulumAxe: Trap that swings in a pendulum motion. Player takes damage on contact with the blade.
Methods:
update() - calculates angle using sine wave
 
10. SpinningBlade: Trap that continuously rotates in place. Damages player on contact.
Methods:
update() - Increments rotation angle
collidesWith(Player player) - Tests collision using inset hitbox (10-pixel margin, 236×236 effective)

11. GroundSpike: Stationary ground trap. Damages player.
Methods:
collidesWith(Player player) - Tests collision using lower half only  

### Object Oriented Design:
All enemies inherit from an Enemy parent class. 



