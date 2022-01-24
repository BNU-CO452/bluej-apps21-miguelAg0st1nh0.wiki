
App21 06 Zuul
Derek Peacock edited this page on 13 Dec 2021 · 22 revisions
Pages 49
CO452 Module Index

Module Scheme
Late Catchup
2021 Apps Requirements

App21-01-Enrolments
App21-02-Grades
App21-03-Products
App21-04-Stock
App21-05-Songs
App21-06-Zuul
Videos/Online

Pre-lesson Videos
Recorded Lessons
Online Sessions
Resources

Git and GitHub
IntelliJ Idea
Visual Paradigm
Example Home Page
BSc Awards
BlueJ Extensions
BlueJ Issues
Java SDK
Java IDEs
Coding Principals
MTA Exams
Module Marking

Plagiarism
Agile Marking
Testing Marking
Quality Marking
Surveys 2020

Survey Results
Survey Evaluation
2020-2021 Apps

App01: Lab Class
App02: Ticket Machine
App03: Student Grades
App04: Product Stock
App05: Product Stock App
App06: Zuul Game
App20-02 Tickets
Clone this wiki locally
App21-06: Zuul Game - Console Application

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

The student should replace this simple diagram to show how all the locations in the new game connect Zuul Starting Locations
Software Design (20 Marks)
UML Use Case Diagram (20 Marks for 10 use cases)

The student should add a use case diagram summarising the functionality of the game.
This can be reversed engineered or created from scratch before coding is completed.

Use Case Diagram
UML Class Diagram (20 marks for 10 classes)

The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods

The design must be an extension of this basic design which is based on the Command Design Pattern. Using this pattern each Command is a kind of ZuulCommand (inheritance) and is responsible for executing that command.

Basic Design

*The student should include a more detailed Class Diagram *
Black Box Testing (20 marks for 20 Black Box Tests)

Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total
Test No 	Proposed Test 	Data Entered 	Expected Result 	Actual Result 	Comments
01 	South from Valley 	"Go South" from valley 	Enter Slit 		
02 	West from Valley 	"Go West" from valley 	No exit message 		
03 	Wrong Direction 	"Go Home" from valley 	Go where? message 		
Game Walkthroughs (Testing 40% of total)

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

Each member of the team must have posted at least 5 issues and a total of 10 issues
Application Evaluation (10 Marks for 5 improvements)

An evaluation with list of at least 5 ways the game can be improved or extended.