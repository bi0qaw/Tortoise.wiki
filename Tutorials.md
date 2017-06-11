# Tutorials
[A particle line](#a-particle-line)
[[B particle line|#b-particle-line]]

## A particle line
This is a very straight forward tutorial that teaches you how to make a particle line using turtles. To goal is to make a 10 block long particle line in different directions.

First we have to register a command and create a new turtle. We use a player as the reference point as this will make it easier to see the particle line. You can of course create the turtle wherever you wish to.
```
command /line1:
    trigger:
        set {_turtle} to new turtle at player
```
It is good practice to remove the turtles once the code is executed. We don't want that our world gets filled with too many of these cute animals. We update our code accordingly.
```
command /line1:
    trigger:
        set {_turtle} to new turtle at player
        remove {_turtle}
```
Now we have to move the turtle around. Lets say we just want the turtle to move forwards and show one particle at every block. This can be done by creating a small loop that moves the turtle 1 block in every iteration and then displays a particle at its current location.
```
command /line1:
    trigger:
        set {_turtle} to new turtle at player
        loop 10 times:
            move {_turtle} by 1, 0, 0
            play coloured dust at location of {_turtle}
        remove {_turtle}
```
By executing this command you should now be able to see a line of red dust particles that go from the player's feet to the location 10 meter east of the player. This is because turtles are oriented eastwards by default. We can change the orientation of the the turtle by rotating it before we create the line.
```
command /line1:
    trigger:
        set {_turtle} to new turtle at player
        rotate {_turtle} by 0, 90, 0
        loop 10 times:
            move {_turtle} by 1, 0, 0
            play coloured dust at location of {_turtle}
        remove {_turtle}
```
This will create a line in the negative z-direction (south).

You can already see how easy it is to create very simple effects. Tortoise is a great addon because it allows you to take these very basic effects and extend them to make much more awesome stuff! We could, for example, rotate the turtle every time it moves a little bit forward. In the following code I added one line that rotates the turtle by 15 degree around the y-axis every time the loop is run. Can you guess what will happen to the particle line?
```
command /line1:
    trigger:
        set {_turtle} to new turtle at player
        rotate {_turtle} by 0, 90, 0
        loop 10 times:
            move {_turtle} by 1, 0, 0
            rotate {_turtle} by 0, 15, 0
            play coloured dust at location of {_turtle}
        remove {_turtle}
```
We created a curve! And all of this without doing any fancy maths. You just move the turtle a little bit, rotate it and the display the particles. Then you move the turtle again a little bit, rotate and show particles... This is very intuitive and is much like, for example, a car that makes a curve. Every time it moves a little bit forward it also changes slightly its direction. 