# Design Document (Rev 0)

Prepared by: Team Fungi

Vicky Bilbily - 001317465

Niko Savas - 001300247

Christopher Cagna - 001161005

Joseph Manalo - 001304227

Cole Huot - 001313111

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: 17-10-2017

## Co-op Aspects
###  1.1 How do your players play a co-op game?
Players must each play on their own computer. One player chooses to host a game first and another player may then join their game.
### 1.2 Is it couch co-op, LAN, or online?
LAN. Playing online is also possible, but requires more advanced setup by the host as they must setup port forwarding on their router.
### 1.3 How will communication be handled?
Players must use an external service for voice communication. Voice chat may be a feature added in the future, but is not planned at this time.
### 1.4 How do the players choose which role to take on?
The player who hosts the game chooses their role when setting up the game. The player who joins is assigned the other role.
### 1.5 How will view synchronization be handled?
Unity Networking (UNET) provides support for client/server state synchronization, and is used for this game.

## Networking
### 2. How do players join/host a game?

**LAN** 

Host player starts a game and is greeted with the Network Manager HUD. They select LAN Host(H). The other player starts a game and is also greeted with the Network Manager HUD. They leave the address box set to “localhost” and select LAN Client(C).

**Online**

Before being able to host, a player must set up their router for port forwarding on port 7777. Host player starts a game and is greeted with the Network Manager HUD. They select LAN Host(H). The other player starts a game and is also greeted with the Network Manager HUD. In the address box they enter the server address, which will be the external ip address of the host.
 
## Cameras

### 3.1 How does the camera system work? Are there multiple cameras?
There are two cameras. Each player has a single camera, and only sees from their camera. This is a key part of the game because players must communicate due to their inability to see what the other player is seeing. 
### 3.2 Is it perspective or orthogonal?

**Human Player:**

The human player camera is a perspective view.

**Alien Player:**

The alien player camera is technically a combination of cameras. Mainly they see the game world with an orthogonal view. This is because they have a top-down, map like view of the world allowing them to direct the human player around the world. For decorative purposes, this is combined with a perspective view of a 3D-modelled alien-console frame. This combination of views is achieved by using assigning a fixed perspective camera to the alien-player that looks at a render texture, the target camera of which is an orthogonal view.

### 3.3  First-person or third?

**Human Player:**

The human player camera is first person. This puts them directly in the world and makes them rely on the alien player to direct them.

**Alien Player:**

The alien player camera is first person. It is designed to feel as if they are sitting at a desk looking at some kind of monitor.

### 3.4 Does the camera follow the player? Can the player control the camera? If so, how?

**Human Player:**

The camera is attached to the player. The player can move forward, backward, left, right by pressing w, s, a, d. This directly moves the player in the respective direction. The player can also hold shift to run, and press spacebar to jump. The player can move their mouse in any direction, and that movement will map to the x and y axis rotation of the camera.

**Alien Player:**

The cameras are stationary.

### 3.5 How does it do that (algorithm)?

**Human Player:**

The First Person Character Controller from Unity Standard Assets is used. A “Walk Speed” and “Run Speed” are set, which control how fast the player camera moves when the player is walking or running. “Jump Speed” controls how far the player can jump. Mouse x and y sensitivity can also be set to control how fast the player can look around. “Minimum X” and “Maximum X” control how far up or down the player can look, and will likely always be set as -90 and 90. There are no limits on looking around in the y axis.
 
## Level Design

### 4.1 What do your levels look like?
<img src="https://github.com/taurheim/Fungi/blob/master/Other/Basic.PNG" width="300">

Levels are designed to look like the interior of an alien spaceship. Different levels have different themes depending on which part of the ship they are in. For example, the first level begins at the location where humans are being harvested for their hair, and so we see humans in lines waiting to be harvested in an industrial setting. Level two leads the player to a hidden escape pod in a relatively less traveled area of the ship, and so the lights are dimmer and there are less guards. In level three the player must pass through an area heavily trafficked by aliens, and so it is much brighter with more going on in the level. 


Level 1:

<img src="https://github.com/taurheim/Fungi/blob/master/Other/level%201.PNG" width="300">


This level works as a tutorial for basic movement and usable doors. The red circle is a Button-Door, and the green circle is a Hackable door. Players must pass through both doors and and reach the room to the far left. Descriptions of these challenges are in 4.2.

Level 2:

<img src="https://github.com/taurheim/Fungi/blob/master/Other/level2.PNG" width="300">

This level starts with a simple button door, Guard(Patrol), and a Puzzle door. Players must communicate to avoid the patroling guard, and pass through the puzzle door.
Descriptions of these challenges are in 4.2.

Level 3:

<img src="https://github.com/taurheim/Fungi/blob/master/Other/level3.PNG" width="300">

This level includes Guard(Exploitable), Guard(patrol), a phone and a radio. The player must avoid contact with guards while attempting to reach the circular room. Descriptions of these challenges are in 4.2.

[Map Images](https://github.com/taurheim/Fungi/blob/master/Other)


### 4.2 What are the puzzles/obstacles/enemies in each? For each puzzle, how is a player expected to solve it?

### Enemies:

**Guard:** All enemy units are within the class of alien guard. These enemies share basic humanoid traits aside from their alien variations (eye size, head shape, etc.) Guards have basic conal sight with a set range in the direction the the guard is facing. Upon sight of the human player, the guard will be alerted and begin pursuit, traversing towards the human player. If the human player collides with the alien, the human player will enter the “caught state”, and the alien will return to its last location before the pursuit was initiated (player will follow, details in section 9: failure). If the player manages to evade the guard, the guard will return to its last location before the pursuit was initiated. Guards may be alerted (distracted) by other occurrences such as sound, lighting, curiosity and interests. Each guard has personalised traits which may be useful to the players.
[Link to Guard](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Resources/Guard.prefab)

**Guard(stationary):** This enemy will remain stationary unless alerted.

**Guard(Patrol):** This enemy will path to predetermined location nodes indefinitely, unless altered.
**Guard(exploitable):** This enemy is not affected by basic distractions, but hold unique traits which may be exploited by the players.
 
### Obstacles:
Here obstacles will refer to challenges which involve physical coordination (speed, accuracy, timing), time (beat the clock), Conflict (stealth) and exploration. 

**Human Player Navigation:** This is a class of obstacles involving successful human player navigation through the world.  This is commonly used in conjunction with other challenges.

**Physical Coordination Guard Avoidance:** Obstacles of this class require the human player to avoid being detected by guards via basic movement, hiding (stealth), and timing. If detected, the player must attempt to evade the pursuing guard.

**Timed Challenges:** These challenges force the players to complete physical coordination tasks within the allotted time in order to proceed.
 
**Exploration:** These challenges encourage the players to venture to dangerous locations, otherwise unnecessary to the basic completion of the level to acquire special items. This items may sometimes provide functional attributes as well as non-functional attributes. 

**Alien Conversation:** These challenges are for the alien-player only! Pop-ups will appear on the alien’s screen prompting them that a particular event is happening which they must respond to, providing conversational challenges. For example, “Bob the Alien: 'Hey, whatchya working on over there? Didn’t know you were transferred to the tech department'" or “Leila the Alien: 'I’m about to go grab a coffee, do you want anything?'". Between two and four options will be available as responses for the player—some will cause the other aliens to become suspicious of the player, increasing the suspiciousness-level of the alien-player, and others will not. Sometimes intel from clicking on guard nodes and other nodes may help the player respond to these events. These popups will be placed randomly on the map screen, often obstructing important elements, but can be dragged out of the way. They also have timers attached to them. The longer the player takes to respond to the event, the more suspiciousness is added.

### Puzzles:
Here puzzles will refer to the challenges which involve logic (deduction and decoding), pattern recognition (static and dynamic), conflict(strategy/tactics) memory, knowledge, and conceptual reasoning.

**Cooperative Guard Avoidance (CGA):** This is a class of puzzles often used in conjunction with other puzzles. As a cooperative experience, guard avoidance becomes a puzzle as players must now rely on strategy and tactics as a team to overcome. These involve the transfer of information from one player to another. 

**Alien Directed CGA:** This involves situations where the alien player may have access to more pertinent information than the human player. The human player must follow the alien player’s direct instruction in order to avoid a guard and complete the challenge. This information may include: guard movement patterns and level layout. Most common use of this puzzle is determining when it is safe for a player to proceed, or which direction the player should proceed. 

**Human Directed CGA:** This involves situations where the human player may have access to more pertinent information than the alien player. This involves 3D elements only seen within the humans view such as physical topography, items within the space, and visible cues. These challenges generally involve the human player instructing the alien player what to hack, and what not to hack, in order to proceed.

**Button-Door:** The human player must discover and interact with the button which opens and closes the door in order to proceed through the level. This must be done by the human player 
[Link to Button-Door](https://github.com/taurheim/Fungi/tree/master/Follicle%20Abduction/Assets/Materials)

**Hackable-door:** The Alien player must discover the ability to interact and “Hack” the hackable-door nodes which appear on the aliens GUI. Hacking a door will invert its opened or closed state. Hacking can only be done by the alien player
[Link to Hackable Door](https://github.com/taurheim/Fungi/tree/master/Follicle%20Abduction/Assets/Materials)

**Puzzle-door:** A door which can not be opened by the human or the alien individually. Players must work together in order to open this door. The door presents the human player with 4 buttons attached to four odd symbols. The alien is also supplied with 4 symbols. Players must verbally communicate a description of their symbols and select the correct button by determining which button one of the four they have in common. If the button correlated to the correct symbol is interacted with, the door will open. Otherwise, an alarm will sound alerting the guards in the level. 
[Link to Puzzle Door](https://github.com/taurheim/Fungi/tree/master/Follicle%20Abduction/Assets/Materials)

**Dark Spots:** These challenges involve the human player exploring, discovering and enabling a camera to remove a “dark spot” from the alien players map (further information about dark spots located in “6.3 can the player see the map the entire time?”). Cameras are enabled by the human player by interacting with the discovered camera buttons.

**Audible Distraction:** Players must discover the existence and location of an audible distraction (Currently implemented as a telephone). Upon hacking the telephone, the phone will ring, alerting nearby guards and moving them to the location of the phone. The human player must now use this distraction to navigate past the now distracted guards and proceed with the level. 
[Link to Phone](https://github.com/taurheim/Fungi/tree/master/Follicle%20Abduction/Assets/Materials)

**Guard isolation:** This challenge involves isolating/trapping a guard, and is usually done by locking the guard in a room. This can done by either the alien or human player. Players have the ability to close and lock some doors, therefore isolating the threat and proceeding with the level.

**Exploitable Guard Distraction:** These are specific challenges related to a particular guard(exploitable). The alien player must first select the guard, and read about the guards personal information in the “Notes” screen. The alien player must convey this information to the human player. Together the players must discover a way to exploit the guards personal information to distract him.
Radio: The human player encounters a guard which is not easily distracted and is blocking the path. The alien player must select the guard and discover his/her favorite music artist. The human player may then discover a nearby radio, which must be connected to a power source. Once done so, the alien player may hack the radio and select the artist the guard likes to draw his attention, distraction him, and allowing the human player to proceed.
[Link to Radio](https://github.com/taurheim/Fungi/tree/master/Follicle%20Abduction/Assets/Materials)

### 4.3 Are there multiple solutions (puzzles)?
While some puzzles provide some direct options as to how they may be accomplished, other methods may be discovered by the users of the game themselves. These alternate unintended solutions are not considered to be dishonorable exploits, and are instead encouraged.

### 4.4 How does the story progress between levels? What is the goal of each level? Are they all the same or different?
The levels ultimately lead to the player collecting enough fuel cells for their escape pod to work. In level one the goal is to escape being harvested. In level two the goal is to find the location of the escape pod. Each level afterwards has the goal of finding a fuel cell to power the escape pod. 
 
## Win Conditions

### 5.1 How does a player beat a level? Be specific for each type of level.
 
**Level 1: Reach the teleporter:**

The story involves the Alien helping the human escape the ship through the use of an escape pod. As the game begins, in level 1, the players are attempting to reach the ships teleporter. This teleporter enables the alien to teleport the human player to various parts of the ship (essentially, allows the alien to select which level to play). However, upon reaching the teleporter (completing level 1), the alien discovers the teleportation devices have been reset and must be unlocked sequentially, only granting the player access to the next nearest teleport location as they are discovered. (Level 1 complete… level 2 unlocked.. etc. ). This is not an immediate issue as the escape pod is located near the next teleporter (level 2).

**Level 2: Reach the escape pod:** 

The human and alien work together to reach the escape pod room. however upon entering, it’s  discovered that the escape pod requires fuel cells to operate, and that they must first be acquired from locations on the ship. The human player then takes the teleporter in the pod room(level 2 complete).

**Upper Levels: Acquire fuel cells:**
All further levels will share the same goal of obtaining a fuel cell. The fuel cell will always be located at the end of the level, near the exit (level complete) teleporter. We are taking inspiration from Portal here, implementing isolated levels, where the main objective is to reach the exit door. Upon successful acquisition of the fuel cell and collision with the teleporter, the level is completed, and the alien may now select the next sequential level for the users to attempt. 

### 5.2 Are there multiple solutions (levels)?

Multiple solutions and opportunities for creative play exist within the puzzles and challenges the players will encounter on their way to the fuel cell. Some levels will also allow the players to select one of several routes to reach the fuel cell. However, all levels are officially completed by achieving the task of collecting the fuel cell and entering the teleporter.
 
## Map

### 6.1 Is there a map?
The human player will not have a map. All further commenting will refer to the alien. The alien player does have a map, as the aliens gameplay experience exists within the map.

### 6.2 How does it work? What is shown on the map?

[[https://github.com/taurheim/Fungi/blob/master/Other/map.png]]

The aliens map, or GUI, exists as a real-time isometric top-down cross section of the world (level) the human player currently exists. The <img src="https://github.com/taurheim/Fungi/blob/master/Other/star-icon.png" width="30">
 icon represent the human player, the <img src="https://github.com/taurheim/Fungi/blob/master/Other/alien-icon.png" width="30"> icons represent guards, the blue <img src="https://github.com/taurheim/Fungi/blob/master/Other/phone-icon.png" width="30"> icons represent possible distractions, and the pink <img src="https://github.com/taurheim/Fungi/blob/master/Other/radio-icon.png" width="30"> icons represent elements which require special action.

[[https://github.com/taurheim/Fungi/blob/master/Other/node-data.png]]

All visible icons are selectable by the alien with a single mouse click and activated using a double mouse click. Selecting an icon (Node) will supply the alien player with information about the node, as in the image to the left.

### 6.3 Can the player see the whole thing from the beginning or is it obscured? How do they reveal more of it?
Under normal circumstances the alien player will have access to the entire map and all information within it. However, some levels may have “dark spots” which will obscure parts of the map, and must first be cleared by the human player if visibility of these areas is desired. Information on clearing  “dark spots” can be found within the “4.2 Puzzles Section” under  “Dark Spots”.

### 6.4 How do they look at it?
The alien player is always looking at the map. The human player does not have access to a map.

### 6.5 Does the game pause while they look at it?
No.
 
## Pausing

### 7.1 What does "pausing" the game do? What will the player see when it's paused?

Follicle Abduction tests the players ability to solve puzzles as a team under the pressure of time and threat of detection. We feel the suspense and intensity of these moments could be avoided and greatly diminished if the players were given the ability solve these puzzles while the game was in a paused state. Therefore, we have decided not to implement a pause feature. The “esc” key will bring up a menu from which players can select various options, however this will not pause the games state. (discussed below)
 
## Menus

### 8.1 How many menus are there?
There are three menus, the main menu, the level select menu, and the in game menu.

### 8.2 What do your menus look like? 

**Main Menu**

[[https://github.com/taurheim/Fungi/blob/master/Other/main-menu.png]]

The look and feel of the main menu will be consistent with all other menus. The main menu contains a list of basic options for starting a game, adjusting settings, and quitting.

**Level Selector**

[[https://github.com/taurheim/Fungi/blob/master/Other/level-sketch.png]]

The level selector displays all playable levels in the game. Levels which are not yet unlocked(by completing previous levels) are greyed out. A level name and image are displayed for each level.

**In Game Menu**

[[https://github.com/taurheim/Fungi/blob/master/Other/pause-sketch.png]]

The in game menu does not take up the whole screen space, so the player can still see what is going on in the game. They are provided with a list of buttons, with options to resume game, return to level select, return to main menu, or quit game.
 
### 8.3 Will the game continue playing in the background (ex. GoldenEye 64 watch system), or will it freeze?

The game will continue to run in the background while the “esc” menu is enabled.

### 8.4 What options are available to the player?

**Main Menu:**

Our main menu system currently provide players with a level selector, settings, quit, and start game button. Players may select the level they wish to play from the level selector drop down, and then select their role. Players may also skip the use of the level selector and simply select Start Game to either start a new game, or continue the game. The level selector in the main menu is temporary, and will have its own dedicated menu.

**Level Selector:**

The level select menu, also known as the teleporter menu, will grant players the ability to select which levels to chose. Locked levels will be greyed out and non interactable. There will also be a button to return to main menu. Players are also shown a brief description of each level to inform their choice.

**In Game Menu:**

The in game “esc” menu will provide the players with the options to “Return to level select”, “Resume Game”, “Return to Main Menu”, or “Quit Game”.
 
## Lose Conditions

### 9.1 How does each player fail a level?
The players fail the level if and when a guard collides (catches) the human player. They also fail if the alien player reaches max suspiciousness.

### 9.2 What happens when they do?
Upon failing the level, the players will be shown a short “being taken” sequence where the player follows the guard as the screen fades out. A black screen explaining what happened is then displayed, as well as a possible useful tip if the player has failed several times. This screen provides the players with the “Retry”, “Level Selection” options. We do not believe individual levels to ever be long enough to require checkpoints from which the players may load mid level. 

### 9.3 How do they continue?
Players may restart the level with all initial states by selecting “Retry” or return to level select menu by selecting “Level Selection”. Options require both players to select in order to execute. We are again taking inspiration from portal, where failing the level simply results in the player being reset and returned to the start of the level.
 
## Interaction

### 10. How do players interact with other players/NPCs/objects/enemies? How far away should they be? Do they need to press a specific button or is it automatic once within a given range? What are the specific types of interactions possible and how do they work?

The two players can interact with other NPCs/objects/enemies depending on their role. For the human player, objects can be interacted with by moving close to the object, pointing their reticle on it, and then pressing ‘E’. The interaction effect also varies with object type. For example, radios will be toggled on/off, and doors will be opened/closed. Interaction with other NPCs (guards) will occur through line of sight detection. More details on guard interaction is covered in question 13. For some levels there will be a fuel cell that will need to be collected in order to complete the level. These can be picked up by the human by simply walking over it. Lastly, at the end of each level is a teleporter. This will mark the end of each level and will take the players to the level select screen when the human presses ‘E’ while looking at it and within close proximity. 

Interaction with in game objects for the alien player will be through the UI panels. Interactable objects will have distinct icons on the map which the alien player can simply click on to interact with. As with human interaction, the effects of interacting with objects also depends on its type. For the radio, the alien player will be required to type in a song/artist name (and press ‘Enter’) into the text field that appears upon clicking the radio icon. When guards are clicked, various pieces information will be displayed in the information (bottom right) panel. There are also camera icons that must be clicked on in order to reveal parts of the map.
 
## Level Tracking

### 11.1 How does your level tracking system work?
The game begins with only level 1 being unlocked. As the player progresses through the game, subsequent levels unlock that can be played at any time. Once unlocked, a level stays unlocked unless the entire game save state is reset (can be done through settings). The goal is for each level to present a self-encapsulated challenge that provides replayability. This replayability could be because problems can be solved in different ways, or by the players switching roles. This is similar to how Overcooked deals with levels. While story is told between levels, the story is not integral to the challenges themselves, allowing for players to pick up at any level.

### 11.2 Does it save/load the game state?
The game state cannot be saved - a level is always started from the same initial state. Because each level presents a discrete challenge it is not necessary to be able to save progress mid-level.

### 11.3 Does the game autosave?
Because there is no way to save state during a level, autosave only exists upon completion of a level. When a level is completed, this information is stored in the save state of the user to mark that level as completed so that it can be replayed.
 
## Movement
### 12.1 When dealing with player movement state which keys will be mapped to which movement direction?
By default, human player movement will be mapped to the WASD keys. Holding shift while moving will allow the player to sprint indefinitely. Pressing space will also allow the player to jump. 
### 12.2 Are you using Unity’s standard assets for movement controls?
Yes. Default values are adjusted, however.
### 12.3 Are the controls configurable?
Yes. In the main menu there is a settings button which will allow the player to customize the control mappings.
### 12.4 How fast will the player move?
The human player will have two different movement speeds for regular movement and sprinting. Regular movement will be slow enough to make fine adjustments in player position (for peeking around corners or making sure the player is not visible to guards). The sprinting speed will equal the alien guard chasing speed. This will give players a chance to break line of sight and lose the guard, however making the wrong turn will quickly cause the player to be cornered or run into another guard.
### 12.5 Is there a lead time before movement begins?
No. Since the focus of the player should be more on strategy and puzzle solving, the movement should not hinder the player and cause frustration. Therefore the player will instantly begin moving on input.
### 12.6 Does the movement ramp up or does the player begin at max speed?
There will be a very short acceleration period (less than a second) between input and the player reaching max speed. This will allow the player to make small adjustments to positioning. This acceleration period will be even less when the player sprints from the start.
### 12.7 Can the player move in the air?
The player cannot change direction or strafe while mid-air.
 
## Guards

### 13. What kind of events can catch the guards' attention? What happens when they do?

The human player can catch the attention of the guards by moving within their line of sight. While the exact angle and detection range still needs fine tuning, the detection area will be a cone in front of the guards. The guards will also require a clear line of sight, so small gaps of visibility in the environment can be used by the player to see guard positions. When the player has been seen by the guard, the guard will begin to chase the player at an increased movement speed while the player is still within sight. If sight of the player has been lost, the guard will continue to move to the player’s last known position. If the player is still not found, then the guard will resume moving along its patrol route.
The alien player can catch the guards’ attention in a variety of ways. Certain objects can be utilized to catch the attention of nearby guards if they are used correctly. For example, using the radio to play a guard’s favourite song will cause the guard to break their patrol route and move towards radio until the song is turned off. While distracted, the guard will still detect and chase the human player if they move within sight.
 
## Nodes

The terminology we use for nodes is that a node can be in three states: “Locked”, “Unlocked”, and “Completed”. Nodes that the player cannot yet start to complete are marked as “Locked”, while nodes that are available are marked as “Unlocked”. Once “Unlocked”, the player can click on the node to begin completing it, setting it to the “Completed” state and triggering any functionality that it offers.

### 14.1 What do the different map grid nodes allow the alien player to do?
The functionality of the node depends entirely on the situation it is used in. Generally the event triggered by the completion of a node falls into one of two categories: modifying the game world and providing information. The events in the first category can include events such as opening a door, triggering a distraction, or otherwise modifying the human player’s game. The events in the second category would be information that could be used to aid in the completion of the level, for example turning on a camera to give the alien a view of a room, or showing a combination for a lock. By completing nodes at the right times, the alien player can enhance their ability to aid the human player.

### 14.2 What are all of their possible actions?
The only interactions that the alien player can have with a node is to unlock it. Some nodes are able to be unlocked multiple times while others can only be unlocked once. Nodes that begin the level as locked can be unlocked by completing their parent nodes, giving the alien player more control over their actions.

### 14.3 What happens after a node is unlocked?
As mentioned above, once a node is unlocked it can be completed. Once a node has been completed, all children nodes are marked as unlocked. There is no limit to the number of children nodes that a node can have, but a node can only have one parent node.

## Alien Suspiciousness
### 15.1 How does the suspicion system work for the alien player?
Each level has some number of pre-programmed event pop-ups, which appear on the alien’s screen prompting them that a particular event is happening that must be responded to, as described in section 4.2 under Obstacles: Alien Conversation. These pop-ups are displayed at random times and in random locations, although the total number of pop-ups can be adjusted per level.

Both failing to select a correct response and taking too long to respond add to the alien-player's suspiciousness level. Picking the wrong response adds 10 suspiciousness points, and every 5 seconds of time passed without responding to an event adds another 5 suspiciousness points. After 20 seconds the pop-up times out and disappears, also adding 10 suspiciousness points. These are the only events that add to the alien-player's suspiciousness.

### 15.2 What levels of suspicion trigger what results?
The only result triggered by a suspicion-level is a loss of the game, when it reaches the defined maximum value. Currently it will be set to 100, although this may change after play-testing. Similar to Octodad, the player gets caught when they have performed too many suspicious actions, and both players must restart the level.

## Guard Types

### 16.1 What are your different guard types (including sprites/models)? How do they work?

All guards will have basic line of sight detection, however only some guards will be vulnerable to being distracted. The alien player can select a guard to see if they have any vulnerabilities. While vulnerabilities will not be too obviously stated, information such as the guard’s favourite song is an indicator of a vulnerability. All guards will have the same base model, but may have different hairstyles. These hairstyles have no relation to guard behaviour and is simply for the human to differentiate between guards. 

### 16.2 Do they follow predictable patterns? AI? Some combination?
While some guards may simply be stationary, most guards will follow a unique patrol route. These routes can be observed by the players to determine their patterns. These patrol routes can only be temporarily disturbed through player detection or alien distractions (such as phone or radio). The guards will always resume patrolling when the distractions end. Guard behaviour has no random element and is therefore completely predictable once their patterns are learned through observation.

### 16.3 How do they react to players?
Upon detection, the guards will begin to chase the human player until sight of the player is lost. This is covered in more detail in the answer to Q13. The alien player cannot be detected by the guards. 
 
## Pathfinding and AI
### 17. What algorithms are you using for pathfinding? AI? etc. If you're using your own algorithms, explain them. If you're using existing algorithms, name them and provide a source.
The game uses the navigation and pathfinding provided by the Unity engine. This involves having the engine automatically creating a NavMesh of the maps. This is the area that the guards can navigate through. Each guard is then assigned a NavMesh agent object which is responsible for navigating to a set destination in the NavMesh. Guard patrolling is then achieved by simply cycling through pre-set destination points. When chasing the player, the destination points are set to the player position while they are in sight. Again, this is all done through built in navigation system in Unity. 
 
## Soft-Locking

### 18.1 Can the player soft-lock the game and be forced to restart? How?
The game should not have any situations that force the player to be soft-locked. Failure to perform an action that is time sensitive will always either result in the player being caught or allow for the action to be performed again at some point.

### 18.2 Can you guarantee this won’t happen? How?
The game’s challenges will all be designed with preventing soft-locking in mind, although it is impossible to completely prevent. Situations such as wall glitches or mixing many states can often result in the player being in a state where they are unable to progress. Should this happen, the only recourse would be to restart the game using the pause menu. The design of all of the levels will attempt to reduce the chance that the player will end up in a non-progressable state.

## Settings

### 19.1 When changing game settings, will the changes apply immediately or will they require the game to be restarted?
Game settings will be applied immediately. However, as seen in the sketch of the in-game menu in the Menus section, settings are not available to the players while they are in the level, but only from the main menu.

### 19.2 Are the changes persistent? How?
Yes, settings will be persistent. This will be implemented using Unity's PlayerPrefs class.

### 19.3 What settings can be changed?

Players will have the option to change the volume or toggle on/off both the background music and the sound effects, separately. They will also be given the option to re-map keys for playing in first-person mode as the human player. Specifically, default movement controls, WASD, and E for interaction, will be available for re-mapping. This may be desirable to left-handed players, for example.
