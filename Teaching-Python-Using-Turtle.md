Here is how I teach the first few days of Python using Turtle module. 

## Session-1

1. Draw a square without using loops (fd, rt repeated) - Type in the code and ask people to guess what the code will do. Explain that fd forwards the turtle (thereby drawing a line) and rt (turns the point by the specified angle). In some classes a few people answer. Most won't. Run the progam to show what happens. 

1. Change the program to use a loop (for.. range()) and redraw the same figure
1. Ask the class to guess what to do for drawing a triangle. Try everything they tell you (even if wrong)
1. Introduce variables - side (length of side), number (number of sides) and redo square and triangle. Ask the class what is the generic formula for drawing any n sided polygon? (answer angle= 360/number of sides)
1. Define polygon as a function that accepts 2 parameters polygon(n, l) - n is number of sides and l is the length

So far we taught them import (turtle), calling functions (fd, rt), using functions with parameters, loops, defining a function, formal parameters, invoking a function (that you defined). 

Exercises:
1. Ask them to draw different shapes by varying n and l
2. Ask them to draw a house
3. Ask them to draw a door to a house

## Session-2
1. Define another function move(x,y) - penup(), goto(x,y), pendown()
1. Describe the random number module and pick randint
1. Show a polygon being drawn at random x and random y
1. Show them how to fill a shape (befin fill, end fill)
1. Show them a few colored polygons
1. Show them rotating polygons using a for loop
1. Show them the turtle co-ordinate system
1. Ask them to explore the turtle module (help in the Python docs)

Exercises-2
1. Ask them to generate random coordinates and draw their houses at these coordinates
1. Ask them to paint their houses with different (perhaps random) colors
3. Ask them to draw a tree

# Session-3
1. Teach circles and arcs
1. Animation
1. Interaction (a simple scribble application)
1. Animate falling balls and shooting at them (when the contact is made the ball explodes)
1. Let them take some of the examples given in the turtle document and study them.

Exercises:

1. Teach them how to make functions (a cloud function, a bird function, a tree function, a house function) and use the functions. 
1. Create random scenes (clouds, birds, trees, houses)

# Session 4

1. Pick a few programs and ask them to make specific changes
1. Teach them to create a simple git account and a repository
1. Teach them how to share their exercises using their git repos
1. How to do versions 

# Session 5 and 6

Work on a mini project

