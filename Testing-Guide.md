# Verification & Validation (Rev 0)

Prepared by: Team Fungi

Vicky Bilbily - 001317465

Niko Savas - 001300247

Christopher Cagna - 001161005

Joseph Manalo - 001304227

Cole Huot - 001313111

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: 06-11-2017

## Testing Guide


### Running the Unit and System Tests

In order to run the following unit tests, one should first clone the Follicle Abduction repository and open the project in Unity. Once the project is open, open the *Test Runner* window by navigating to *Windows>Test Runner* in the top menu bar. Tests are divided into PlayMode (System Tests) and EditMode (Unit Tests) categories, both of which can be viewed by selecting the corresponding tab. Finally, tests can be run by either double-clicking the specific test, or selecting *Run All*. 


## System Test Descriptions

### Alien Tests

#### Map Renders Synchronized Player Motion
Requirements: 9-4, 9-15, 9-16
- Human moves around level via keyboard input
- Alien's view displays icon representing 2D location of player
- Location of Human object should always be the same as the Human's icon object
- Only icons should be rendered for Alien

#### Map Renders Synchronized Enemy Motion
Requirements: 9-4, 9-15
- Guard moves around level automatically
- Alien's view displays icon representing 2D location of guard
- Location of Guard object should always be the same as the Guard's icon object
- Only icons should be rendered for Alien


#### Unlocking Node Displays New Map Icons
Requirements: 9-17, 9-19
- Game state begins with an unlocked, but not completed Camera Node
- Alien completes Camera Node using appropriate input
- Map Objects associated with Node are made visible to Alien

#### Being Too Suspicious Restarts Level
Requirements: 9-20, 9-21, 9-22.
- Alien receives "co-worker nearby" warning on console
- While console remains on screen, Alien repeatedly performs suspicious actions
- Alien reaches max level of suspiciousness
- Level is reset for both Human and Alien players

### Human Tests



#### Reaching End-Point Wins Level - Static
Requirements: 9-5
- Human is placed in a static location
- "Win Area" is placed in a static location
- The system tests win conditions for both equal and non-equal locations of the two entities.

#### Reaching End-Point Wins Level - Dynamic
Requirements: 9-5
- Human is placed in a static location
- "Win Area" is found in scene
- The system tests win conditions for both equal and non-equal locations of the two entities

#### Reaching End-Point Wins Level Message
Requirements: 9-5
- The system tests for a successful win condition
- Upon successful win condition, the "Congratulations" message is printed to the players.

#### Player Moves Character With a First-Person Style Interaction.
Requirements: 9-8
- Human is set at the origin
- Virtual input is used to simulate keypress input
- Change in location is tested for both horizontal and vertical axis.
- position displacement should only occur within tested axis

#### Player Interacts With Objects To Complete Puzzle
Requirements: 9-10, 9-11
- Human is set at the origin
- Human walks up to available buttons beside door
- Human hits key, pressing incorrect button, door does not open
- Human hits key, pressing correct button, door opens
- More information appears to Alien as door opens


### Enemy Tests


#### Being Caught By Guard Restarts Level
Requirements: 9-13
- Enemy guard is in pursuit of stationary human player
- Once within range, the guard captures the player
- The player is sent back to level start once captured

#### Guards Check for Human Within Detection Cone
Requirements: 9-14
- Enemy guard constantly checks for detection targets in front of it
- Human player is placed directly in front o guard
- Human player is detected by the guard

#### Human Can Move Behind Guard Without Being Detected
Requirements: 9-14
- Enemy guard constantly checks for detection targets in front of it
- Human player is placed directly behind the guard
- Human player is not detected by the guard

#### Enemy Guard Resumes Patrolling After Investiging
Requirements: 9-12, 9-36
- Guard is placed on last known location of human player
- Human is placed far from detection cone
- Guard resumes patrolling

#### Enemy Guard Catches Human Within Catch Range
Requirements: 9-13
- Enemy guard is in pursuit of stationary human player
- Once within range, the guard captures the player

### Menu Tests

#### Access Levels in Order
Requirements: 9-6, 9-7, 9-30, 9-31
- Main menu is loaded
- Player can only access the first level

#### Demo Level Will Load
Requirements: 9-6, 9-7
- Main menu is loaded
- Demo Level will load upon being called by the main menu

#### Level 1 Will Load
Requirements: 9-6, 9-7
- Main menu is loaded
- Level 1 will load upon being called by the main menu

#### Level 2 Will Load
Requirements: 9-6, 9-7
- Main menu is loaded
- Level 1 will load upon being called by the main menu

#### Pause Game
Requirements: 9-33
- Pausing the game opens a pause menu and stores the current state of the game
- Game can be resumed from where the player left off

#### Select Player Role
Requirements: 9-2, 9-35
- Main menu is loaded
- Players can select their prefered role, either human or alien

#### Change Game Settings
Requirements: 9-32
- Main menu is loaded
- Player accesses graphics, audio, and video settings
- Player makes changes to the settings

### Networking Tests

#### Set Network Port
Requirements: 9-25, 9-26, 9-27
- The network port is set by the network manager
- Player can host a game

#### Set Network Address
Requirements: 9-25, 9-26
- The network address is set by the network manager
- Player can join a game

#### Get Number of Players
Requirements: 9-1
- Player hosts or joins a game
- The number of connected players can be accessed

#### Network Manager HUD
Requirements: 9-24, 9-25, 9-26, 9-28
- Network manager is created
- A display allows players to host and join games
- Player hosts or joins a game
