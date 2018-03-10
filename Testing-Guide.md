# Verification & Validation (Rev 1)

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

### Revision 1 Overview
The V&V testing guide has been almost completely re-written for this deliverable. Previously, tests were organized primarily by portion of the game. In this revision, the tests are laid out to directly relate to PUCs, Functional Requirements, and Issues for the game.

Because the game is fully networked, many of the requirements and issues relate to networking issues. Please see the [Manual Network Tests](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) page for more information about these tests. Along with this, the scripts that relate specifically and primarily to networking are not unit tested:
 * [CustomNetworkingHUD.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Scripts/CustomNetworkingHUD.cs)
 * [CustomNetworkingManager.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Scripts/CustomNetworkManager.cs)
 * [NetworkedPlayer.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Scripts/NetworkedPlayer.cs)
 * [NetworkedObject.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Scripts/NetworkedObject.cs)

## Product Use Case tests
| PUC No. | PUC Name | Tests | Test Result | Failure Reason |
|:---:|------------|------------------|-------------|---------------|
|1|Traversing the World|Testing not applicable|
|2|Directing the Camera|[Manual Movement Test 2.1](https://github.com/taurheim/Fungi/wiki/Manual-Movement-Tests), [PlayerControllerTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PlayerControllerTest.cs): MouseTest()| Unit Tests: Fail, Manual Tests: Pass, Pass, Pass, Pass, Pass | See [Manual Movement Tests](https://github.com/taurheim/Fungi/wiki/Manual-Movement-Tests)| - |
|3|Interacting with World Objects|[PlayerControllerTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PlayerControllerTest.cs):PlayerInteractWorld()| Pass| - |
|4|Selecting a Node|[NodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/NodeTests.cs): SelectNode(), [AlienTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/AlienTests.cs): MoveTests()| Pass, Fail | Not implemented yet |
|5|Completing a Node| [NodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/NodeTests.cs): CompleteNode(), CantCompleteLockedNode(), UnlockNode(), UnlockChildrenOnCompletion(), UnlockNoChildrenWithoutError()| Pass, Pass, Pass, Pass, Pass | - |
|6|Use a completed node|[NodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/NodeTests.cs): UseNode(), CantUseIncompleteNode()| Fail, Fail | Not implemented yet |
|7|Getting Caught (Human)|[PatrolTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PatrolTest.cs): Captures()| Pass | - |
|8|Completing Level (Human)|[LevelManagerTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/LevelManagerTests.cs): CompleteLevel() | Pass | - |
|9|Completing Game|[LevelManagerTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/LevelManagerTests.cs): CompleteLevel(), CompleteGame()| Pass, Pass | - |
|10|Host Game|[Manual Test 1.1](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests)| Pass | - |
|11|Join Game|[Manual Test 2.1, 2.2](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests)| Pass | - |
|12|Select Role|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): SelectPlayerRole()| Pass | - |
|13|Start Game|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): LoadLevel1(), LoadLevel2(), LoadLevel3(), LoadFakeLevel()| Fail, Fail, Fail, Pass | - |
|14|Restart Game|[InGameMenuTest.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs) ShowMenu()| Pass | - |
|15|Pause|[InGameMenuTest.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs) Pause()| Pass | - |
|16|Unpause|[InGameMenuTest.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs) Unpause()| Pass | - |
|17|Display Settings|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs):Settings()| Fail | Not implemented yet | - |
|18|Change Settings|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs):ChangeSettings()| Fail | Not implemented yet |
|19|Exit World|[InGameMenuTest.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs) ReturnToMainMenu()| Pass | - |
|20|Launch Application|The application can be launched, this is not testable| - | - |
|21|Close Application|The application can be closed, this is not testable| - | - |


## Functional Requirements
| Req # | Tests | Test Result | Reason for Failure |
|:---:|------------------|-------------|-------------|
|9-1|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 3.1, 3.2, 3.3| Pass | - |
|9-2|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 4.1, 4.2, 4.3| Pass | - |
|9-3|[PatrolTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PatrolTest.cs): CaptureRestartsLevel()| Pass | - |
|9-4|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 5.1 | Pass | - |
|9-5|[LevelManagerTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/LevelManagerTests.cs): CompleteLevel()| Pass | - |
|9-6|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): LevelsInOrder()| Fail | Not implemented yet |
|9-7|[LevelManagerTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/LevelManagerTests.cs): CompleteLevel(), GetFirstLevel()| Pass | - |
|9-8|[Manual Movement Tests 9.8.1-9.8.5](https://github.com/taurheim/Fungi/wiki/Manual-Movement-Tests)[PlayerControllerTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PlayerControllerTest.cs):PlayerMovesXAxis(), PlayerMovesZAxis(), PlayerMovesXAxisNoInput(), PlayerMovesZAxisNoInput()| Pass, Fail, Fail, Fail, Fail |
|9-9|[Manual Movement Test 2.1](https://github.com/taurheim/Fungi/wiki/Manual-Movement-Tests), [PlayerControllerTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PlayerControllerTest.cs): MouseTest()| Pass, Fail |
|9-10|[PlayerControllerTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PlayerControllerTest.cs):PlayerInteractWorld()| Pass| - |
|9-11|[HumanPlayerTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/HumanPlayerTests.cs): HumanDoesNotPickUpObject(), HumanPicksUpObject(), HumanPositionReset() , [PhoneNodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/PhoneNodeTests.cs): PhoneRingAttractsGuard(),  PhoneRingDoesNotAttractGuard(),  PhoneStopsRingingNoLongerAttractsGuard() , [RadioNodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/RadioNodeTests.cs): MusicAttractsGuard(), MusicDoesNotAttractGuard(), MusicStopsNoLongerAttractsGuard()| All Pass | - |
|9-12|[PatrolTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PatrolTest.cs): ResumesPatrolling()| Pass | - |
|9-13|[PatrolTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/PlayMode/PatrolTest.cs): CapturesTarget()| Pass | - |
|9-14|[PhoneNodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/PhoneNodeTests.cs): PhoneRingAttractsGuard(),  PhoneRingDoesNotAttractGuard(),  PhoneStopsRingingNoLongerAttractsGuard() , [RadioNodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/RadioNodeTests.cs): MusicAttractsGuard(), MusicDoesNotAttractGuard(), MusicStopsNoLongerAttractsGuard()| All Pass | - |
|9-15|The alien is presented with a 2D-map of the level, this is not testable| - |
|9-16|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 5.1| Pass | - |
|9-17|[AlienTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/AlienTests.cs): MoveTest()| Fail | Not implemented yet |
|9-18|[NodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/NodeTests.cs): UnlockNode(), UnlockNodeWithChildren()| Fail, Pass | Not implemented yet |
|9-19|[NodeTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/NodeTests.cs): CompleteNode(), CantCompleteLockedNode()| Pass, Pass | Not implemented yet |
|9-23|The main menu exists, this is not testable| - | - |
|9-24|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): JoinGame()| Pass | - |
|9-25|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): EnterPort(), EnterIP()| Pass, Pass | - |
|9-26|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): HostGame()| Pass | - |
|9-27|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): EnterPort()| Pass | - |
|9-28|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): JoinGame(), HostGame()| Pass, Pass | - |
|9-29|The levels can be selected in the menu, this is not testable| - | - |
|9-30|[LevelManagerTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/LevelManagerTests.cs): UnlockLevel()| Pass | - |
|9-31|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): LevelsInOrder()| Fail | Not implemented yet |
|9-32|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): Settings()| Fail | Not implemented yet |
|9-33|[InGameMenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs): ShowMenu()| Pass | - |
|9-34|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): GameBeginsAfterRolesChosen()| Pass | - |
|9-35|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): SelectPlayerRole()| Pass | - |
|9-36|[MenuTests.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs): SelectPlayerRole()| Pass | - |
|9-37| Not Testable - At least 3 levels exist | - |
|9-38| Not Testable - The levels do contain puzzles | - |
|9-39|[PatrolTest.cs](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/PatrolTest.cs): ResumesPatrolling()| Pass | - |

## Issues
| Issue # | Tests |
|:---:|------------------|
|[4](https://github.com/taurheim/Fungi/issues/4)|[MenuTests.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs) BackToMainMenu()|
|[6](https://github.com/taurheim/Fungi/issues/6)|[MenuTests.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/MenuTests.cs) SelectPlayerRole()|
|[9](https://github.com/taurheim/Fungi/issues/9)| [Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 3.3 |
|[13](https://github.com/taurheim/Fungi/issues/13)|Suggestion for feature|
|[14](https://github.com/taurheim/Fungi/issues/14)|[LevelResetTests.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/LevelResetTests.cs) HumanPositionResetWhenFallsOffStage()|
|[19](https://github.com/taurheim/Fungi/issues/19)|Suggestion for feature|
|[20](https://github.com/taurheim/Fungi/issues/20)|Suggestion for feature|
|[24](https://github.com/taurheim/Fungi/issues/24) | [InGameMenuTest.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs) Pause()|
|[34](https://github.com/taurheim/Fungi/issues/34)|[InGameMenuTest.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs) ShowMenu()|
|[43](https://github.com/taurheim/Fungi/issues/13)|Deprecated feature|
|[44](https://github.com/taurheim/Fungi/issues/13)|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 5.1|
|[49](https://github.com/taurheim/Fungi/issues/49)|Suggestion for feature|
|[51](https://github.com/taurheim/Fungi/issues/13)|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 2.2|
|[52](https://github.com/taurheim/Fungi/issues/13)|Deprecated feature|
|[53](https://github.com/taurheim/Fungi/issues/13)|Deprecated feature|
|[56](https://github.com/taurheim/Fungi/issues/56)|Bug, not testable|
|[61](https://github.com/taurheim/Fungi/issues/13)|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 6.1|
|[66](https://github.com/taurheim/Fungi/issues/66)|Suggestion for feature|
|[67](https://github.com/taurheim/Fungi/issues/13)|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 7.1|
|[68](https://github.com/taurheim/Fungi/issues/24) | [InGameMenuTest.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs) ShowMenu()|
|[71](https://github.com/taurheim/Fungi/issues/13)|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 8.1|
|[72](https://github.com/taurheim/Fungi/issues/13)|Deprecated feature|
|[79](https://github.com/taurheim/Fungi/issues/13)|Suggestion for feature|
|[80](https://github.com/taurheim/Fungi/issues/80)|Suggestion for feature|
|[87](https://github.com/taurheim/Fungi/issues/13)|Deprecated feature|
|[89](https://github.com/taurheim/Fungi/issues/24) | [InGameMenuTest.cs:](https://github.com/taurheim/Fungi/blob/master/Follicle%20Abduction/Assets/Tests/Editor/IngameMenuTest.cs) ReturnToMainMenu()|
|[92](https://github.com/taurheim/Fungi/issues/92)|Suggestion for feature|
|[96](https://github.com/taurheim/Fungi/issues/13)|Deprecated feature|
|[101](https://github.com/taurheim/Fungi/issues/13)|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 6.2|
|[113](https://github.com/taurheim/Fungi/issues/113)|Suggestion for feature|
|[124](https://github.com/taurheim/Fungi/issues/13)|Deprecated feature|
|[125](https://github.com/taurheim/Fungi/issues/13)|[Manual Test ](https://github.com/taurheim/Fungi/wiki/Manual-Network-tests) 9.1|