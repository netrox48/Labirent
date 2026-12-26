# Maze Game

A third-person 3D maze game developed in **Unreal Engine (Blueprints)**, challenging players to escape foggy, dimly lit corridors before a countdown timer runs out while overcoming traps, obstacles, and branching doors.

## Gameplay Video

- **YouTube:** [Watch Gameplay on YouTube](https://www.youtube.com/watch?v=sknofwdJV9A)
- **Portfolio (All Projects):** https://netrox48.github.io/Berat-Portfolyo/

## Features & Mechanics

- **Countdown, Health & Coin HUD:** Tracks a 90-second countdown (`Time`), player health bar (`Health`), and collected score (`COINS`), displaying the final completion time upon reaching the exit (e.g., `You Finished The Maze in 69.6 Seconds`).
- **Traps & Obstacles:** Features timed pop-up floor spike traps and swinging/rotating block obstacles blocking stone-tiled corridors.
- **Doors, Triggers & Navigation:** Includes floor trigger plates, color-coded passage sections (green, red, purple), and labeled doors such as `Time Door`, `Bonus Door`, and a `NoTrap` path marker.
- **Collectibles:** Floating pickups (cones, glowing cubes, and spheres) placed along maze paths and bonus routes.
- **Dynamic Flashlight & Atmosphere:** Dimly lit, misty maze environment navigated with a character-attached spotlight/flashlight.
- **Win / Fail States:** Includes reaching the glowing exit gateway to win, health-depletion defeat, and time-out states.

*Note: Collision debug traces and prototype screen messages are visible in the preview build.*
