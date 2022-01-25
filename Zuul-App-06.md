
IntelliJ Ultimate IDEA IJ-App06-Zuul Project
Description (10 Marks)

The student should write a description of their specific game, including how the game can be won or lost

This game is based on the classic console based game Colossal Cave Adventure by Will Crowther (1975) see

    Colossal Cave Adventure Short Play
    Colossal Cave Adventure Play Through
    Colossal Cave Adventure Clone GitHub Repo
    GitHub Repository
    Play the Game

User Requirements (10 Marks)

The student should replace the general user requirements below with a full set of specific user requirements of their chosen game

You have been tasked with creating a new small version of Zuul to use as proof of concept.
For this purpose you game should contain a minimum of 8 locations.
The game prototype must include the following new features:-

    Add a Player object with status including 2 attributes such as energy level and a score.
    A set of Items that the player can pick up and use (minimum of 4)
    A Map object that contains a set of at least 8 interconnected locations
    An increased set of recognised commands (minimum of 2 additional commands)
    A clear single objective with a way of winning the game, and losing the game.

Students can work in teams of 2 for this application.
Zuul Locations (10 Marks)
![https://github.com/BNU-CO452/bluej-apps21-miguelAg0st1nh0/blob/f473dff9b37b0d89f9234648b5f7fa78809e8d27/IJ-App06-Zuul_02/src/Design%20Scheme/Map.jpg](https://github.com/BNU-CO452/bluej-apps21-miguelAg0st1nh0/blob/f473dff9b37b0d89f9234648b5f7fa78809e8d27/IJ-App06-Zuul_02/src/Design%20Scheme/Map.jpg)
The student should replace this simple diagram to show how all the locations in the new game connect Zuul Starting Locations
Software Design (20 Marks)
UML Use Case Diagram (20 Marks for 10 use cases)

The student should add a use case diagram summarising the functionality of the game.
This can be reversed engineered or created from scratch before coding is completed.

Use Case Diagram
UML Class Diagram (20 marks for 10 classes)
![https://github.com/BNU-CO452/bluej-apps21-miguelAg0st1nh0/blob/f473dff9b37b0d89f9234648b5f7fa78809e8d27/IJ-App06-Zuul_02/src/Design%20Scheme/UML.jpg](https://github.com/BNU-CO452/bluej-apps21-miguelAg0st1nh0/blob/f473dff9b37b0d89f9234648b5f7fa78809e8d27/IJ-App06-Zuul_02/src/Design%20Scheme/UML.jpg)

The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods

The design must be an extension of this basic design which is based on the Command Design Pattern. Using this pattern each Command is a kind of ZuulCommand (inheritance) and is responsible for executing that command.

Basic Design

*The student should include a more detailed Class Diagram *
Black Box Testing (20 marks for 20 Black Box Tests)
 		
Game Walkthroughs (Testing 40% of total)

![https://github.com/BNU-CO452/bluej-apps21-miguelAg0st1nh0/blob/f473dff9b37b0d89f9234648b5f7fa78809e8d27/IJ-App06-Zuul_02/src/Design%20Scheme/Walkthrough.png](https://github.com/BNU-CO452/bluej-apps21-miguelAg0st1nh0/blob/f473dff9b37b0d89f9234648b5f7fa78809e8d27/IJ-App06-Zuul_02/src/Design%20Scheme/Walkthrough.png)

To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live. These walkthroughs should include

    Going into each of the rooms
    Winning the game
    Loosing the game
    Picking up each item
    Using each item
    Using each command word
    Updating the player status and score

Example Game
Programming Issues (20 marks for 10 issues)

* User can use the "use" command everytime in the game, even tho it does not change stats;
* Some commands can be called over and over again.
* Sometimes java throws nullpointer exception
    

Each member of the team must have posted at least 5 issues and a total of 10 issues
Application Evaluation (10 Marks for 5 improvements)

An evaluation with list of at least 5 ways the game can be improved or extended.
* By having a native update function that runs every frame.
* Controlling the randomness of all the functions that are related to use them, to make the game more fair and natural.
