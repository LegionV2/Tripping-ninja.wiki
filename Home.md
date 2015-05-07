Welcome to the Tripping-ninja wiki! Well... More like Tripping Hamster as we changed idea from ninja to hamster. This wiki will tell what the different classes created in this project are and how they are used.

# The skeleton classes:
The skeleton classes are classes which hold the backbone of the whole game, creating the foundation for the other classes to work with.

## Tile class:
The tile class are made to create the size of the tiles used for the world generation. The two size integers are used to represent the the size of the tile (SIZE) and the physical size of the tile (SMALL_SIZE). This is made so through "half tiles" such as slopes and corners that physical objects will not get stuck on invisible corners.

## World class:
Now that we have the variables to create a physical world, it is time to start making said world. Through a program called **"Tiled"** a map made of squares was created, with the squares using the size integers of the Tile class. Now the world class take these tiles through a JSON file and start to categorize each individual square to see if they need to be converted to a "solid" square or not. The square map in the JSON file either have a coordinate value (x and y) or have no value. If they have a value the render function will render them in the game as a solids image, with the load function loading the JSON map into the game and gather information on the solids it have gotten from earlier. Then in the getSpriteImage and the two following booleans inBounds and SolidTile creates the factor for what part of the tiles are vertical and horizontal, finds out if the map is within "sight of the camera" and confirms whether or not a spot is solid.
hitTest is used to see if another object is colliding with the tile. More on that later.

## Resources class:
In Resources, everything visually is created and loaded here for other classes to draw from. If something can be seen in the game it is here that it was taken from.

## SimpleSlickGame class: 
This is where the window for the game gets generated, but also where the game's frame and update interval is limited to 60 a second each. It is also here that the world is loaded and the different states from the State classes are created.
### Window class:
This class have the variables that creates the width and height of the game window for the game.


# State Classes:
The State classes represent what state the game is in. Currently there are four states each represented by their class and a meta class.

##States class:
This is the meta class, with its only function being to keep track in which state is indexed to what number for easy reference.

## MenuState class:
This class consists of the menu for the game which is an image for the controls of the game and a keypress function to enter the main game. At the very end is also an ID function to identify this state for other functions which tries to access different stages such as the above mentioned keypress function. All other state classes contain a similar ID function as well.

## GameState class:
This giant state class is where all the game action takes place. The state itself act as a single level for the game with an array of objects for player, obstacles and more as well as where these objects are to be placed.

In the render function the world as well as the objects in the array list, such as the player, is rendered and the lives and point trackers are drawn as well. In this function the "death reset" happens when the player fall too far down through a bottomless pit, placing the player at the beginning of the level. This is also where the "camera" g.translate is created.

The update function is where most of the interaction takes place. The if-statement sends the player to the End state which act as a "you-lose" screen. The following if-statement is the victory condition for when the player reaches a certain x-coordinate which is placed at the end of the level. This condition also sends the player to the Score state which acts as a victory screen while resetting the position of the hamster.
The changes to the variables **a** and **b** are based on the movement of the player to follow the player as he travels along the level. The if statement further down restricts the camera movement at each horizontal edge of the level (the if statements for **a**) as well as for a drop down a bottomless pit. (if statement for **b**) 
The for loop of the entities list is updating the positions of the sprites of the objects from the array list.

## EndState class:
When pressing escape while in the GameState one get to this screen which contains of a sad description and has a keypress function to send the player back to the title screen.

## ScoreState class:
When reaching the certain x-coordinate mentioned in the GameState class the player gets presented with this screen, having a sentence of what happens to the hamster and would also display the score if it was working and just like in the End state one can return to the title screen by pressing enter from the keypressed function.

#Other classes:
These classes are mostly for objects such as the player and obstacles.

##Box class:
Just like with the tiles needing a certain size but also a certain hit box, so does the objects needed to be placed in, creating a box acting as the objects visual size and another box acting as the objects actual size. The reason for the two different sizes is to make up for the fact that the sprites used for the object will not be completely square so having an actual size that is smaller than the visual size is to make up for the potential missing space. As a good rule of thumb: It will be less frustrating for players to not get hit when they should rather than being hit when they should not. This is exactly what the Box class does. It also has a hitTest function to see if it collides with anything in the environment.

## Entity class:
Having the boxes for the objects needed, this class creates the position, size and visual representation of the object through the render function, using an if-statement to draw the object where specified.
It is also in this class that the hitTest from World is used. These booleans called test"direction" check if it is hitting one of the solid tiles in the game. If it does it returns a **true** which will later be used for collision detection.
This class also contains the isGrounded boolean which is used in the following class to help with gravity.

## Hamster class:
This is the player class. Starting out the class creates a float for its speed and for when gravity is needed and have an initialize that start the hamster at a certain position whenever it is rendered with a default image of the hamster looking right.

In the update function an input is created for the movement with KEY_A and KEY_D for going left or right while also getting the right sprite so the hamster is facing the correct direction. The if-statement for "isGrounded == true" is used to make sure that when the player is standing on the ground that the gravity is nullified, while the "isGrounded == false" if-statement is used to apply gravity when the player is in the air.
Speaking of air, the jump function works by looking if the player is grounded while pressing the jump key (w). This is to make sure that the hamster cannot jump while being in the air. Once the jump button is pressed isGrounded is immediately set to false while adding height to the player while gravity is applying at the same time. The maximum downwards pull that gravity can apply with is limited by a terminal velocity if-statement that caps the gravity float at 8,0.
The final if-statements take the collision detection from the Entity class and uses the results (true and false) to actively stop the player. Once one of the test"direction" hits true the reverse of the speed of the hamster is applied to the hamsters speed resulting in total speed being 0. TestUp also changes gravity to 0 as TestUp being true means that the player has collided with something above him stopping his upward ascend. TestDown on the other hand makes sure that if it is true that isGrounded becomes true as the player has hit a horizontal surface. While TestDown is false isGrounded is also false to constantly simulate gravity while the player is in the air, be it through jumping or walking over an edge.

## Spider class:
The Spider class is only partially done, having a variable x and y start coordinate which can be set in the Game state when it has been added to the entities arraylist while its current image and size are both placeholders and can currently not interact with neither the environment or the player as of now.