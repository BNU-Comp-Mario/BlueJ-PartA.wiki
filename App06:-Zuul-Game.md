# App06: Zuul Game Console Application

## Description 
My "Zuul Game" is inspired in the "Colossal Cave Adventure" game. There are 8 rooms, 3 items and 1 player. The goal is to pick all three items and get back outside before the player runs out of energy. To play it there are a few commands that are important: go (and the chosen direction to move between rooms), pick (try to pick an hidden item), drink (drinks an energetic drink that boosts the player's energy by 50), show (shows inventory) and goal (remembers the player of the objective). There is also secondary commands like help (displays all commands) and quit (closes the game). 
### Item List
1. Knife
2. Flashlight
3. Energetic Drink
### Map
![Rooms Map](https://github.com/BNU-Comp-Mario/BlueJ-PartA/blob/master/images/zuulrooms.PNG)

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
![Use Case Diagram](https://github.com/BNU-Comp-Mario/BlueJ-PartA/blob/master/images/app06-UML-usecasediagram.PNG)  
### UML Class Diagram (20 marks for 10 classes)  
![My Design](https://github.com/BNU-Comp-Mario/BlueJ-PartA/blob/master/images/app06-casediagram.PNG)

## Black Box Testing (40 marks for 20 Black Box Tests)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | West from Outside  | "go west" from outside | Enter Pub | You are in the campus pub. | Exits: "Exits: east" |    
| 02 | Pick Energetic Drink | "pick" in Pub | Pick energetic drink | You picked an energetic drink | |    
| 03 | Show Inventory | "show" in the pub after picking | Display Energetic Drink | (X) Energetic Drink | There is also an Inventory Layout. |
| 04 | Drink  Energetic Drink | "drink" | Boost energy | Energy: 140 | Energy was 90 before the test. |  
| 05 | East from Pub | "go east" | Move Outside | You are outside the main entrance of the university. | There is also energy status and exits displayed. |  
| 06 | South from Outside | "go south" | Enter Lab | You are outside the main entrance of the university. | There is also energy status and exits displayed. |  
| 07 | East from Lab | "go east" | Enter Office | You are in the computing admin office. |------|  
| 08 | South from Office | "go south" | Enter Reception | You are in the reception. |------|  
| 09 | Pick Item | "pick" | Pick Flashlight | You picked a flashlight |------|  
| 10 | Try To Pick Item Again | "pick" | Pick Flashlight | There is no items in the room! | Once items are picked they disappear from the room |  
| 11 | Show Inventory | "show" | Show Inventory | (X) Flashlight |------|  
| 12 | Show Objective | "goal" | Show Objective | Pick up all three items and get back outside! | To win you only need the knife and the flashlight but to pick both of the items you will need more energy, so you'll need to pick the drink |  
| 13 | North from Reception | "go north" | Enter Office | You are in the computing admin office. |------|  
| 14 | West from Office | "go west" | Enter Lab | You are in a computing lab. |------|  
| 15 | North from Lab | "go north" | Go Outside| You are outside the main entrance of the university. |------|  
| 16 | East from Outside | "go east" | Enter Theatre | You are in a lecture theatre. |------|  
| 17 | North from Theatre | "go north" | Enter Gym | You are in the gym. |------|  
| 18 | East from Gym | "go east" | Enter Nursery | You are in the nursery. |------|  
| 19 | Pick Item | "pick" | Pick Knife | You picked a knife |------|  
| 20 | Test Victory | "go *" *until reach outside | Victory Message | Congratulations you won! |------|    
  
## Game Walkthroughs (Testing 40% of total)
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
### Testing is also provided as a text file in the BlueJ-App06 folder.
![Testing1](https://github.com/BNU-Comp-Mario/BlueJ-PartA/blob/master/images/app06testing1.PNG)
![Testing2](https://github.com/BNU-Comp-Mario/BlueJ-PartA/blob/master/images/app06testing2.PNG)
![Testing3](https://github.com/BNU-Comp-Mario/BlueJ-PartA/blob/master/images/app06testing3.PNG)
![Testing4](https://github.com/BNU-Comp-Mario/BlueJ-PartA/blob/master/images/app06testing4.PNG)

## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*
###
1. One variable was out of place. (Was inside a cycle and was always resetting.)
2. Struggled with the objective. "While" cycle was good but I had my "if" outside of the "while" and it never reached the "if statement". 
3. In the beginning I was not sure about what classes I had to create.
PS: Apart from those 3 issues (which weren't hard to solve) I had no real problems coding this game. I found it easy to make so I can't present any more programming issues unless I start inventing a few...

## Application Evaluation (10 Marks for 5 improvements)
###
1. Add enemies.
2. Add friendly interactions with citizens.
3. Add a timer. 
4. Add a Player 2.
5. Add a main menu where the player can chose between play, instructions, controls, records...
