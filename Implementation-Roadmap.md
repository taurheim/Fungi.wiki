# Implementation Roadmap

The Unity project is fairly straightforward in its overall structure. Here follows an overview of the folder and project structure:

(insert some folder structure thing)

An overview of the scripts in the project. Component/behaviour scripts are categorized by which assets to which they are primarily attached.

- Players
- Nodes
- NPCs
- Objects and Environment
- Networking

## Player Scripts

### Alien.cs
Responsible for Alien player movement. Required to keep track of the Alien's current node location, read the player's input, and move them along to the next node in the direction indicated if possible.

Component of:

### HumanPlayer.cs 
Responsible for Human player capabilities, besides the movement that is already handled by Unity's FirstPersonController. This includes picking up objects, keeping track of pickups, and ensuring the player stays within bounds of the level.

Component of:

## Node Scripts

### ConsoleManager.cs
Holds information on the current state of the Alien's console. It provides an interface for selecting nodes, and is primarily needed to display appropriate node data based on which node is selected.

### Node.cs
Responsible for everything else node related! Each node has one of these scripts, as such or through a child class. It keeps track of the hierarchy between itself and other nodes, draws the lines to represent the hierarchy, provides an interface for unlocking nodes, provides a generic action interface to be overrode by child classes, and more. It's needed to create most of the Alien gameplay.

## NPC Scripts

### Patrol.cs
Implements patrolling movement, including pathfinding and chasing the player when they are in view. Used on the Guard prefabs.

### NPCWalk.cs
Implements movement and animation for characters along a given path. Used for the non-interactive NPCs in the first level.

## Objects and Environment

### ChangeScene.cs
Changes scene on trigger. Used by the Teleporter prefab to allow for switching of levels.

### ButtonPress.cs
Uses ray-casting to check and respond when the Human clicks on the button. Used to open doors and solve puzzles.

### DoorLogic.cs
Responsible for opening and closing doors. Ensures that the door is not interrupted when in the middle of opening or closing. Used for puzzles and exploring.

### DoorAnimation.cs
Encapsulated door animation, since it has a few different animations.

### SymbolMatchDoorPuzzle.cs
Logic for a specific puzzle that combines doors and buttons.

### Float.cs
Makes an object float up and down. Currently used as a visual indication for pickup objects.

### OnHoverHighlight.cs
Using ray-casting, checks when the object is hovered over by the Human player. On hover, it swaps the shader of the object with one that creates a coloured highlight on the object. Used as a visual indicator for interactive objects, such as buttons and teleporters.

### PhoneNode.cs
A child of the Node.cs class. The extra functionality allows the Alien player to hack/ring the phone.

### RadioNode.cs
A child of the Node.cs class. The extra functionality facilitates a challenge for Alien player, which is inputting the correct song into the radio to play music and distract guards with music they enjoy. This class in particular provides the input field for the Alien so that they are able to make a selection, and handles the logic of playing the song and, if it is correct, distracting the guards.

## Menus

### IngameMenu.cs
Toggles visibility of the ingame menu and provides pause, unpause, volume adjust, and return to main menu functionality.

## Networking

### CustomNetworkingHUD.cs

### CustomNetworkManager.cs

### LevelManager.cs

### NetworkedObject.cs

### NetworkedPlayer.cs

### DemoCustomNetworkManager.ca

### NetworkTestSphere.cs
