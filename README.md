# Aurora · 3D World & Game Engine

Aurora is a real-time 3D world builder and game engine from KXNGDOM Studios. Sculpt terrain, build a city, connect game logic visually and press **Play** to step inside. Create on an Apple silicon Mac or in a WebGPU browser, then export a playable game for the web.

**[Download the Mac beta](https://github.com/preslife/aurora/releases/download/v0.2.4/Aurora-Beta-0.2.4-AppleSilicon.dmg)** · **[Open Web Studio](https://aurora-windward.vercel.app/try.html)** · [Explore the starter worlds](https://aurora-windward.vercel.app/) · [Release notes](https://github.com/preslife/aurora/releases/tag/v0.2.4)

[![Watch Worlds in Motion, the Aurora beta trailer. Chalk Gate changes from a wireframe into a sunlit stone arch.](media/worlds-in-motion.jpg)](https://aurora-windward.vercel.app/?trailer=1)

**[▶ Watch the trailer · 56 seconds](https://aurora-windward.vercel.app/?trailer=1)** · [Download the 1080p video](https://github.com/preslife/aurora/releases/download/v0.2.4/Aurora-Worlds-in-Motion.mp4)

Watch a castle rise on a wooded hill, see the streets of Addis Ababa become a taxi game and follow a quest from Aurora’s logic board into Windward. The film includes time-lapse builds, wireframe transitions and two additional projects, Bajaj and Knife Edge.

## Build your first world

1. Open Studio and choose **New world** on the web or **New** on Mac. Start with blank land or choose a landscape.
2. Use **Generate** to lay out hills and roads. Shape the ground with **Terrain**, then paint trees with **Plants**.
3. Add objects and characters. In **Logic**, connect an event to an action. Try making a door open when a player picks up a key.
4. Press **Play**. Use **WASD** to move, the mouse to look and **E** to interact. **Escape** opens the menu.
5. Return to editing and use **Export** to package your game for a static HTTPS host.

| | Mac beta 0.2.4 | Web Studio |
|---|---|---|
| Getting started | Apple silicon, macOS 15 or newer, 4 GB free | Desktop Chrome or Edge with WebGPU and hardware acceleration |
| Playing | Native Metal player with Smoothest and Richest lighting modes | WebGPU player with Balanced and High Detail |
| Building | Local Studio, project history, character workshop, model imports and 51 included movements | Blank land, six landscape presets, 119 built-in pieces, terrain and vegetation, game logic and game ZIP export |
| Saving | Separate library in your user folder | Local to this site and browser profile |

The two libraries are independent. Clearing site data deletes browser projects. Keep a copy of exported games before switching browsers.

## Install on Mac

Open the [signed and notarised disk image](https://github.com/preslife/aurora/releases/download/v0.2.4/Aurora-Beta-0.2.4-AppleSilicon.dmg) (726 MiB). Drag **Aurora Beta** into **Applications**, eject the disk image and open the app. Let the first launch finish creating the local library. Use desktop Chrome for Studio. [Quick start](Quick%20Start.txt) · [SHA-256](SHA256SUMS.txt)

## Explore

[![Forest Glade, captured in Aurora's native Mac player](media/forest-glade.png)](https://aurora-windward.vercel.app/#forest)

| [Chalk Gate](https://aurora-windward.vercel.app/#coast) | [The Lamps of Windward](https://aurora-windward.vercel.app/#windward) |
|---|---|
| [![Sea arch in the Mac player](media/chalk-gate.png)](https://aurora-windward.vercel.app/#coast) | [![Walking towards Elias in the browser game](media/windward.jpg)](https://aurora-windward.vercel.app/#windward) |
| Walk the coast and watch the light change across the water. | Find Elias by the fire, then relight five lamps before dark. |

## Beta feedback

Report a problem in [Issues](https://github.com/preslife/aurora/issues). Include your device, OS, browser or app version, world and the steps to reproduce it. Check screenshots for private information before uploading. Dense foliage, reflections and clothing during hard landings are still being refined. Frame rate depends on the scene and device.

This repository distributes Aurora releases and documentation. The engine source is private. GitHub's automatic source archives contain these public files only. [Terms](LICENSE.txt) · [Asset and software credits](Credits.txt)
