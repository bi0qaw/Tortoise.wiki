# Turtles
Turtles form the core of Tortoise. A turtle is an invisible entity that you can add to your Minecraft world. The only purpose of a turtle is to act as a reference point in your world. These points can be used to display particle effects, place blocks or move entities around. Much like other entities, turtles have a *location* and an *orientation*. They can also be *moved* and *activated*. And finally, they can form a *family*. This page will explain all the different aspects of turtles in detail and show how they can be created and manipulated.

* [Creation](#creation)
* [Movement](#movement)
* [Rotation](#rotation)

## Creation
The syntax to spawn a new turtle is as follows
```
new turtle at %location%
```
This will return a new turtle object. An example usage could be
```
set {_turtle} to new turtle at player
```
This creates a turtle at the player that is looking in the x-direction. A new turtle stores only a location and an orientation. Later on, we can give the turtle a *name*, a *family* or even add a *function* that it can execute. But for now we will focus on location and orientation.

***

## Movement
We can move our new turtle with the following commands
```
move %turtles% to %location%
move %turtles% by %number (forwards)%, %number (up)%, %number (right)%
move %turtles% by %vectors%
```
The first expression simply teleports the turtle to a new location. The second expression moves the turtle forwards, upwards and to the right. To move the turtle backwards, downwards or to the left you have to use negative numbers. The following example moves the turtle one block forwards, two blocks downwards and three blocks to the left.
```
move {_turtle} by 1, -2, 3
```
The third and final movement command allows the turtle to be moved by a vector. The values of the vector determine by how much the turtle will move forwards, upwards and to the right. The following example moves the turtle one block forwards, two blocks downwards and three blocks to the left.
```
set {_vector} to vector 1, -2, 3
move {_turtle} by {_vector}
```
Note that these movements depend on the orientation of the turtle! If the turtle is looking in the y-direction it will move along the y-axis if you execute `move {_turtle} 1, 0, 0`. So you should always remember that the orientation of the turtle determines what it considers as forward, upward and right and not the minecraft coordinate system.

***

## Orientation
We have three different options to control the orientation of a turtle
```
rotate %turtles% by %number (forward-axis)%, %number (upward-axis)%, %number (right-axis)%
rotate %turtles% by %vectors%
align (forward|backward|upward|downward|right[ward]|left[ward])(-| )axis of %turtles% with %vector%
```
The first command rotates a turtle around the forward-, upward- and right-axis. So if you want to make the turtle look into the z-direction instead of the x-direction you would execute the following code
```
rotate {_turtle} by 0, 90, 0
```
This rotates the turtle by 90 degree around the upward-axis (which is the y-axis by default). A second option would be to rotate the turtle by a vector. This vector works exactly the same way as in the movement expression. To achieve the orientation from x-direction to z-direction the following lines can be executed
```
set {_vector} to vector 0, 90, 0
rotate {_turtle} by {_vector}
```
These expressions are, however, not always very convenient. Especially if rotations around multiple axes are required. Often, it is much easier to define in which direction the turtle should look. This is achieved by the third expression. Here we can align the turtle with a vector. If we want the turtle to have a yaw of 90 and a pitch of 45 we can run the following script
```
set {_vector} to vector from yaw 90 and pitch 45
align forward axis of {_turtle} with {_vector}
```
Or if we want the turtle to look at a certain player
```
set {_vector} to vector from location of {_turtle} to location of player
align forward axis of {_turtle} with {_vector}
```
Or if we want to make two turtles look in the same direction
```
set {_vector} to forward axis of {_turtle1}
align forward axis of {_turtle2} with {_vector}
```

In the last two sections we learned how to move and rotate a turtle but sometimes we want the turtle to stay and just grab a location relative to its position. This can be achieved in two different ways, once with numbers and once with a vector. As usual, the number and vector methods work in exactly the same way.
```
location %number (front)%, %number (above)%, %number (right)% from %turtle%
location %vectors% from %turtle%
```
The first expression gives a location a certain amount of blocks in front, above and right of the turtle. The following line gets the location 1 block behind, 2 blocks above and 3 blocks to the left of the turtle
```
set {_location} to location -1, 2, -3 from {_turtle}
```
The same in vector notation
```
set {_vector} to vector -1, 2, -3
set {_location} to location {_vector} from {_turtle}
```

 

