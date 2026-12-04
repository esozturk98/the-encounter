# The Encounter

A fast-paced, atmospheric reflex and survival mini-game built in Scratch. Navigate a pitch-black concert stage using only a flashlight beam to spot and stop Corey before he reaches the center speaker.

## Gameplay & Mechanics

- **Objective:** Protect the stage speaker by locating and catching Corey in the dark before he makes contact.
- **Flashlight Tracking (`Light`):** The spotlight follows the cursor smoothly across the darkened stage, limiting visibility to a narrow radius.
- **Dynamic Difficulty Scaling:** As your score increases, Corey moves faster using the formula:
  $$\text{Speed} = 1 + \frac{\text{Score}}{5}$$
- **360° Multi-Directional Spawning:** After each catch or hit, Corey respawns randomly from any of the four screen edges (left, right, top, or bottom), preventing predictable movement patterns.
- **Health & Game Over System:** You start with `3` Health points. Each time Corey reaches the speaker, you lose `1` Health point. Reaching `0` triggers the end-game sequence and halts all scripts.

## Technical Highlights

- **Custom Parameterized Block (`respawn_at_x`):** Implements abstraction by consolidating multi-directional edge-spawning logic into a reusable custom block with coordinate input parameters.
- **State & Variable Management:** Tracks real-time `Score` and `Health` across independent sprite scripts (`Light`, `Speaker`, `Corey`) and background audio loops on the `Stage`.
- **Event-Driven Collision & Proximity Detection:** Combines distance-based flashlight detection (`distance to mouse-pointer < 50`) with sprite collision triggers (`touching Speaker?`).

## Controls

- **Mouse Movement:** Move the flashlight beam across the stage to catch Corey.

## How to Run

1. Download `The Encounter.sb3` from this repository.
2. Go to [scratch.mit.edu](https://scratch.mit.edu/) and click **Create**.
3. Select **File > Load from your computer** and choose `The Encounter.sb3`.
4. Click the **Green Flag** to start playing.

## Credits

- **Music:** Slipknot (edited in Scratch Sound Editor)
- **Sprites & Stage Assets:** Custom concert stage backdrop, speaker, and Corey Taylor character sprite
