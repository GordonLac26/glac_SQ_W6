# Week 6 Example 2 — Free Roam Top-Down with Boss Battle

## Setup and Interaction Instructions

To run the sketch locally, open `index.html` in Google Chrome using Live Server.

**Controls:**

- Move: WASD
- Shoot: Spacebar (shoots in the direction you last moved)
- B: Skip to boss fight (testing only)
- Restart: R (after win or game over)

Explore the world, survive enemy waves as you move north, then enter the glowing boss zone to fight the giant orange blob. Watch the minimap to track enemies off screen.

**Adding Your Own Sounds**

1. Add your sound files to `assets/sounds/`
2. In `preload()`, uncomment the `loadSound()` lines and update the file paths
3. Uncomment the `play()` or `loop()` calls in the relevant functions — there are hooks for the boss music transition too

**Editing the Waves and Boss**
Open `data/enemies.json` to change when waves spawn, how many enemies appear, their speed, and the boss stats. Each wave has a `spawnAt` world Y value — lower values trigger later since the player starts at the bottom of the world.

**Opening the Chrome Console**

- **Windows:** Press `F12` or `Ctrl + Shift + J`, then click the **Console** tab
- **Mac:** Press `Cmd + Option + J`

## Assets

| File                                     | Source                         |
| ---------------------------------------- | ------------------------------ |
| `assets/sounds/playerHurt.mp3` [1]       | Hurt SFX — pixabay.com         |
| `assets/sounds/gunshot.mp3` [2]          | gunshot SFX — pixabay.com      |
| `assets/sounds/background_music.mp3` [3] | background music — pixabay.com |
| `assets/images/character.png` [4]        | character art — pixabay.com    |

[1] freesound_community, "Ow,” Pixabay. [Online]. Available: https://pixabay.com/sound-effects/people-ow-81645/. Accessed: Jun. 18, 2026.

[2] “Film Special Effects Bullet Hit Metal,” Pixabay. [Online]. Available: https://pixabay.com/sound-effects/film-special-effects-bullet-hit-metal-84818/. Accessed: Jun. 18, 2026.

[3] “Musical Football Football Soccer Game Music 08 Second,” Pixabay. [Online]. Available: https://pixabay.com/sound-effects/musical-football-football-soccer-game-music-08-second-490554/. Accessed: Jun. 18, 2026.

[4] “Man Stand Still Semi Flat RGB Color Vector Illustration,” iStock. [Online]. Available: https://www.istockphoto.com/vector/man-stand-still-semi-flat-rgb-color-vector-illustration-gm1256522274-367937427. Accessed: Jun. 18, 2026.

## References

N/A
