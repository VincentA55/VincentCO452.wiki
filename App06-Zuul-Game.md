# App06: Zuul Game Console Application

## Description (10 Marks)
In this game you will be exploring the vast open world of your own home, making your way through on your quest for 
the breakfast that will fuel your next adventure.
Explore up to 8 different rooms.
Go anywhere you want, when you want
   
This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## My Zuul Rooms
![Zuul Starting Rooms](https://github.com/VincentA55/App06ZuulBlueJ/blob/main/Images/roomdiagram.png)
## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
![Use Case Diagram](https://github.com/VincentA55/App06ZuulBlueJ/blob/main/Images/zuulUMLUseCase.png) 
### UML Class Diagram (20 marks for 10 classes)   
![Basic Design](https://github.com/VincentA55/App06ZuulBlueJ/blob/main/Images/UMLclassDiagram.png)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | East from Bedroom  | ""go east" from bedroom | Enter bathroom | Enter bathroom | |    
| 02 | North from Bathroom| "go north" from bathroom | No exit message | "There is no door here!" | |    
| 03 | Wrong Direction | "Go Home" from Hallway1 | Go where? message | "Go where?! | |  
| 04 | Return to previous room | "go south from Hallway1 | Enter Bedroom | Enter Bedroom | |  
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*