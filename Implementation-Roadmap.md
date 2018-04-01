# Implementation Roadmap

An overview of the scripts in the project. Component/behaviour scripts are categorized by which assets to which they are primarily attached.

- Players
- Nodes
- NPCs
- Objects and Environment
- Networking

## Player Scripts

### Alien.cs
Responsible for Alien player movement. Required to keep track of the Alien's current node location, read the player's input, and move them along to the next node in the direction indicated if possible.

### HumanPlayer.cs 
Responsible for Human player capabilities, besides the movement that is already handled by Unity's FirstPersonController. This includes picking up objects, keeping track of pickups, and ensuring the player stays within bounds of the level.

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

### ButtonPress.cs (& ButtonAnimation.cs)

### DoorLogic.cs (& DoorAnimation)

### SymbolMatchDoorPuzzle.cs

### Float.cs

### OnHoverHighlight.cs

### Phone.cs

### PhoneNode.cs

### RadioNode.cs

## Networking

### CustomNetworkingHUD.cs

### CustomNetworkManager.cs

### LevelManager.cs

### NetworkedObject.cs

### NetworkedPlayer.cs

### DemoCustomNetworkManager.ca

### NetworkTestSphere.cs
