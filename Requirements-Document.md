# Requirements Document (Rev \#)

Prepared by: Team Fungi

Team Member 1 - Student \#

Team Member 2 - Student \#

Team Member 3 - Student \#

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: DD-MM-YYYY

## The Purpose of the Project

### Background

- Why are you making this game?

We are creating this game for the Software Engineering Game Design Capstone course, SFWR ENG 3GP6. As Software Engineering students, it is required that we complete a capstone course in order to receive an accredited Engineering degree.

### Goals

- What do you want to get out of this? What do you want your audience to get out of this? etc.

Our primary goal for this project is to gain valuable expereince in game design and development, which will potentially make each of us more employable upon graduation, especially in the video game industry.

We also hope to create a fun and unique co-op experience for our players. (Stick some stuff from the high concept doc in here)


## Stakeholders

- Players, Dev Team, Instructor, Judges, etc.
- What is their stake in this?

**Dr Carette (Course Instructor):** As instructor of the course, Dr. Carette wants to see the project through to a successful completion. He defines the deliverables that are to be completed along the way, as well as their deadlines. He also provides general guidance about the process of developing a game.

**Dan ??? (Teaching Assistant):** Dan is an assistant to Dr. Carette, providing more regular and direct guidance to the team. He will also be grading the deliverables.

**Players:** Players include the stakeholders listed above, as well as ourselves, our friends, families, and potential employers. The players want the game to be fun and impressive.


## Mandated Constraints

- Constraints that are imposed on you by external forces (ex. Dr. Carette)

### Solution Constraints

- Game engine, etc.

The game must be built using the Unity game engine.

### Implementation Environment of the Current System

- OS, input, etc. constraints

The game must run on one of the various operating systems supported by Unity: Windows, OSX, iOS, Android. The game is constrained to input and output mechanisms that are supported by devices running these operating systems.

(Is this what this means?)

### Partner or Collaborative Applications

- Constraints imposed by third party Applications you are using

1) Unity




### Off-the-Shelf Software

- Third party Software Applications you must use

### Schedule Constraints

### Budget Constraints


## Naming Conventions and Terminology
- Abbreviations and specific (game/dev-related) terminology


## Relevant Facts and Assumptions
- Ex. Assumptions about game genre, controller support on OS, etc.

### Relevant Facts

### Assumptions


## The Scope of the Work

### Existing Inspirations
- Games that inspired this one.

### Context of the Work
- Motivating factors to keep in mind during development 
- What is expected of you, this game, etc.?


## The Scope of the Product

### Product Boundary
- Project boundaries identify what should be included in the project as well as what should not be included. 

### Product Use Case (PUC) Table
| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|----------|----------|--------------|
| | | | |

### Individual Product Use Cases
- Give each use case number, name, trigger condition, preconditions, procedure, and outcome.


## Functional Requirements
- Each requirement should have an ID, related PUC, Originator (who came up with it?), 
Description, Rationale, Fit Criterion, and Priority.

### Core Mechanics
- Functional reqs related to the core mechanics of your game

#### Primary Gameplay Mode
- FRs related to the main game mode
- Don't forget game progression/win conditions/etc (link to high-concept if possible)

#### Alternate Game Modes
- FRs related to alternate game modes if applicable

### Menus and other Systems
- FRs related to other system interactions (ex. "Clicking the play button on the menu starts the game")


## Look and Feel Requirements
- Requirements relating to feel, style, and theme. Should include ID, related PUC,
Originator, Description, Rationale, Fit Criterion, and Priority.

<table>
  <tr>
    <td>ID: 10-1</td>
    <td colspan="2">Type: Non-functional (Look and Feel - Appearance)</td>
  </tr>
  <tr>
    <td>PUC: </td>
    <td colspan="2">Originator: Joseph Manalo (October 16, 2017)</td>
  </tr>
  <tr>
    <td>Description: </td>
    <td colspan="2">UI icons for the alien player should be clear and distinct</td>
  </tr>
  <tr>
    <td>Rationale</td>
    <td colspan="2"> The alien player needs to be able to easily identify<br>which UI icons are important for the situation</td>
  </tr>
  <tr>
    <td>Fit Criterion</td>
    <td colspan="2"> 
      <ul>
        <li>Icons will each have a unique colour</li>
        <li>Icons will each have a unique symbol</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td>Priority: High</td>
    <td>Satisfaction: 4</td>
    <td>Dissatisfaction: 4</td>
  </tr>
  <tr>
    <td>Conflicts: N/A</td>
    <td colspan="2">Supporting Material: N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td>ID: 10-2</td>
    <td colspan="2">Type: Non-functional (Look and Feel - Appearance)</td>
  </tr>
  <tr>
    <td>PUC: </td>
    <td colspan="2">Originator: Joseph Manalo (October 16, 2017)</td>
  </tr>
  <tr>
    <td>Description: </td>
    <td colspan="2">The human model should be easily differentiable from<br>alien guards  </td>
  </tr>
  <tr>
    <td>Rationale</td>
    <td colspan="2"> The alien player should be able to quickly identify the<br>human player </td>
  </tr>
  <tr>
    <td>Fit Criterion</td>
    <td colspan="2"> 
      <ul>
        <li>The guards and human player use different colour<br>schemes</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td>Priority: High</td>
    <td>Satisfaction: 3</td>
    <td>Dissatisfaction: 4</td>
  </tr>
  <tr>
    <td>Conflicts: N/A</td>
    <td colspan="2">Supporting Material: N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td>ID: 10-3</td>
    <td colspan="2">Type: Non-functional (Look and Feel - Appearance)</td>
  </tr>
  <tr>
    <td>PUC: </td>
    <td colspan="2">Originator: Joseph Manalo (October 16, 2017)</td>
  </tr>
  <tr>
    <td>Description: </td>
    <td colspan="2">Level objects should be clearly marked for both players</td>
  </tr>
  <tr>
    <td>Rationale</td>
    <td colspan="2">The players should be able to identify the level objectives<br>with confidence</td>
  </tr>
  <tr>
    <td>Fit Criterion</td>
    <td colspan="2"> 
      <ul>
        <li>A special icon is used to mark the level objective</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td>Priority: High</td>
    <td>Satisfaction: 3</td>
    <td>Dissatisfaction: 3</td>
  </tr>
  <tr>
    <td>Conflicts: N/A</td>
    <td colspan="2">Supporting Material: N/A</td>
  </tr>
</table>

<table>
  <tr>
    <td>ID: 10-4</td>
    <td colspan="2">Type: Non-functional (Look and Feel - Appearance)</td>
  </tr>
  <tr>
    <td>PUC: </td>
    <td colspan="2">Originator: Joseph Manalo (October 16, 2017)</td>
  </tr>
  <tr>
    <td>Description: </td>
    <td colspan="2">The game should have a bright visual style</td>
  </tr>
  <tr>
    <td>Rationale</td>
    <td colspan="2">The game visuals should reflect the comedic and<br>light-hearted story of the game</td>
  </tr>
  <tr>
    <td>Fit Criterion</td>
    <td colspan="2"> 
      <ul>
        <li>Bright colours are used for map and model textures</li>
        <li>Animations are fluid and exaggerated</li>
        <li>Polygon counts for models can be easily seen</li>
      </ul> 
    </td>
  </tr>
  <tr>
    <td>Priority: High</td>
    <td>Satisfaction: 3</td>
    <td>Dissatisfaction: 2</td>
  </tr>
  <tr>
    <td>Conflicts: N/A</td>
    <td colspan="2">Supporting Material: N/A</td>
  </tr>
</table>

### Appearance Requirements

### Style Requirements
- "Feel" / Theme related requirements

### Requisite Assets 
- List all required assets with rationale

#### Audio

| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
| Background music | 7 | We have 6 levels with unique look and feel, plus our menu/pause screen, therefore we require at least 6 distinct pieces of background audio for the levels and one for the menu. |

#### Visual (Models, Sprites, Menu icons, etc.)


## Usability and Humanity Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Ease of Use Requirements

### Personalization Requirements
- Ex. Changing video/audio settings, character customization, etc.

### Learning Requirements

### Understandability and Politeness Requirements

### Accessibility Requirements


## Performance Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Speed and Latency Requirements

### Precision or Accuracy Requirements

### Reliability and Availability Requirements

### Robustness or Fault Tolerance Requirements

### Capacity Requirements

### Scalability and Extensibility Requirements

### Longevity Requirements


## Operational and Environmental Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Release Requirements
Ex. Hardware, audio levels, lighting levels, etc.

### Expected Physical Environment


## Maintainability and Support Requirements

### Maintenance Requirements

### Supportability Requirements

### Adaptability Requirements


## Security Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

## Cultural Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

## Legal Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Compliance Requirements
- Do you need your product to comply with any licensing requirements or other
imposed requirements?

### Standards Requirements
- Do you need your product to comply with existing standards (or standards
constrained by an external party)?


## Project Schedule
- Break project down into a list of tasks and schedule them appropriately


## Risks
- Identify any risks to the success of your project or its quality


## Costs
- Identify any costs (money/time) necessary for you to complete your project


## User Documentation and Training

### User Documentation Requirements

### Training Requirements


## Waiting Room
- Things you would like to implement if there is time


## Ideas for Solutions
