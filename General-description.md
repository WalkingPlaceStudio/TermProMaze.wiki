## TermProMaze
TermProMaze is a procedural, text-based maze navigation video game designed to run natively within POSIX-compliant terminal environments. Developed primarily for execution within Android terminal emulators like Termux, the game relies entirely on native bash scripting, standard UNIX utilities (stty, read), and ANSI escape sequences to handle graphic rendering and real-time input capture without external graphical dependencies.
The project is hosted as open-source software under the user profile WalkingPlaceStudio on GitHub.
------------------------------
## Gameplay and Mechanics
The player navigates an enclosed, two-dimensional maze layout generated programmatically at the start of each level. The screen view operates via a dynamic centering camera system, which displays a 15×15 viewing window focused around the player's coordinate points rather than drawing the entire map area at once.
## Core Variables and Entities
Movement is grid-based, tracking positions on a Cartesian coordinate plane (X,Y). Five main terminal characters control the operational state of the map:

* The Player (웃): Constrained to orthogonal grid spaces. Represented by a high-brightness cyan color profile to distinguish the character asset from background structures.
* The Rogue Sentinel (👾): A tracking entity programmed to hunt the player. It computes the absolute distance between its current coordinates and the player's vectors, moving one step closer following every player movement tick.
* The Security Gate (🔒): An impassable block generated directly in front of the exit zone. It blocks progression until the conditional flag HAS_KEY evaluates to true.
* The Access Keycard (🔑): A single-use token spawned at a random coordinate location inside the inner pathways of the maze. Stepping on this tile triggers the collection routine, clearing the item and enabling gate passage.
* The Extraction Hatch (🚪): The termination point of the active map layer. Reaching this tile updates the level index parameter and triggers the next world initialization script.

------------------------------
## Technical Architecture## Non-Canonical Input Interception
Standard shell loops require a carriage return (Enter) to parse command parameters. TermProMaze overrides the input layer of the host device by modifying the device driver terminal settings during runtime execution:

stty -icanon -echo

Disabling canonical mode (-icanon) forces the terminal buffer to process byte inputs instantaneously, passing keyboard strokes (W, A, S, D) immediately to the conditional movement evaluation system. Disabling character reflection (-echo) prevents raw key inputs from printing onto the active game screen. A terminal trap catches abrupt termination signals (Q or script interruption) to cleanly revert the environment settings back to standard system behaviors (stty cooked echo).
## Procedural Generation and Anti-Cheese Safeguards
The map generation algorithm initializes by filling the coordinate grid array completely with solid wall objects (██). It then uses a structured loop system to clear floor tiles (░░) on alternate coordinate increments to form path structures.
To prevent erratic map generation values from spawning the player character on top of or adjacent to the exit threshold, an anti-cheese mechanism locks positions on opposite boundaries of the map array. The player character is anchored at coordinate location (2,2), while the exit hatch is permanently fixed at the absolute furthest margin boundary (Map Size - 2, Map Size - 2).
## AI Tracking Logic
The Rogue Sentinel operates on an eighty-five percent tracking probability algorithm per turn cycle. When a valid step event occurs, a randomized integer check validates the tracking state:

if (( RANDOM % 100 < 85 )); then
    # Calculates relative difference and adjusts coordinate paths sequentiallyfi

If the probability checks clear, the entity executes a step along the horizontal or vertical index path that minimizes the spatial distance gap, provided the destination index is not a solid wall object.
------------------------------
## Progression and System Scale
The game calculates map sizes and difficulty settings automatically based on the user's level choices:

* Tier A (Levels 1–5): Documented as "Simple and easy." Map dimensions range from a base size of 34×34 up to 50×50.
* Tier B (Levels 6–10): Documented as "A little hard." Grid parameters grow continuously to offer tighter navigation paths.
* Custom Tier: Allows the input of manual range fields. The layout engine features a rigid hard-coded boundary cap of 100,000 layers, with map grid growth clamped at a maximum boundary ceiling of 150×150 tiles to prevent memory array overflows inside the shell process.

------------------------------
## Development and Version History## Version 1.0.0
Initial core build featuring standard procedural path carving routines, fixed map structures, and manual execution loops.
## Version 1.2.0 (The Bezel Update)
Graphic layout rewrite replacing basic text string boundaries with unified line-art framing bezels (┏━━━━┓). This version split the base game into explicit selection pathways (Tier A and Tier B) and introduced native integration with the GitHub command-line toolkit (gh) for script environment deployments.
## Version 1.3.0
The primary feature patch introducing the full gameplay loop expansion. It integrated the active tracking behavior rules for the Rogue Sentinel sprite, implemented coordinate items (Keycard/Gate locks), added an in-game step-tracking performance log within the interface margin bezel, and established the 100,000 maximum level ceiling framework.
<img width="720" height="1608" alt="1000057759" src="https://github.com/user-attachments/assets/2d4362ad-19db-4f8a-b64c-85bf09cc2675" />
<img width="720" height="1608" alt="1000057759" src="https://github.com/user-attachments/assets/cbe976e6-b52d-406b-a19a-717ae6fdbda6" />
<img width="720" height="1608" alt="1000057760" src="https://github.com/user-attachments/assets/6a6189cb-7ecc-4fb2-9f94-e543cbcefb09" />
