# Manual Network Tests

## PUC 10
### Manual Test 1.1
1. Open two versions of the game client, referred to as A and B
1. Click "Host Game" on A
1. Click "Host Game" on B

**Expected Behaviour:** B displays error that the port is already in use.

## PUC 11
### Manual Test 2.1
1. Open game client
1. Click "Join Game"
**Expected Behaviour:** Client displays error that no game is running on that port.

### Manual Test 2.2
1. Open two versions of the game client, referred to as A and B
1. Click "Host Game" on A
1. Click "Join Game" on B
**Expected Behaviour:** Both A and B go to the lobby screen, where 2 players are shown to be connected

## Functional Requirement 9-1
### Manual Test 3.1
1. Open two versions of the game client, referred to as A and B
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Select "Play as the Alien" on A
1. Select "Play as the Human" on B
1. Click "Start Game" on A
**Expected Behaviour:** Game begins

### Manual Test 3.2
1. Open two versions of the game client, referred to as A and B
1. Click "Host Game" on A
1. Click "Start Game" on A
**Expected Behaviour:** Start game should be unable to be clicked, as two players have not connected

### Manual Test 3.3
1. Open three versions of the game client, referred to as A, B, and C
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Click "Join Game" on C
**Expected Behaviour:** C gets kicked from the lobby and is shown a message that the lobby is full

## Functional Requirement 9-2
### Manual Test 4.1
1. Open two versions of the game client, referred to as A and B
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Select "Play as the Alien" on A
1. Select "Play as the Human" on B
1. Click "Start Game" on A
**Expected Behaviour:** Game beings.

### Manual Test 4.2
1. Open two versions of the game client, referred to as A and B
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Select "Play as the Alien" on A
1. Select "Play as the Alien" on B
1. Click "Start Game" on A
**Expected Behaviour:** Game cannot be started - not all roles filled

### Manual Test 4.3
1. Open two versions of the game client, referred to as A and B
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Click "Start Game" on A
**Expected Behaviour:** Game cannot be started - not all roles filled

### Manual Test 4.4
1. Open two versions of the game client, referred to as A and B
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Select "Play as the Alien" on A
1. Click "Start Game" on A
**Expected Behaviour:** Game cannot be started - not all roles filled

## Functional Requirement 9-4, 9-16
### Manual test 5.1
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Select "Play as the Human" on A
1. Select "Play as the Alien" on B
1. Click "Start Game" on A
1. Place both screens side by side
1. Move using WASD on A
1. Open door by hacking node on B
**Expected Behaviour:** Movements on A should be mirrored on the screen of B, Door should be unlocked on A

## Disconnect tests: Issue 61, 101
### Manual test 6.1
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Select "Play as the Human" on A
1. Select "Play as the Alien" on B
1. Click "Start Game" on A
1. Close A
**Expected Behaviour:** B is shown error message: "Host disconnected"

### Manual test 6.2
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Select "Play as the Human" on A
1. Select "Play as the Alien" on B
1. Click "Start Game" on A
1. Close B
**Expected Behaviour:** B is shown error message: "Client disconnected"

## Issue 67
### Manual test 7.1
Prerequisite: Have unlocked more than one level
1. Click "Host Game" on A
1. Click "Join Game" on B
1. Select level 2 on A
**Expected Behaviour:** level 2 becomes selected on B as well as A

## Issue 68
### Manual test 8.1
1. Join game and start level 3 on A (Alien player) and B (Human player)
1. A unlocks/completes nodes up to phone node
1. A completes phone node
1. A uses phone node
**Expected Behaviour:** Text box appears on A, game state does not change on B

## Issue 125
### Manual test 9.1
1. Open application
1. Host game
1. Wait for 5 minutes
1. Close application
1. Open application again
1. Host game
**Expected Behaviour:** The application is put on the lobby screen waiting for another player to join