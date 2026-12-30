# NEON RUSH 🏎️

A 3D night-time car race through a neon city, in one HTML file. It was built with Claude and Three.js. The cars, city, textures and sounds are all generated in code, with no model, image or audio files.

### ▶ [Play the live demo](https://dvtechedu.com/projects/claude-ai-to-build-a-3d-racing-game-75kj75)

[![NEON RUSH gameplay](screenshot.jpg)](https://dvtechedu.com/projects/claude-ai-to-build-a-3d-racing-game-75kj75)

## Play

Play it in your browser from the [project page](https://dvtechedu.com/projects/claude-ai-to-build-a-3d-racing-game-75kj75), or download `index.html` and open it in Chrome, Edge or Firefox. You need an internet connection, because Three.js loads from a CDN, and a keyboard, because there are no touch controls.

Race five rivals over 3 km of highway. Save your nitro for the straights and cross the finish line first.

## Features

- Red sports car with spinning wheels, neon rims and underglow
- Five AI rivals that change lanes and react to your pace
- Four-lane highway with gentle curves and three glowing tunnels
- Neon skyscrapers, streetlights, billboards and road reflections
- Nitro boost with blue exhaust flames
- Smooth chase camera with speed effects
- Engine and wind sound, generated in code
- Speedometer, race position, distance and timer
- Countdown, victory and defeat screens

## Controls

| Key | Action |
|---|---|
| W or ↑ | Accelerate |
| S or ↓ | Brake |
| A / D or ← / → | Steer |
| Shift | Nitro |
| R | Restart |
| M | Sound on or off |
| Enter | Start the race |

## Build it yourself

The prompts used to make this game are a free PDF on the [project page](https://dvtechedu.com/projects/claude-ai-to-build-a-3d-racing-game-75kj75). Paste them into Claude one at a time, in order, in the same chat.

If the game feels slow, open `index.html` in a text editor and change `128` to `64` in both `WebGLCubeRenderTarget(128,RTO)` calls.

## Credits

Made by DV Tech Education: [dvtechedu.com](https://dvtechedu.com)

Built with [Three.js](https://threejs.org) and Claude.
