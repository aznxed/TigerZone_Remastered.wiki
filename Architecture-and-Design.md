__"...architecture is the decisions that you wish you could get right early in a project" - Martin Fowler__

###UML Activity Diagram
The following is a UML activity diagram that was developed prior to writing code.
![](http://i66.tinypic.com/v3dk3s.png) 

###UML Structural Diagram
The following is a UML structure diagram that was developed prior to writing code.
![](http://i63.tinypic.com/34qv11v.png)

The entire application is written in Java. 

The game was built using behavior-driven design principles. Functions and methods were written with ubiquitous language. For example, Deck.getTop() gets the top tile in the deck. Deck.isEmpty() checks if the deck is empty. Variables are assigned as they would be while playing an actual game. For example, while holding a tile, it does not have a coordinate or rotation, we can only see what's on the tile. Only when we place the tile on the board, does the coordinate and rotation become significant.

The UI was developed in it's own class and is independent of the game. According to Robert Martin, a good architecture hangs the UI off application like an appendix. So, that it can be removed if it doesn't work. 

The TCP client 


