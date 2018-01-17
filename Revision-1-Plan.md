Our revision 1 plan has two parts: documentation revisions and implementation revisions. These will occur concurrently until roughly the start of April, when the final demo takes place.

# Documentation Revision Plan

As a team, we will refresh all our documents over the course of the semester. Deadlines for these updates are TBA.

| Document | Plan | 
| -------- | -------- |
| High Concept Document | Address feedback (minimal) and add any changes. | 
| Requirements Document | Address feedback (significant) and update requirements. |
| Testing Guide | Address feedback, test requirements that were previously missed, and add new tests for new features.| 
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
| Sound     | #5, #71, #112 |
| Menu | #4, #6, #39, #41, #43, #68, #80, #81, #95, #96, #113 |
| Camera/Movement | #8, #14, #25, #45, #83, #90, #100, #105, #106 #107, #111 |
| Networking | #9, #44, #50, #51, #52, #53, #55, #61, #67, #77, #78, #88, #99, #101, #102, #103 #104,  |
| Level 1 | #11, #15, #16, #22, #35, #36, #46, #57, #59, #65, #82, #84, #93, #94, #97, #98, #108 |
| Level 2 | #26, #27, #28, #42, #64, #73, #106, #117, #118, |
| Level 3 | #29, #30, #31, #32, #37, #47, #69, #70, #78, #79, #86 |
| AI | #10, #49, #75|
| Game Design | #7, #60, #62, #63, #74, #76, |
| In-Game Interface | #12, #17,, #18, #19, #72, #85, #87, #89, #92, #116 |
| Miscellaneous Bugs | #3, #13, #24, #34, #48, #56, #58 |
| Aesthetic Suggestions | #66, #115 |
| Performance | #20, #91, #110 |

More detailed tagging can be seen in the Github issues themselves.