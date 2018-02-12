# Requirements Document (Rev 0)

Prepared by: Team Fungi

Vicky Bilbily - 001317465

Niko Savas - 001300247

Christopher Cagna - 001161005

Joseph Manalo - 001304227

Cole Huot - 001313111

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: 17-10-2017

## The Purpose of the Project

### Background


Follicle Abduction is a video game we are creating for the Software Engineering Game Design Capstone course, SFWR ENG 4GP6. As Software Engineering students, it is required that we complete a capstone course in order to receive an accredited Engineering degree.

### Goals

Our primary goal for this project is to create a unique asymmetric sci-fi co-op game packed with adventure, puzzle, and stealth challenges. In the process of creating the game, we hope to demonstrate our increasing skill set, and use it to produce a unique enjoyable experience for our target audience.


## Stakeholders

**Clients:**
* **Dr. Carette (Course Instructor):** 
As instructor of the course, Dr. Carette wants to see the project through to a successful completion. He defines the deliverables that are to be completed along the way, as well as their deadlines. He also provides general guidance about the process of developing a game.

* **Dan Szymczak (Teaching Assistant):** 
Dan is an assistant to Dr. Carette, providing more regular and direct guidance to the team. He will also be grading the deliverables.

**Customers:**
* Follicle Abduction is currently being created for only the clients. Therefore, the clients will serve as the customers

**Other Stakeholders:**
* Academic Integrity Officer, McMaster University. 
Will ensure all course work is original and devoid of any violations within Academic Integrity. 

* Judges
Will judge our final demo and presentation.

**Users:**
* **Players**
 Include the stakeholders listed above, as well as ourselves, our friends, families, and potential employers. The players want the game to be fun and impressive.
 
* **Play Testers**
Include individuals whose play style and flow should be altered to test the functionalities of the game and provide feedback for the design team.
 
**User Participation:**
* **Play Testers**
Particular user groups will be used for different play testing purposes to better utilize their strengths.

**Maintenance Users and Service Technicians:**
* **Online Server and database**
Follicle Abduction will seek a currently unconfirmed online service for online storage and playability. The maintenance of these functionalities will be handled by this service. 


## Mandated Constraints


### Solution Constraints

The requirements set forth by Dr. Carette. He has stipulated the Unity Game Engine must be used. 

### Implementation Environment of the Current System

The game must run on one of the various operating systems supported by Unity: Windows, OSX, iOS, Android. The game is constrained to input and output mechanisms that are supported by devices running these operating systems.

### Partner or Collaborative Applications

* **Unity:**
Any constraints specified by the Unity team, as well as the Unity engine.

* **Online Database**
Any constraints specified by the currently undetermined online database service. This may include storage, transfer, and access restrictions.

### Off-the-Shelf Software
* **Unity Personal:**
Usable for free given annual gross revenue does not exceed $100k. Given the scope and goals of this project, this constraint should not be an issue.

### Anticipated Workplace Environment
The game is expected to be played on laptop or desktop computers with medium hardware specifications. All such devices are expected to be equipped with mouse/keyboard or other game input devices. It is also expected that the two players must be in a setting where they are able to communicate with each other. Either they should be within physical vicinity of each other, or have access to a video- or voice-calling service through which they can communicate.

### Schedule Constraints
The completed project is expected by April 2018. This mandatory deadline has been set by Dr. Carette and must be achieved

### Budget Constraints
As a non profit educational project composing of software creation, the expected required budget is zero dollars. However, there are no monetary constraints.

## Naming Conventions and Terminology
* **Unity Personal - Game Engine (Unity)**
A free version of Unity - Game Engine we will be using to create Follicle Abduction

* **Cooperative (Co-op)**
A style of gameplay where users must work together in order to advance and be successful within the game

* **Personal Computer (PC)**
A personally owned general purpose computing machine capable of running and installing applications.
For the purposes of this project, the strict definition of a Personal Computer will be used, and therefore PC will refer to both Windows and MacOS X Operating Systems.

* **Operating System (OS)**
The software that supports the computers basic functions. Examples of relevant operating systems are Windows, MacOS x, and Linux.

* **User Interface (UI)**
Facilitates the view of the game, and generates information for the user. When within gameplay this is sometimes called a Heads Up Display or HUD.

* **Science Fiction (SCI-FI)**
A genre of futuristic setting for which media can be set.

* **Artificial Intelligence (AI)**
The apparent intelligence applied to entities in the game which allows them to make predetermined choices based on the current state.

* **Non-Playable Character (NPC)**
Refers to an AI character which whom the player may interact or acknowledge.

* **Input/Output (IN / OUT / IO)**
Refers to the input of user commands and output of the application.


* **Three Dimensional (3D)**
A dimension which exists with three axis, as with our physical world.

* **Product Use Case (PUC)**
Expands a scenario with visual representation and draws relationships between the entities involved.

* **Human**
The player who, as the human prisoner in the story, moves their human avatar within the 3D world in first-person.

* **Alien**
The player who, as the alien activist in the game story, uses the so-called terminal or console, interacting with its 2D symbolic representation of the level.


### Relevant Facts and Assumptions
**Relevant Facts**
* Co-op games tend to have a high emphasis on working as a team to achieve a goal. This usually requires excellent communication between the players.
* Unity Personal is free given annual revenues remain under $100k.
* Use of Autodesk Maya Student Version for non-commercial and non-profit purposes is free.

**Business Rules**
* A Final demo of our game must be given in April 2018.

**Assumptions**
* The game will include adventure elements such as exploration and collecting items.
* The game will provide challenge players with a variety of puzzles to be solved.
* The gameplay will involve stealth components which may cause players stress.
* The game will require teamwork between players in order to be completed.
* The demo environment will match that of a suitable gameplay environment with functioning visual and audio outputs.
* Only 15 minutes of gameplay is required.
* Assets may be borrowed given we disclose our sources.
* Follicle Abduction will not be released for commercial gain.

## The Scope of the Work

### Existing Inspirations
* **Hacktag:**
A 2 player co-op stealth game featuring asymmetric gameplay. Our team discovered this title while in the design process of Follicle Abduction.

* **Keep Talking and Nobody Explodes**
An assymetric couch co-op bomb-defusal game that requires a significant amount of vocal communication between players in order to solve high-pressure puzzles.

* **Games Based on American Action Cinema:**
Follicle Abduction was originally inspired by action films where the characters were performing tasks cooperatively and remotely. We acknowledge games based on these films have been created. Some examples are the game series Mission Impossible and James Bond 007.


### Context of the Work
* The game will be designed as an adventure/puzzle game with high-pressure and stealth elements.
* A demo consisting of 15 minutes of gameplay will be shown and evaluated.
* Development of the game is primarily being created as a capstone project to be evaluated by the professor and TA.
* Outside of the stakeholders directly related with the creation of the game, the target consumers are gamers of all skill levels with an increased accessibility to those without prior gaming experience.


![](https://i.imgur.com/Cza6QRj.png)


### Work Partitioning
N/A
### Specifying a Business Use Case
N/A
## Business Data Model and Data Dictionary
### Business Data Model:
* The systems data model is restricted to the use of all data defined by Unity. This includes Objects, Entities, classes, ect.
## Data Dictionary
* The data dictionary is restricted to the use of all data information defined by unity. This includes attributes, objects, classes, and IO steams.
## The Scope of the Product

### Product Boundary
![](https://i.imgur.com/8XEKKmz.png)


### Product Use Case (PUC) Table
| PUC No. | PUC Name | Actor(s) | Input/Output |
|:---:|----------|----------|--------------|
|1 |Traverse the World |Player(Human) | Key (IN), location (OUT) |
|2|Directing the Camera|Player(Human)| Mouse (IN), angle (OUT)|
|3 |Interaction with World Objects |Player(Human) |Key Input (IN) |
|4 |Selecting a Node |Player(Alien) | Mouse (IN), boolean(OUT)|
|5 |Completing a Node |Player(Alien) | Mouse and key(IN), boolean(OUT)|
|6 |Use a completed node. | Player(Alien) | Mouse and key(IN), boolean(OUT) |
|7 |Getting Caught (Human) | Player(Human) | Failure message (OUT) |
|8 |Completing Level (Human) | Player(Human) | Success message (OUT) |
|9 |Completing Game | Player(Any)| Success message (OUT)|
|10 |Host Game | Player(Any)| String (IN), boolean (OUT)|
|11 |Join Game | Player(Any)| String (IN), boolean (OUT)|
|12 | Select Role | Player(Any)| Key Input(IN)|
|13 | Start Level | Player(Any)| Key Input(IN)|
|14 | Restart Level | Player(Any)| Key Input(IN)|
|15 |Pause| Player(Any)|Key Input(IN)| 
|16 |Unpause|Player(Any)|Key Input(IN)  |
|17 | Display Settings | Player(Any)| Key Input(IN), Settings (OUT)|
|18 | Change Settings|Player(Any) |Key Input(IN), Settings (OUT) |
|19 | Exiting World|Player(Any) |Key Input(IN) |
|20 | Launch Application| Player(Any)| Key Input(IN) |
|21 | Close Application| Player(Any)|Key Input(IN) |
|22 | Traverse Console Display |Player (Alien) | Mouse (IN), bounds and location (OUT)|

### Individual Product Use Cases

| PUC No. 1 | Traversing the World  |
|---|---|
| Trigger | The player inputs a key from the set {W, A, S ,D}. |
| Preconditions | The game is currently in progress; the player is spawned in a level. |
| Procedure | Read key input; generate appropriate direction vector; move character to their new location. |
| Outcome | The player has moved their avatar in the game world. |

| PUC No. 2 | Directing the Camera  |
|---|---|
| Trigger | The player moves their mouse. |
| Preconditions | The game is currently in progress; the player is spawned in a level. |
| Procedure | Read mouse input; calculate appropriate angle; rotate the camera accordingly. |
| Outcome | The player has rotated their view of the game world. |

| PUC No. 3 | Interacting with World Objects  |
|---|---|
| Trigger | The player clicks on an interactive object OR presses a key while in the vicinity of an interactive object. |
| Preconditions | The game is currently in progress; the player is spawned in a level; the object is currently interactive. |
| Procedure | Read input; determine ; rotate the camera accordingly. |
| Outcome | The player has rotated their view of the game world. |

| PUC No. 4 | Moving between nodes  |
|---|---|
| Trigger | The player inputs a key (W, A, S, D) |
| Preconditions | The game is currently in progress; the alien player is spawned; the node in the direction of movement is unlocked. |
| Procedure | Move alien player along node connection to select node in the direction of movement.  |
| Outcome | The node's selected flag is set to TRUE, there is a visual indicator apparent to the player. |


| PUC No. 5 | Completing a Node  |
|---|---|
| Trigger | The player performs a variety of mouse and keyboard actions. |
| Preconditions | The game is currently in progress; the player is spawned; the node is currently visible and selected; the node is not yet completed; the node is unlocked. |
| Procedure | Check actions against required completing actions for that node; if correct, complete the node; unlock the child nodes. |
| Outcome | The node's completed flag is set to TRUE, there is a visual indicator apparent to the player. All the child nodes of the completed node become unlocked i.e. ready to be completed too. |

| PUC No. 6 | Use a completed node.  |
|---|---|
| Trigger | The player presses a key |
| Preconditions | The game is currently in progress; the player is spawned; the node is currently visible and selected; the node is completed; the node has a "use" action |
| Procedure | Check that the node has a use option; if so run the "use" action |
| Outcome | The node's "use" action gets run. |

| PUC No. 7 | Getting Caught (Human) |
|---|---|
| Trigger | The player is located within the line-of-sight of a guard. |
| Preconditions | The game is currently in progress; the player is spawned; there is at least one guard in the level. |
| Procedure | Check if location of player falls within the line of sight of each guard in the level.  |
| Outcome | Both players are presented with a failure message, the level is restarted automatically. |

| PUC No. 8 | Completing Level (Human) |
|---|---|
| Trigger | The player moves their avatar to the end-point location within the game. |
| Preconditions | The game is currently in progress; the player is spawned; enough time has elapsed that the player has been able to reach this location.  |
| Procedure | Check location of player; compare location of player to location of end-point.  |
| Outcome | Players complete the level! Level is marked as complete, new level is unlocked, new level is begun. |

| PUC No. 9 | Completing Game |
|---|---|
| Trigger | The players complete the final level of the game. |
| Preconditions | the player is on the last level; the player completes the last level.  |
| Procedure | Check if there is no subsequent level.  |
| Outcome | Players win the game! A win screen is shown for a few seconds then the players are taken back to the main menu. |

| PUC No. 10 | Host Game |
|---|---|
| Trigger | The player selects the menu button to host a game after entering a desired port. |
| Preconditions | The desired port is not already in use.  |
| Procedure | Verify that the port is not already in use, then wait for a second player to connect.  |
| Outcome | The hosting player is placed in temporary lobby menu while awaiting another player. |

| PUC No. 11 | Join Game |
|---|---|
| Trigger | The player selects the menu button to join a game. |
| Preconditions | Another player has already hosting a game and is looking for another player. The entered IP and port information matches a hosted game.  |
| Procedure | Check if there is an available slot in the host game, upon confirmation from other player, join the host game.  |
| Outcome | The joining player is placed in the same lobby instance as the host player. |

| PUC No. 12 | Select Role |
|---|---|
| Trigger | The player selects either "Human" or "Alien" from the menu. |
| Preconditions | Both players are connected; The other player has either not selected a role or has selected the other role.  |
| Procedure | Check to make sure that the both players are not choosing the same role, then set the players role.  |
| Outcome | The player's role is set to the selected role. |

| PUC No. 13 | Start Game  |
|---|---|
| Trigger | Players select a level to play OR players just completed a level and automatically advance to the next one. |
| Preconditions | The game world is not currently running |
| Procedure | Ensure the game is not currently running; ensure both players are both connected; start level.|
| Outcome | Players are spawned in the initial state of a level. |

| PUC No. 14 | Restart Game  |
|---|---|
| Trigger | Player presses restart in pause menu OR either player gets caught (loses) |
| Preconditions | The game world is currently running. |
| Procedure | Check which level the players are currently in; ensure both players are still connected; terminate level; start level. |
| Outcome | Players are spaned in the initial state of the level. |


| PUC No. 15 | Pause  |
|---|---|
| Trigger | The player presses the pause key |
| Preconditions | The game world is currently running and not in pause mode |
| Procedure | 1. Halt play 2. Enable the unpause button
| Outcome | Play Resumes |

| PUC No. 16 | Unpause  |
|---|---|
| Trigger | The player presses the pause key |
| Preconditions | The player is in pause mode |
| Procedure | Resume play; disable unpause option|
| Outcome | Play Resumes |
 
| PUC No. 17 | Display Settings  |
|---|---|
| Trigger | The player selected the settings button from the pause menu |
| Preconditions | The player is viewing the title screen or pause menu |
| Procedure | Display the settings |
| Outcome | The current game settings are displayed to the player |
 
| PUC No. 18 | Change Settings  |
|---|---|
| Trigger | The player changes the value of a game setting |
| Preconditions | The player is viewing the Game Settings Menu |
| Procedure | Change the settings to the updated values; display the updated values |
| Outcome | The values are updated |

| PUC No. 19 | Exit World  |
|---|---|
| Trigger | The player selects "Give Up" from the menu screen |
| Preconditions | The game is currently inside the game world |
| Procedure | Inform the player of possible lost progress; await confirmation; return player to title screen|
| Outcome | The application closes |

| PUC No. 20 | Launch Application  |
|---|---|
| Trigger | The player opens the executable for the game. |
| Preconditions | The player is using a machine running Mac OS or Windows 10. |
| Procedure | Launch the application |
| Outcome | The application displays the main menu. |

| PUC No. 21 | Close Application  |
|---|---|
| Trigger | The player selects "Quit" from the menu screen |
| Preconditions | The game is currently idling outside game world |
| Procedure | Terminate the application |
| Outcome | The application closes |

| PUC No. 22 | Traverse Console Display  |
|---|---|
| Trigger | Moving or scrolling mouse while hovering over console/2D symbolic map view of level. |
| Preconditions | A level is being played; the players are spawned in the level; the current map view is big enough to move around in. |
| Procedure | Check mouse location; check mouse scroll data; modify map view accordingly. |
| Outcome | The player moves the current viewport of the map or zooms in/out. |


## Functional Requirements

### Core Mechanics

As this is an assymetric co-op game, there are two different primary gameplay modes: one for the alien and one for the human. We have divided the Core Mechanics Functional Requirements into sections accordingly.

#### Primary Gameplay Mode
The requirements in this section apply both for the whole game, including the human and the alien.

<table>
  <tr>
    <td><b>ID</b>: 9-1</td>
    <td colspan="2"><b>Type: Functional</b> </td>
  </tr>
  <tr>
    <td><b>PUC:</b> 12</td>
    <td colspan="2"><b>Originator:</b> Vicky Bilbily (October 16, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b> </td>
    <td colspan="2">The system cannot begin game cannot without exactly two players connected and ready to play.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2"> Game only has a two-player co-op mode.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
          System does appropriate checks that exactly two players are online before starting level.
          If not exactly two players are online, level does not begin.
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 5</td>
    <td><b>Dissatisfaction:</b> 5</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>ID:</b> 9-2</td>
    <td colspan="2"><b>Type:</b> Functional (Primary Gameplay Mode)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 7, 8</td>
    <td colspan="2"><b>Originator:</b> Vicky Bilbily (October 16, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b> </td>
    <td colspan="2">Player must play as either alien or human for each level.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2"> Only one player can play either role at a time in order for the game to function.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
        Players are given the option to play as either alien or human.
        If one role is already selected, player can only choose the remaining option.
        Game does not begin until both roles are selected.
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 5</td>
    <td><b>Dissatisfaction:</b> 5</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>ID:</b> 9-3</td>
    <td colspan="2"><b>Type:</b> Functional</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 6, 7, 12</td>
    <td colspan="2">Originator: Vicky Bilbily (October 16, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b> </td>
    <td colspan="2">The system must be able recognize when either player is caught and restart the level accordingly.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The game has a lose-condition that must be enforced in order to create stress and motivation for the players.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
Players are returned to the starting conditions of the level when either is caught by a guard.
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 4</td>
    <td><b>Dissatisfaction:</b> 4</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>ID:</b> 9-4</td>
    <td colspan="2"><b>Type:</b> Functional</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 1, 5 </td>
    <td colspan="2"><b>Originator:</b> Vicky Bilbily (October 16, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b> </td>
    <td colspan="2">The system must ensure synchronization between the two player views.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The core gameplay relies on real-time interaction between both players and the game level.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      Changes in game state are reflected in the views of both players.
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 5</td>
    <td><b>Dissatisfaction:</b> 5</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>


<table>
<tr>
<td><b>ID: </b>9-5</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: 8, 11 </b></td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system recognizes when the players reach the end of the level, completing it.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The game has a win-condition that must be enforced in order to motivate the players and allow progression through the game.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>When the human reaches the designated end-point location in a level, both players are shown a success indicator on their screen, then the next level is started for both players.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-6</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: 11 </b></td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system stores all levels of the game, including their intended chronological order.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Players must be able to access all levels of the game. The levels should be made available to the player in their intended order.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>A player is able to select to play the next chronologically available level.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-7</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: 8, 11 </b></td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system keeps track of which levels a player has completed, and therefore unlocked.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The players should be able to re-play all levels they have previously completed. They should also be able to continue forward to the next chronologically available level after the one they last completed. </td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The player selects to play a level they have previously unlocked, and it opens.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

#### Primary Gameplay Mode - Human
Requirements in this section are specific to when the player is playing the role of the human.

<table>
<tr>
<td><b>ID: </b>9-8</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>1</td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The player must be able to move their character with a first-person style interaction.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The player must be able to get around the level in order to solve puzzles and eventually complete the level.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The player uses the keyboard to move, and their in-game avatar and camera move accordingly.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-9</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>2</td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The player must be able to control the camera.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The player needs to be able to look around in order to gain necessary information to complete puzzles and levels.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The player uses the mouse to look around and the camera moves accordingly</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-10</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>3</td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The player must be able to interact with objects in the game world.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Interacting with various objects in the world, such as pressing buttons and picking items up, is essential to solving puzzles and progressing through the game.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The player approaches an object and left-clicks, the desired outcome from the interaction is performed.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-11</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>3</td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must be able to match the correct object-interaction to the appropriate outcome.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Interacting with different objects in different ways can have different effects. When a player interacts with an object, the system must ensure it changes the state of the game appropriately, so that puzzles may be solved as intended.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The player clicks a button and a door opens, as intended.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-12</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>6</td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must control AIs to move along their intended paths.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The stealth mechanic of the game revolves much around avoiding AI guards that walk fixed paths.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>A guard walks consistently back and forth down a hall.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>3</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-13</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>6</td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must recognize if the player is caught, that is, when the player is within a guard's line-of-sight.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>If the system cannot identify this lose-condition, then there are no consequences to being seen by a guard, removing much of the stealth aspect of the game.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The player walks into the line of site of a guard and the team loses the level.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>3</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-14</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>3,6</td>
<td colspan=2><b>Originator:</b> Vicky Bilbily</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must recognize events that catch the attention of the guards, and move the guards in the direction of the event.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Events such as alarms going off should have reprucussions in this stealth-based game, in order to add to the high-pressure gameplay.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>An alarm goes off and guards run in the direction of the alarm until it stops.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>3</td>
<td><b>Dissatisfaction: </b>3</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

#### Primary Gameplay Mode - Alien
Requirements in this section are specific to when the player is playing the role of the alien.
<table>
<tr>
<td><b>ID: </b>9-15</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>13</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The alien must be able to view the console, displaying a top-down 2d map of the level.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The console is the main view for the alien character, as most of the information is displayed there.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The console is visible to the alien during the game.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-16</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>13</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The alien must be able to see the location of the human on the map.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>To direct the human, the alien should be able to see where the human is in the map.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The 2d map stays updated with the human's most recent location.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-17</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>4,5</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The alien must be able to interact with a grid of nodes on the map.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The primary solo challenges for the alien player use node traversal.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The nodes for a level must be visible when the level is loaded.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-18</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>5</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>Each node can have 0 or more child nodes.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>When a node is completed, all child nodes are unlocked and can then be completed by the alien.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>If a node is completed, all child nodes are unlocked.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-19</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>5</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>Completing a node presents more information to the alien.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The incentive to complete nodes is to gain information that is otherwise unobtainable.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>When a node is completed, relevant information is revealed.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>3</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-20</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>3,6</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must keep track of the suspicion level of the alien.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Some actions performed by the alien raise suspicion, which can effect gameplay at different levels.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The system stores the amount of suspicion of the alien player.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-21</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>3,6</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>Relevant actions increase the suspicion level of the alien.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Some actions such as failure to complete puzzles in time increase the suspicion of the alien.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>Cases determined to be suspicious should increases the suspicion level.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-22</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>6,10</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>When the alien raises too much suspicion, the players lose and the game is restarted.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>If too many failures occur, the game will be restarted.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>After a threshold of suspicion level, the game is restarted.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>


### Menus and other Systems

<table>
<tr>
<td><b>ID: </b>9-23</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>7,8,9</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must present the player with the main menu.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The main menu allows the player to start playing the game or modify settings.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>When the game starts, the start menu will be shown with the options to join game, host game, or enter the options menu.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-24</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>8</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must provide an option to join an existing game.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Games already being hosted need to be joinable by the second player.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>When the join game option is selected, a join game screen is shown/</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-25</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>8</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The player must be able to enter a port and IP to connect to.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>To connect to a hosted game, we need IP and port information.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The join game screen should give an editable field to enter a port and IP.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-26</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>7</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system should provide the ability to host a new game on a local port.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>To play co-op, one of the two players must host a game.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The system must provide the functionality to host a new game.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-27</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>7</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>When hosting a new game, the user should be able to select port to host on.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>To successfully host a local area network game, a port must be used.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>On the host game menu, port is given as a hosting option.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-28</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>7,8</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must provide a lobby before the game begins.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Because both players have to connect, the lobby is used to ensure the players are both connected before starting the game.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>After hosting or joining a game, the player is put in the lobby.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-29</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>7,8</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must provide a list of available levels in the lobby.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>While in the lobby, the players need to be able to select the level they want to play.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The lobby must show a list of selectable levels.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-30</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>9</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The system must be able to determine the maximum set of available levels from the two players.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The co-op pair should be able to play any level that either of the players have unlocked, so that progress is not lost.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The levels displayed as available should be the union of the sets of levels available to each player.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-31</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>9</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The first level must be unlocked by default.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The games first level must be playable by all players, regardless of game progress.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The first level is always available on the level select screen.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>5</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-32</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>13,14</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The options screen must provide graphical and game options to the user.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Some players may want to modify the graphics levels to make the game run more smoothly.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The options menu will give graphical options.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>3</td>
<td><b>Priority: </b>Medium</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-33</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>11,12</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The player must be able to toggle the pause menu.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>If the players need to stop the game at any time, they should be able to pause it.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>If the player presses the pause button, the pause screen will appear and gameplay will halt.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>5</td>
<td><b>Priority: </b>Low</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-34</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>9</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The game must begin once each player has selected their role.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Once roles have been confirmed, the players want to start the game.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>When both players have locked in their roles, the game begins.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-35</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>9</td>
<td colspan=2><b>Originator:</b> Nikolai Savas</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>Players must be able to select their role.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The game has two roles: human and alien. To be played, both roles must be filled.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2></td>
</tr>
<tr>
<td><b>Satisfaction: </b></td>
<td><b>Dissatisfaction: </b></td>
<td><b>Priority: </b></td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-36</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>9, 10, 11</td>
<td colspan=2><b>Originator:</b> Cole Huot</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>Players must select a level and choose their roles in the lobby screen, after both players have connected.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>The available levels depend on how many levels the players have unlocked. Players can agree upon a role and level before starting the game.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>Players are presented with a level and role select screen after joining the same lobby.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-37</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>8, 11</td>
<td colspan=2><b>Originator:</b> Cole Huot</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>The game shall contain at least 3 levels, the last one being an ending level.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Each level taking 5 minutes to complete would give the game its required play time. A final level is necessary for the game to be won.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>Three levels can be played, and finishing the last level completes the game.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-38</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>3,5,8</td>
<td colspan=2><b>Originator:</b> Cole Huot</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>Each level must contain one or more puzzles which require action from both players.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>For the game play to be interesting, both players must be challenged.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>At least one puzzle on each level exists which challenges both players.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>4</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

<table>
<tr>
<td><b>ID: </b>9-39</td>
<td colspan=2><b>Type:</b> Functional</td>
</tr>
<tr>
<td><b>PUC: </b>6,10</td>
<td colspan=2><b>Originator:</b> Joseph Manalo</td>
</tr>
<tr>
<td><b>Description</b></td>
<td colspan=2>When a guard is done investigating, it returns to patrolling.</td>
</tr>
<tr>
<td><b>Rationale</b></td>
<td colspan=2>Guards should only be temporarily distracted.</td>
</tr>
<tr>
<td><b>Fit Criterion</b></td>
<td colspan=2>The guard resumes patrolling if no further destinations are set.</td>
</tr>
<tr>
<td><b>Satisfaction: </b>3</td>
<td><b>Dissatisfaction: </b>4</td>
<td><b>Priority: </b>High</td>
</tr>
<tr>
<td><b>Conflicts:</b> N/A</td>
<td colspan=2><b>Supporting Material:</b> N/A</td>
</tr>
</table>

## Look and Feel Requirements

### Appearance Requirements

<table>
  <tr>
    <td><b>ID:</b> 10-1</td>
    <td colspan="2"><b>Type:</b> Non-functional (Look and Feel - Appearance)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 4, 5 </td>
    <td colspan="2"><b>Originator:</b> Joseph Manalo (October 16, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">UI icons for the alien player should be clear and distinct.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2"> The alien player needs to be able to easily identify<br>which UI icons are important for the situation.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Icons will each have a unique colour.</li>
        <li>Icons will each have a unique symbol.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 4</td>
    <td><b>Dissatisfaction:</b> 4</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>ID: 10-2</b></td>
    <td colspan="2"><b>Type:</b> Non-functional (Look and Feel - Appearance)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 19</td>
    <td colspan="2">Originator: Joseph Manalo (October 16, 2017)</td>
  </tr>
  <tr>
    <td><b>Description:</b> </td>
    <td colspan="2">The human model should be easily differentiable from<br>alien guards.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2"> The alien player should be able to quickly identify the<br>human player.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The guards and human player use different colour<br>schemes.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 3</td>
    <td><b>Dissatisfaction:</b> 4</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>ID: 10-3</b></td>
    <td colspan="2"><b>Type:</b> Non-functional (Look and Feel - Appearance)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 3,4</td>
    <td colspan="2"><b>Originator:</b> Joseph Manalo (October 16, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">Level objects should be clearly marked for both players.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The players should be able to identify the level objectives<br>with confidence.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>A special icon is used to mark the level objective.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 3</td>
    <td><b>Dissatisfaction:</b> 3</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

### Style Requirements

<table>
  <tr>
    <td><b>ID:</b> 10-4</td>
    <td colspan="2"><b>Type:</b> Non-functional (Look and Feel - Appearance)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 13</td>
    <td colspan="2"><b>Originator:</b> Joseph Manalo (October 16, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The game should have a bright visual style.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The game visuals should reflect the comedic and<br>light-hearted story of the game.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Bright colours are used for map and model textures.</li>
        <li>Animations are fluid and exaggerated.</li>
        <li>Polygon counts for models can be easily seen.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 3</td>
    <td><b>Dissatisfaction:</b> 2</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

### Requisite Assets 

#### Audio

| Asset Type | Number Required | Rationale |
|:----------:|:---------------:|-----------|
| Background music | 6 | We have five levels with unique look and feel, plus our menu/pause screen, therefore we require at least five distinct pieces of background audio for the levels and one for the menu. |
| Sound effects | 11+ | One required for walking characters, one for getting caught by guards, one for unlocking doors, one for hacking nodes, at least five for the puzzles, and two for menu selection.

#### Visual (Models, Sprites, Menu icons, etc.)

| Asset Type | Number Required | Rationale |
|:----------:|:---------------:|-----------|
| Character Models | 2+ | A human model for cut-scenes, at least one alien guard model. |
| Object Models | 11+ | Fuel cell pick-up, telephone, radio, button, chair, other miscellaneous props for setting the scenes, 5+ hair models for the alien guards.
| Scenery Models | 10+ | Doors, bookshelves, escape pod, the alien console, 4+ variations of walls, floors, 
| General Textures | 23+ | One texture is required for each listed model. |
| Map Icons | 9+ | One icon is required for the main human character, one for the guards, at least five for puzzles, one for doors and one for nodes.|


## Usability and Humanity Requirements

### Ease of Use Requirements

<table>
  <tr>
    <td><b>ID:</b> 11-1</td>
    <td colspan="2"><b>Type: Non-functional</b> (Usability and Humanity - Ease of Use)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 1,2,3</td>
    <td colspan="2">Originator: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The game should be easy to control without any prior experience.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">Users should be able to easily interact with the game so that they may focus on the puzzles and story. </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The average user should find the controls easy to learn, as measured in the user survey.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 4</td>
    <td><b>Dissatisfaction:</b> 4</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

### Personalization Requirements

<table>
  <tr>
    <td><b>ID:</b> 11-2</td>
    <td colspan="2"><b>Type:</b> Non-functional (Usability and Humanity - Personalization)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 14</td>
    <td colspan="2"><b>Originator:</b> Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b> </td>
    <td colspan="2">The game should allow the user to change the sound effects volume.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">Users should be able to comfortably listen to sound effects. </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Within the game settings menu, the user should be able to adjust a volume slider for sound effects.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Medium</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 2</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>ID:</b> 11-3</td>
    <td colspan="2"><b>Type:</b> Non-functional (Usability and Humanity - Personalization)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 14</td>
    <td colspan="2"><b>Originator:</b> Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b> </td>
    <td colspan="2">The game should allow the user to change the background music volume.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">Users should be able to comfortably listen to the background music. </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Within the game settings menu, the user should be able to adjust a volume slider for background music.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Medium</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 2</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>


<table>
  <tr>
    <td><b>ID:</b> 11-4</td>
    <td colspan="2"><b>Type:</b> Non-functional (Usability and Humanity - Personalization)</td>
  </tr>
  <tr>
    <td><b>PUC:</b> 9</td>
    <td colspan="2"><b>Originator:</b> Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b> </td>
    <td colspan="2">The user should be able to choose their desired game role.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">Users should be able to decide which character they play within the game based on their own preferences. </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Before starting a level, the user should be given a menu option between alien and human.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 3</td>
    <td><b>Dissatisfaction:</b> 4</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

### Learning Requirements

<table>
  <tr>
    <td><b>ID:</b> 11-5</td>
    <td colspan="2">Type: Non-functional (Usability and Humanity - Learning)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2">Originator: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b> </td>
    <td colspan="2">Players of all skill levels should be able to learn how to play the game.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The game is intended to be played by both casual and hardcore players. </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The average user should find that the time it took them to learn the game objectives and controls was acceptable, as measured in the user survey.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 3</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2">Supporting Material: N/A</td>
  </tr>
</table>

### Understandability and Politeness Requirements

<table>
  <tr>
    <td><b>ID</b>: 11-6</td>
    <td colspan="2"><b>Type</b>: Non-functional (Usability and Humanity - Understandability and Politeness)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2"><b>Originator</b>: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">Players of all skill levels should be understand the objectives and complete the game.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The game is intended to be played by both casual and hardcore players. </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The average user should be able to complete the game.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Medium</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 3</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>


### Accessibility Requirements
There are no accessibility requirements.

## Performance Requirements

### Speed and Latency Requirements

<table>
  <tr>
    <td><b>ID</b>: 12-1</td>
    <td colspan="2"><b>Type</b>: Non-functional (Performance - Speed and Latency)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: 1-8 </td> 
    <td colspan="2"><b>Originator</b>: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">There should be no noticeable delay between user input and gameplay response.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The game should be responsive to play to avoid user frustration.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The average user should not experience any noticeable input lag, as measured in the user survey.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 4</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>ID</b>: 12-2</td>
    <td colspan="2"><b>Type</b>: Non-functional (Performance - Speed and Latency)</td>
  </tr>
  <tr>
    <td><b>PUC</b>:  N/A </td>
    <td colspan="2"><b>Originator</b>: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">There should be no noticeable desync between two online players.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The players should both see the game game state in order to properly coordinate with each other.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Assuming there is a stable connection the average user should not experience any noticeable network lag or lack of synchronization, as measured in the user survey.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 3</td>
    <td><b>Dissatisfaction:</b> 5</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>ID</b>: 12-3</td>
    <td colspan="2"><b>Type</b>: Non-functional (Performance - Speed and Latency)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: 11 </td>
    <td colspan="2"><b>Originator</b>: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The system should be able to load the levels within 20 seconds.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">If the user must wait too long for the level to load, then immersion can be broken.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The average user should find level loading times to be acceptable, as measured in the user survey.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Medium</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 3</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>


### Precision or Accuracy Requirements
There are no precision or accuracy requirements.

### Reliability and Availability Requirements
There are no reliability and availability requirements.

### Robustness or Fault Tolerance Requirements
There are no robustness or fault tolerance requirements.

### Capacity Requirements
<table>
  <tr>
    <td><b>ID</b>: 12-5</td>
    <td colspan="2"><b>Type</b>: Non-functional (Performance - Capacity)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: 7,8</td>
    <td colspan="2"><b>Originator</b>: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The system should support a LAN connection between two players.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The game requires two players in order to be properly played.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Users are given the option to join or host a game. </li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 5</td>
    <td><b>Dissatisfaction:</b> 5</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

### Scalability and Extensibility Requirements
<table>
  <tr>
    <td><b>ID</b>: 12-6</td>
    <td colspan="2"><b>Type</b>: Non-functional (Performance - Scalability and Extensibility)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2"><b>Originator</b>: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The system should support additional levels and puzzles after release.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">It may be possible that bonus content will be added.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The system is open to include bonus levels. </li>
          <li>The menu system will scale to accomodate the selection of bonus levels.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Low</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 2</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>


### Longevity Requirements
There are no longetivity requirements.


## Operational and Environmental Requirements

### Release Requirements

<table>
  <tr>
    <td><b>ID</b>: 12-7</td>
    <td colspan="2"><b>Type</b>: Non-functional (Operational and Environmental - Release)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2"><b>Originator</b>: Joseph Manalo (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The game will be released to a private set of stakeholders .</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The game is created for the purpose of demonstrating the developers' skill sets with a fifteen minute presentation.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The game can be played for a minimum of 15 minutes </li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 5</td>
    <td><b>Dissatisfaction:</b> 5</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>


### Expected Physical Environment

<table>
  <tr>
    <td><b>ID</b>: 12-7</td>
    <td colspan="2"><b>Type</b>: Non-functional (Operational and Environmental - Release)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2"><b>Originator</b>: Vicky Bilbily (February 11, 2018)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The two players must be in a setting where they are able to communicate with each other. Either they should be within physical vicinity of each other, or have access to a video- or voice-calling service through which they can communicate.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">The challenges in the game are intended to be solved through teamwork, which is enabled by communication.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Players are able to exchange information and solve challenges.</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> High</td>
    <td><b>Satisfaction:</b> 4</td>
    <td><b>Dissatisfaction:</b> 4</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

## Maintainability and Support Requirements

### Maintenance Requirements
There are no maintanence requirements.

### Supportability Requirements
There are no supportability requirements.

### Adaptability Requirements
There are no adaptability requirements.

## Security Requirements
<table>
  <tr>
    <td><b>ID</b>: 13-1</td>
    <td colspan="2"><b>Type</b>: Non-functional (Security) </td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2"><b>Originator</b>: Cole Huot (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The product shall not compromise the users device security in any way.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">Games should not cause any security issues for their users.  </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The game does not cause any security issues for the users</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Medium</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 4</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>


## Cultural Requirements
<table>
  <tr>
    <td><b>ID</b>: 14-1</td>
    <td colspan="2"><b>Type</b>: Non-functional (Cultural) </td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2"><b>Originator</b>: Cole Huot (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The product shall not be offensive to any religious or ethnic group.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">Prevent any controversy from surrounding the game. </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The product is not intentionally offensive to any religious or ethnic group</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Medium</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 3</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

## Legal Requirements

### Compliance Requirements

<table>
  <tr>
    <td><b>ID</b>: 15-1</td>
    <td colspan="2"><b>Type</b>: Non-functional (Legal - Compliance) </td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2"><b>Originator</b>: Cole Huot (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The product shall comply with the Unity license terms and conditions.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2">Must comply with the terms of service to use the software.  </td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>Unity terms and conditions are followed</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Medium</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 3</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>

### Standards Requirements
<table>
  <tr>
    <td><b>ID</b>: 15-2</td>
    <td colspan="2"><b>Type</b>: Non-functional (Legal - Standards)</td>
  </tr>
  <tr>
    <td><b>PUC</b>: N/A</td>
    <td colspan="2"><b>Originator</b>: Cole Huot (October 17, 2017)</td>
  </tr>
  <tr>
    <td><b>Description</b></td>
    <td colspan="2">The product shall comply with standards constrained by the course instructor and teaching assistant.</td>
  </tr>
  <tr>
    <td><b>Rationale</b></td>
    <td colspan="2"> Must meet the expected standards of the course.</td>
  </tr>
  <tr>
    <td><b>Fit Criterion</b></td>
    <td colspan="2"> 
      <ul>
        <li>The game meets the standards set by the course instructor and teaching assistant</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td><b>Priority:</b> Medium</td>
    <td><b>Satisfaction:</b> 2</td>
    <td><b>Dissatisfaction:</b> 3</td>
  </tr>
  <tr>
    <td><b>Conflicts:</b> N/A</td>
    <td colspan="2"><b>Supporting Material:</b> N/A</td>
  </tr>
</table>


## Project Schedule


| Deliverable  | Due Date |
| -------- | -------- |
| High Concept Document Rev 0| September 26/17 |
| Sales Pitch Demo | October 17/17 |
| Game Requirements Rev 0| October 17/17 |
| Verification and Validation Rev 0 | November 6/17 |
| Art Assets | November 16/17 |
| Design Doc Rev 0 | December 4/17 |
| Implementation Rev 0 | December 19/17 |
|  |  |
| Revision 1 Plan | January 26/18 |
| Documents (High Concept, Requirements, Design) Revision 1 | February 11/18 |
| Verification and Validation Rev 1| March 4/18 |
| Implementation Rev 1 | March 25/18 |
| Final Demo | TBD |

See the [Revision 1 Plan](https://github.com/taurheim/Fungi/wiki/Revision-1-Plan) for a more detailed schedule for the remaining (2018) portion of the project.

## Risks
- Project cannot be completed on schedule
- Networking challenges make it difficult to keep a consistent state for both players
- More assets are required than can be created or found
- Users do not find the gameplay to be fun
- Challenging to design enough game-play and puzzles for both players to enjoy simultaneously
- Run out of time to learn how to created polished visuals in Unity
- The game has many bugs and is difficult to play


## Costs
- There is no monetary cost to the project, as it is being developed using Unity Personal for students
- All assets will either be created for the project or obtained from free-to-use sources
- The project has significant time cost, with five team members contributing to the project over a period of eight months


## User Documentation and Training

### User Documentation Requirements
System requirements and game controls must be documented and available to the user.

### Training Requirements
Users with some experience playing video games should need little training. The game controls should be explained in an introductory or tutorial level to help familiarize the player.

## Waiting Room
- Collectible items which can are hidden throughout the levels
- Unlock achievements for performing certain feats
- In-game voice chat
- Support for other platforms (Mobile, Console)
- Other game modes (Asymmetric player vs player)
- Alien player has access to multiple terminals with different functionalities, and is able to switch into first-person mode to move between these terminals, as well as to interact with the "control room" and NPCs within it.


## Ideas for Solutions
- Use free low poly models from the unity asset store to save development time

## Appendix
### User Survey
A number of users shall play the game to completion and be asked the following questions:

| Question No. | Question | Options | 
|:---:|----------|----------|
|1|Were the controls easy to learn?|Yes / No|
|2|How difficult was it to learn the game objectives?|Too Difficult / Acceptable / Too Easy|
|3|Did you notice any lag between the controls you pressed and what was displayed?|Yes / No|
|4|Did you notice any network lag or lack of synchronization between you and your partner?|Yes / No|
|5|How did you find the level loading times?|Too long / Acceptable|
