
#  About Game(Currently Untitled)
## ************************Premise************************

The premise of this game is that the player wakes up imprisoned in a castle accused of being thief. She needs to escape the castle, but her father has been imprisoned too and she must rescue him first. In her adventure she will gain new abilities and find new companions aid her in her search. 

Note: I am working on getting the gameplay running smoothly before working on the story so as of now there is no official title and no official names for any of the characters. 

## ************************Gameplay************************

This game is currently set to feature 2D 16-bit medtroidvania style gameplay. The player will start out with only a basic moves that gets upgraded through exploration. What will make this game unique from most other popular medtroidvanias is that the player will not only gain new skills, but new playable characters as they proceed through the game. So far the game only has two characters, a thief and a wizard. 

***

***

### ************************Theif************************

The thief will be a close range mobility based character. For example the thief will gain abilities such as wall jumping, double jumping, and a grapple hook that let's her swing from chandeliers in the castle. Her weapon is a close ranged knife that swings quickly.


### ************************Wizard************************

The wizard, on the other hand will be more of a ranged character with utility. He will gain abilities such as a potion that he throws on the ground that is bouncy, the ability to teleport past barriers and throw bombs to uncover secret areas. His staff will shoot projectiles that do AOE damage. In addition to this the wizard will be a slower and his jumps will be more floaty than the thief. 

***

***

Each character with their respective abilities should provide the player with unique puzzle solving and combat. Currently the player can switch between the characters at will, but this may be changed.

##  Goals
### ************************Current Goals************************
1. Make a fully functioning AI enemy with an idle, chase, and attack state.
2. Fix ladders so that they are less buggy.
3. Make highlight current possible grapple point.
4. Refine current code to fix bugs and improve gameplay elements.

### ************************Long Term Goals************************
1. Add wizard character abilities.
2. Create in-game tutorial
3. Make items and power-ups acquirable and place them around the map.
4. Add more enemy types.
5. Add in a boss battle
6. Improve animations and add particle effects

### ************************Stretch Goals************************
1. Make custom background for the game.
2. Add custom music and sound effects.
3. Add new areas with more abilities and enemies.
4. Create new special weapons.
5. Make characters customizable.
6. Add skill trees

***

***
# Current Progress

### Visuals

So far in this game I have created sprites for the thief with the basic animations for standing idle, running, jumping, climbing ladders, swinging on grapple, swinging a sword, and wall grabbing. I have also implemented all of these features for the thief.

### Gameplay

************************Run:************************ The player can run either direction(including up and down stairs).

************************Jump:************************ The player can jump. If the jump button is held down the player will jump higher.

************************Wall Jump:************************ The player will jump off of a wall if they press the jump button while wall grabbing.

************************Wall slide:************************ The player can wall slide to move slower down walls.

************************Sword Swing:************************ The player can swing their sword on the ground and in the air. They can also perform a downward swing while airborne.

************************Ladder Climb:************************ The player can climb up or down ladders. They can also jump off of them with the jump button.

************************Grapple:************************ The player can grapple to nearby chandiliers and swing from them. They may also adjust the length of the rope and control their swing while the grapple is deployed. For easy game play, the grapple automatically attaches it's self to the nearest chandelier that the player is facing (within the ropes range). So the player just has to jump and press the grapple button, and if there is a chandelier nearby a grapple will be created that the player can swing from.

************************Switch Character:************************ There is also a button that will switch between the thief and the wizard, but the wizard can only run and jump at the moment.

Each of these actions are easy to perform, and the camera smoothly follows the player throughout the game world. However, many of these actions still need to be refined and polished for smoother and more fun gameplay. 

### Game World

I have created an initial map that will feature a large portion of the game. But as of now it is just a bare bones playground for my character to traverse while I work on gameplay. The only parts of the map that the player can currently interact with are the walls, ladders, and grapple chandeliers.

### Disclaimer

This game is still in the prototyping phase and none the details discussed on this page are final or certain. 

### Credit

Thanks to Raou for providing me with a tile set for the game world: https://www.gamedevmarket.net/asset/gothic-platformer-tileset-5517/