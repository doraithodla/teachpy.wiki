Here is how I teach the first few days of Python using Turtle module. 

1. Draw a square without using loops (fd, rt repeated) - Type in the code and ask people to guess what the code will do. Explain that fd forwards the turtle (thereby drawing a line) and rt (turns the point by the specified angle). In some classes a few people answer. Most wont. Run the progam to show what happens. 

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


