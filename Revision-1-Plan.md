Our revision 1 plan has two parts: documentation revisions and implementation revisions. These will occur concurrently until roughly the start of April, when the final demo takes place.

# Documentation Revision Plan

As a team, we will refresh all our documents over the course of the semester. Deadlines for these updates are TBA.

| Document | Plan | 
| -------- | -------- |
| High Concept Document | Add any changes to the game. Explain the games multiplayer aspects and player communication. Expand on how the puzzles will work and whether or not they will remain the same each play through. | 
| Requirements Document | Address feedback (significant) and update requirements. Explain in broad terms the genre and theme of the game. Update the stakeholders. Add missing use cases. Add missing requirements(Which options can be changed from the menu? What can players do in a lobby? Is there a requirement that each level contains puzzles? How many levels will there be? What kinds of levels?). Address feedback to specific requirements(11-1, 11-6, 12-1, 12-2, 12-3, 12-7)|
| Testing Guide | Address feedback, test requirements that were previously missed(9-3, 9-9, 9-18, 9-23, 9-29, 9-34), and add new tests for new features. Add hyperlinking between requirements and V&V.| 
| Art Guide |  Update to reflect any changes or additions.  |
| Design Document | Address feedback, add level-design mock-ups, puzzle breakdowns, and update to reflect changes in the game.
| Source Code Guide | Update to reflect changes in the source code. |
| Final Demo Presentation | Prepare presentation slides and outline. |

# Implementation Revision Plan

Taking into consideration the issues and suggestions we have received, we have created a high-level plan for all the tasks we would like to complete before the final demo, in order of priority. The most essential tasks are those prioritized 1 through 8, as they address all the highlighted fixes/issues for the game in its current state. Tasks prioritized 9 onwards are further improvements and polish, such as aesthetic and level-design improvements. We will work on these tasks concurrently, as they have been assigned to different members of the team.

The task descriptions often refer to issue categories. We grouped the tester-created issues into categories in order to make them easier to approach. The issues are categorized in the final section of this document, and are also viewable as tags through the repository issues page.

| Priority | Tasks | Description | Assigned To |
| ------- | ------- | ------- | ------- | 
| 1 | Basic Asset Fixes | Many small bugs with assets, especially physical interactions/collisions between them. | All |
| 2 | Alien AI | Many issues regarding alien pathfinding and human player capture | Joseph | 
| 3 | Pickups / Level Goals | Ensure fuel cells can be picked up by player and have level objectives trigger the loading of a new level | Chris | 
| 4 | Networking | Game state consistency between players needs improvement. See Networking issues category. | Niko | 
| 5 | Menus | Address Menu issues category, primarily creating a pause screen and allowing in-game access to the main-menu. | Cole |
| 6 | In-Game Interfaces | Address issues in the In-Game Interface issue category, especially creating a more informative HUD and improving the usability of the Alien View. | Vicky |
| 7 | Individual Level Issues | Add missing colliders for walls and fix misplaced objects. Check all level-specific issues, determine if they have been fixed by the above fixes, and if not address them now. | Joseph |
| 8 | Remaining Issues | Address technical issues in remaining relevant categories (Miscellaneous, Performance, Camera/Movement) | All |
| 9 | Instructional Intro / Story / Tutorial | Create dialog or instructions to inform the players of the level objectives. | Joseph | 
| 10 | End of Game | Create an ending sequence or level for the game where the player escapes. | Joseph | 
| 11 | Level Design | Improve and expand on current design, creating more interesting gameplay. Refer to some of the suggestions in the Game Design issues category.| Chris | 
| 12 | Sound | Address issues in Sound category, especially adding sound-effects for different actions and objects in the game.  | Vicky and Cole | 
| 13 | Polish Art | Add more textures and animations. Explore atmospheric/environmental graphics effects and shaders. Consider suggestions from the Aesthetic Suggestions issue category. | Vicky and Cole | 

# Categorization of GitHub Issues

| Category | Issues |
| -------- | -------- |
| Sound     | [#5](../issues/5), [#71](../issues/71), [#112](../issues/112) |
| Menu | [#4](../issues/4), [#6](../issues/6), [#39](../issues/39), [#41](../issues/41), [#43](../issues/43), [#68](../issues/68), [#80](../issues/80), [#81](../issues/81), [#95](../issues/95), [#96](../issues/96), [#113](../issues/113) |
| Camera/Movement | [#8](../issues/8), [#14](../issues/14), [#25](../issues/25), [#45](../issues/45), [#83](../issues/83), [#90](../issues/90), [#100](../issues/100), [#105](../issues/105), [#106](../issues/106) [#107](../issues/107), [#111](../issues/111) |
| Networking | [#9](../issues/9), [#44](../issues/44), [#50](../issues/50), [#51](../issues/51), [#52](../issues/52), [#53](../issues/53), [#55](../issues/55), [#61](../issues/61), [#67](../issues/67), [#77](../issues/77), [#78](../issues/78), [#88](../issues/88), [#99](../issues/99), [#101](../issues/101), [#102](../issues/102), [#103](../issues/103) [#104](../issues/104),  |
| Level 1 | [#11](../issues/11), [#15](../issues/15), [#16](../issues/16), [#22](../issues/22), [#35](../issues/35), [#36](../issues/36), [#46](../issues/46), [#57](../issues/57), [#59](../issues/59), [#65](../issues/65), [#82](../issues/82), [#84](../issues/84), [#93](../issues/93), [#94](../issues/94), [#97](../issues/97), [#98](../issues/98), [#108](../issues/108) |
| Level 2 | [#26](../issues/26), [#27](../issues/27), [#28](../issues/28), [#42](../issues/42), [#64](../issues/64), [#73](../issues/73), [#106](../issues/106), [#117](../issues/117), [#118](../issues/118), |
| Level 3 | [#29](../issues/29), [#30](../issues/30), [#31](../issues/31), [#32](../issues/32), [#37](../issues/37), [#47](../issues/47), [#69](../issues/69), [#70](../issues/70), [#78](../issues/78), [#79](../issues/79), [#86](../issues/86) |
| AI | [#10](../issues/10), [#49](../issues/49), [#75](../issues/75) |
| Game Design | [#7](../issues/7), [#60](../issues/60), [#62](../issues/62), [#63](../issues/63), [#74](../issues/74), [#76](../issues/76), |
| In-Game Interface | [#12](../issues/12), [#17](../issues/17),, [#18](../issues/18), [#19](../issues/19), [#72](../issues/72), [#85](../issues/85), [#87](../issues/87), [#89](../issues/89), [#92](../issues/92), [#116](../issues/116) |
| Miscellaneous Bugs | [#3](../issues/3), [#13](../issues/13), [#24](../issues/24), [#34](../issues/34), [#48](../issues/48), [#56](../issues/56), [#58](../issues/58) |
| Aesthetic Suggestions | [#66](../issues/66), [#115](../issues/115) |
| Performance | [#20](../issues/20), [#91](../issues/91), [#110](../issues/110) |

More detailed tagging can be seen in the Github issues themselves.

# Features to be Added

We have received a lot of feedback and suggestions that can be addressed by implementing additional features. The following chart outlines what features will be added, why they will be added, and what issues they address.

| Feature | Rationale | Related Issue(s) |
| ------- | --------- | -------- |
| Introduction Dialog/Cutscene | Provides the players with backstory and context to the game  | [#7](../issues/7) |
| Puzzle Tutorials/Dialog | Minimizes confusion regarding the in-game puzzles and challenges | [#12](../issues/12), [#60](../issues/60), [#62](../issues/62), [#63](../issues/63) |
| Additional levels | Extend the length of gameplay and allows for more complex combination of challenges to be added | [#76](../issues/76) |
| Menu that can be accessed during gameplay | Allows the players to switch between levels without restarting the game | [#18](../issues/18), [#89](../issues/89) |