# Gameworld Design

**Author:** Leonid Vyshnievskyi  
**Project:** Gauntlet: Repolished  
**Section:** Gameworld Design  
**Status:** Initial Concept

## 1. Purpose of This Section

This section describes how the game world of Gauntlet: Repolished should look and feel. It sets the visual direction, the atmosphere, and the general principles behind the environment.

It does not replace the work on levels, and it does not describe specific assets. Its job is to give the team a shared picture of the world — something that level design, asset development, and programming can all build on. Anything related to specific level layouts, sprites, textures, or technical implementation stays in its own section of the wiki.

## 2. The World of the Original

Gauntlet (Atari Games, 1985) is a top-down arcade game where each level is a maze. The player searches for the exit, fighting through enemies and destructible objects along the way. The world is not told through story or cutscenes. It is told through level structure, architecture, and the act of playing itself.

Three things from the original matter most for our concept.

**The maze as the foundation.** Corridors, junctions, dead ends, and alternate routes form the structure of each level. This is not decoration — it is the framework of the experience.

**Readability.** The player has to tell walls, floors, doors, and important objects apart on the move. No pausing, no squinting.

**Connection to gameplay.** Layout and object placement directly affect how a level is played. The environment is not a backdrop. It is part of the mechanics.

These three principles sit at the core of our world concept.

![Original Gauntlet gameplay](PLACEHOLDER)

*Reference 1 — Original Gauntlet (1985): maze structure and visual separation of walkable and non-walkable areas.*

## 3. World Concept

For Gauntlet: Repolished, the proposed direction is an ancient underground complex. Stone corridors, sealed halls, and the passages that connect them.

The point is not to invent a complicated mythology. The point is for the player to feel that each level is part of one larger structure, built around exploration and forward movement. This is our own visual direction — not an attempt to restore an "official" history of the original, because there isn't one.

The sense of age comes through architectural forms, repeating stonework, and restrained decoration. All of that sits in the background. The priority is that the player never loses track of the level structure and always sees where they can go.

The core idea is simple. The world is one connected network of ancient underground spaces. The maze stays at the heart of the experience.

![Architectural reference 1](PLACEHOLDER)

![Architectural reference 2](PLACEHOLDER)

*Reference 2 — Architectural references for the visual identity of the underground complex.*

### 3.1. Character of the Environment

The environment should communicate three qualities.

**Age.** Stone architecture and subtle surface variation. A sense that the complex has been here for a long time.

**Structure.** Repeating elements tie different rooms into one whole. Not a set of rooms, but one complex.

**Exploration.** Corridors, halls, and passages. A space the player gradually uncovers.

All of this is carried by composition first — not by the amount of decoration or the depth of the lore.

### 3.2. Narrative Approach

The original Gauntlet has no story to speak of. The player is dropped into the dungeon and starts fighting. We keep that approach. Narrative is not part of the gameplay experience, and we are not adding cutscenes, dialogue, or a plot.

What we do have is the *feeling* of a place with history. The complex looks ancient, worn, and built for a purpose. That history is never explained directly. It is communicated through architecture, atmosphere, and the shape of the space. The player pieces it together by moving through it, not by being told.

This is a deliberate design choice, not a gap. It keeps the focus on the maze, on combat, and on movement.

### 3.3. Difference from the Original

We are not copying the original Gauntlet one-to-one. We keep the feel of dungeon exploration and the overall structure of the maze, but we give the project its own visual identity.

The original was an arcade machine built to make players spend coins. Ours is a prototype where honest gameplay and a readable world come first. That shift shows in the visual direction too: we remove what does not serve the player and keep what does.

## 4. Visual Style

The style should match the arcade roots of the project. The environment needs to be readable at the actual in-game scale. No detail that does not serve perception.

As a starting point, a restrained pixel art style. Overall structure matters more than realistic rendering of every surface.

### 4.1. Walls and Floors

Walls and floors must look different, even when they share similar stone tones.

Walls get clear edges and consistent shapes so the player reads impassable areas instantly. Floors form a clean surface for movement, without detail that gets in the way of navigation.

If different wall shapes are used, corners and joints must connect cleanly. Floor elements must tile into a continuous surface across large rooms and corridors.

The final look of individual tiles will be agreed with the asset work. This document sets the visual goal, not the technical spec for every element.

### 4.2. Colour Palette

To keep the style consistent and readable, the palette should stay limited.

| Element | Proposed Treatment | Purpose |
|---|---|---|
| Main floor surface | Muted grey or grey-brown tones | Neutral surface for movement |
| Walls | Darker stone tones | Separate impassable areas from floor |
| Architectural details | Slight variation within the base palette | Add character without clutter |
| Important objects | Distinct colours where needed | Make key objects easy to spot |
| Darkened or damaged surfaces | Limited use, dark tones | Visual variety without losing readability |

These are starting points, not a final spec. The palette needs to be tested in the prototype to make sure everything important reads clearly.

### 4.3. Level of Detail

Detail serves readability. We do not add elements for the sake of looking good if they get in the way of the player reading the level.

Decoration belongs where it supports the sense of an ancient complex and does not pull attention away from the play area. Worn surfaces, stonework variation, and small architectural accents all feed the atmosphere — but they should never turn into visual noise.

![Pixel art dungeon reference](PLACEHOLDER)

*Reference 3 — Visual style references: repeating surfaces, walls, and architectural elements.*

## 5. Environment Composition

Detailed level layout is the job of level design. The general types of space, however, are defined here.

The following elements may be used in our direction.

**Corridors.** Connect parts of the maze. Define the main routes.

**Rooms.** Larger areas. Provide visual variety.

**Junctions and forks.** Change direction. Affect the maze structure.

**Dead ends and enclosed spaces.** Add variety to the environment.

**Doorways and passages.** Provide transitions between connected areas.

**Architectural details.** Limited visual variety within a consistent style.

All of these should read as one architectural system. Corridor walls flow naturally into room walls. Corners do not create gaps or mismatched outlines.

Exact placement, sizes, and routes are decided during level design.

## 6. Readability and Navigation

The environment must stay readable in motion. The visuals support navigation rather than distract from it.

The principles are these.

**Clear boundaries.** Walls read clearly against floors.

**Consistent shapes.** Repeating elements follow understandable rules.

**Controlled detail.** Textures do not get in the way of the play area.

**Readable transitions.** Doors and passages look different from plain walls.

**Consistent object treatment.** Important elements stay recognisable across the game.

This matters especially for a top-down maze, where movement decisions happen fast. The same principles will matter later if the project moves into multiplayer.

The final result has to be checked in-game. Something that looks good in a large reference image may not read at the real in-game scale.

## 7. Connection to Gameplay

The world should support the core mechanics of Gauntlet: Repolished without adding unnecessary complexity.

Layout and presentation help the player understand where they can go, which areas connect to each other, and which objects affect progress.

For the current prototype, the environment requirements are:

- A clearly defined play area.
- Readable walls and walkable surfaces.
- Corridors and rooms that form an understandable maze.
- Space for the planned key and door mechanic.
- A clearly visible exit or end point for the level.
- An environment suited to player movement and enemy encounters.

These serve as a guide for the visual and spatial design. Implementation happens together with the people handling level design and programming.

More complex architectural themes, additional environment interactions, and stronger differences between levels can be explored as the project develops.

## 8. Future Development

The initial concept needs to stay flexible enough to support new content without a full rethink of the visual direction for every level.

Possible directions:

- More variety in room shapes and corridor layouts.
- Additional architectural details and surface variations.
- Different visual themes within the same underground complex.
- More expressive treatment of entrances, exits, and transitions.
- Expanded recommendations as the asset library grows.

These are possible directions, not confirmed features for the current prototype. At this stage, the priority stays on a consistent style and a clear, functional environment.

## 9. References

Gauntlet. (1985). Atari Games.

Internet Arcade (2014). *Gauntlet*. Available at: https://archive.org/details/arcade_gauntlet (Accessed: 12 October 2026).

Images are used for design analysis and to establish visual direction. Licensing must be checked before any graphics are used directly in the game.