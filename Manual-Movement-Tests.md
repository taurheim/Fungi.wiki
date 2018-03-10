# Manual Human Player Movement Tests
For our game we have chose to use Unity’s provided First Person Controller. All movement of the Human Player through the 3D world are done using this controller. This controller class does not come with mocks or built in ways to unit test, and demands user input in the form of a controller (ie. a CrossPlatFormInputManager). This would require the engine to import and utilize virtual input software, which coupled with the networking demands, was deemed inordinately time consuming. Since there is a finite number of tests to be performed in this area, we have decided to cover the following requirements and product use cases with manual testing. This is however, temporary, as we do hope to have our own team created First Person Controller created and implemented before the quarters end. Unity Unit tests for these future implementations have been created (found here [PlayerMovementTests](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PlayerControllerTest.cs)), however currently fail as expected, and therefore the following manual tests should be used for the time being.

## PUC 2
### Manual Movement Test 2.1
1. Open a single version of the game client.
2. Select start game from the current menu without changing any options
3. Select LanHost(H)
4. Move your mouse and observe effects on screen

**Expected Behavior:** The Human Players camera/view follows the movement of the mouse cursor.

## Functional Requirement 9-8
### Manual Movement Test 9.8.1
1. Open a single version of the game client.
2. Select start game from the current menu without changing any options
3. Select LanHost(H)
4. Provide no further input and observe

**Expected Behavior:** The Human Player remains motionless


### Manual Movement Test 9.8.2
1. Open a single version of the game client.
2. Select start game from the current menu without changing any options
3. Select LanHost(H)
4. Alternate between pressing the A and D keys

**Expected Behavior:** The Human Player strafes left when A is pressed and right when D is pressed

### Manual Movement Test 9.8.3
1. Open a single version of the game client.
2. Select start game from the current menu without changing any options
3. Select LanHost(H)
4. Alternate between pressing the W and S keys

**Expected Behavior:** The Human Player moves forward when W is pressed and backward when S is pressed


### Manual Movement Test 9.8.4
1. Open a single version of the game client.
2. Select start game from the current menu without changing any options
3. Select LanHost(H)
4. Press both A and D simultaneously

**Expected Behavior:** The Human Player remains motionless

### Manual Movement Test 9.8.5
1. Open a single version of the game client.
2. Select start game from the current menu without changing any options
3. Select LanHost(H)
4. Press both W and S simultaneously

**Expected Behavior:** The Human Player remains motionless

## Functional Requirement 9-9
### Manual Movement Test 9.9.1
1. Open a single version of the game client.
2. Select start game from the current menu without changing any options
3. Select LanHost(H)
4. Move your mouse and observe effects on screen

**Expected Behavior:** The Human Players camera/view follows the movement of the mouse cursor.