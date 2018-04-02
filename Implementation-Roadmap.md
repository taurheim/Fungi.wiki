# Implementation Roadmap

The Unity project is fairly straightforward in its folder structure, since it is relatively flat. The most important aspects of our project to give an overview of are the prefabs and the scripts. 
Following is an overview of the scripts in the project, and an indication of which prefabs they are attached to, if any.

Although many scripts are components of only one prefab, we hope that we have written them to be reusable in case we want to add these behaviours to new features in our game, or to use them in other games.

## Networking

### CustomNetworkManager.cs
We implemented our own network manager because the default unity networking manager is built for a very specific type of game - a multiplayer FPS with a "host" and many "clients" of the same type. Because of our unique requirements of a 2 player asymmetric game, we built our own NetworkManager to extend the existing functionality. For example, instead of spawning identical player objects each time, the CustomNetworkManager knows about what role each player is playing as and will spawn them accordingly. This CustomNetworkManager is implemented to allow for either the human or the alien to be the host.

### NetworkedPlayer.cs
NetworkedPlayer is what allows us to leverage Unity's built in networking. By default, Unity allows ONE object to be controlled by the player, and everything else is controlled by the server. This has a number of drawbacks, notably that if a player wants to control any objects in the world, the player object needs to be the one communicating with the server. As an example, if a player were to press a button that had its own functionality on press:
LocalButton -> Player -> Server -> ServerButton -> LocalButton
The other option would be for the player to notify the server whenever it wanted to do anything, which once again adds unnecessary complexity to the player class (each action requires a new method on the player script). To remedy this, we've developed our own messaging system that routes through the player. NetworkedPlayer acts as a hub for messages going client->server, where they are smartly passed off to the server version of the object to be executed. In this way, we can keep the networked code on each object rather than on the player.

(Note that the original reason for this design is to prevent cheating by manipulating the game world on one client and broadcasting to other clients, as in a game like CS:GO. We however do not need to worry about cheating as the primary fun of our game is in solving challenges together - cheating would render the reward meaningless.)

### NetworkedObject.cs
As explained above, this script allows for a generic interface to network a game object, making it easy to silo code within the object that needs it, as opposed to adding bulky functionality to the player each time.

### LevelManager.cs
A network level manager is needed to encapsulate the action of loading different scenes for both players at the same time, and containing references to all the scenes in the game. It also keeps track of which levels have been completed so far, and thus which are available.

### DemoCustomNetworkManager.ca
This script is used in the demo scene. The demo networking scene is used to debug any networking related issues in a sandbox without needing to run the full game where other bugs may interfere.

### CustomNetworkingHUD.cs
Used in the demo networking scene. This script overrides some of the default networkinghud provided by unity to make it easier to debug in both server and client mode. The demo networking scene is used to debug any networking related issues in a sandbox without needing to run the full game where other bugs may interfere.

### NetworkTestSphere.cs
An simple script used (and attached to a Sphere GameObject) used to test our networking functionality, and help debug when we make any changes.

## Player Scripts

### AlienPlayer.cs
Responsible for Alien player movement. Required to keep track of the Alien's current node location, read the player's input, and move them along to the next node in the direction indicated if possible.

Component of: Alien Player

### HumanPlayer.cs 
Responsible for Human player capabilities, besides the movement that is already handled by Unity's FirstPersonController. This includes picking up objects, keeping track of pickups, and ensuring the player stays within bounds of the level.

Component of: Human Player

## Alien/Console View Scripts

### ConsoleManager.cs
Holds information on the current state of the Alien's console. It provides an interface for selecting nodes, and is primarily needed to display appropriate node data based on which node is selected.

Component of: Console

### Node.cs
Responsible for everything else node related! Each node has one of these scripts, as such or through a child class. It keeps track of the hierarchy between itself and other nodes, draws the lines to represent the hierarchy, provides an interface for unlocking nodes, provides a generic action interface to be overrode by child classes, and more. It's needed to create most of the Alien gameplay.

Component of: Node, Phone, Radio

### MapObject.cs
Icon objects are added to GameObjects on the "Minimap" layer to make them visible to the Alien player camera. This script identifies a GameObject as one that is indeed visible on the map, and toggles the visibility of the Icon depending on the locked/unlocked state of some nodes.

Component of: HumanPlayer, various walls and environmental objects.

## NPC Scripts

### Patrol.cs
Implements patrolling movement, including pathfinding and chasing the player when they are in view. 

Component of: Guard

### NPCWalk.cs
Implements movement and animation for characters along a given path. Used for the non-interactive NPCs in the first level.

Component of: Human NPC filler

## Objects and Environment

### ChangeScene.cs
Changes scene on trigger by calling on LevelManager.

Component of: Teleporter

### ButtonPress.cs
Uses ray-casting to check and respond when the Human clicks on the button. Used to open doors and solve puzzles.

Component of: Button

### DoorLogic.cs
Responsible for opening and closing doors. Ensures that the door is not interrupted when in the middle of opening or closing. Used for puzzles and exploring.

Component of: Simple Button Door

### DoorAnimation.cs
Encapsulated door animation, since the animations are various.

Component of: Simple Button Door.

### SymbolMatchDoorPuzzle.cs
Logic for a specific puzzle that combines doors and buttons.

Component of: Symbol Matching  Door

### Float.cs
Makes an object float up and down. Currently used as a visual indication for pickup objects.

Component of: Fuel Cell

### OnHoverHighlight.cs
Using ray-casting, checks when the object is hovered over by the Human player. On hover, it swaps the shader of the object with one that creates a coloured highlight on the object. Used as a visual indicator for interactive objects.

Component of: Button, Teleporter, Fuel Cell

### PhoneNode.cs
A child of the Node.cs class. The extra functionality allows the Alien player to hack/ring the phone.

Component of: Phone

### RadioNode.cs
A child of the Node.cs class. The extra functionality facilitates a challenge for Alien player, which is inputting the correct song into the radio to play music and distract guards with music they enjoy. This class in particular provides the input field for the Alien so that they are able to make a selection, and handles the logic of playing the song and, if it is correct, distracting the guards.

Component of: Radio

## Menus

### IngameMenu.cs
Toggles visibility of the ingame menu and provides pause, unpause, volume adjust, and return to main menu functionality.

### MenuManager.cs
Handles which menu should be displayed. Interacts with the other menu scripts, acts as a communication hub between them.

### HostScreen.cs, JoinScreen.cs, SettingsScreen.cs, StartScreen.cs
The different menus available before the game begins. Each has their own script to handle their own unique UI.

### LevelSelect.cs, RoleSelect.cs
Scripts to handle some more complicated, networked aspects of the menus before the game begins.

### MainCamera.cs
A component used to animate the camera in the main menu screens. Although the menu GUI stays in place, the camera rotates in place, making it appear as though the stars are moving behind the menu.
