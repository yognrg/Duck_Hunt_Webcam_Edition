# 🦆 Duck Hunt: Webcam Edition

A retro duck shooter you play with your bare hand. Point your index finger at the webcam to aim, then pinch to shoot.

### ▶ [Play it live](https://yogfolio.vercel.app/duck-hunt)

[![Shooting a duck, with the tracked hand shown in the webcam panel](docs/images/gameplay.png)](https://yogfolio.vercel.app/duck-hunt)

<sub>Screenshot taken with a simulated hand and a blank camera feed. In the real game, you see yourself in the top-right panel.</sub>

## Contents

- [How to play](#how-to-play)
- [Where the idea came from](#where-the-idea-came-from)
- [How I built it](#how-i-built-it)
- [How it works](#how-it-works)
- [Run it yourself](#run-it-yourself)
- [Known issues](#known-issues)

## How to play

You need a computer with a webcam, a modern browser and an internet connection.

1. **Open the [live game](https://yogfolio.vercel.app/duck-hunt)** and allow camera access when the browser asks.
2. **Wait for hand tracking to load.** The first visit takes a few seconds.
3. **Hold one hand up** so the camera can see all of it. Cyan lines appear over your hand in the top-right panel.
4. **Pick a duck speed** with the mouse: Slow, Normal or Fast. This is the only thing you need a mouse for.
5. **Pinch to start.**

![Start screen with the instructions and duck speed options](docs/images/start-screen.png)

### Controls

| Do this | To |
| --- | --- |
| ☝️ Point your index finger up and move your hand | Aim the crosshair |
| 🤏 Touch your thumb to your index finger | Shoot, start the game or go to the next round |
| ✋ Take your hand out of view | Pause after about a second |
| 👋 Bring your hand back | Resume |

The crosshair turns **cyan** when your hand is in a good pointing pose: index finger up, middle finger curled down. It is **red** otherwise.

### Rules

- There are **5 rounds** of **45 seconds**, with up to **10 ducks** and **20 bullets** in each.
- A duck is worth **100 × the round number**, so later rounds score more.
- Ducks get a little faster every round.
- Your best score is saved in your browser.

### Tips

- Face a light. Tracking struggles when the light is behind you.
- Sit far enough back that your whole hand stays in view, even when you aim at the edges.
- Bring your thumb to your finger, not your finger to your thumb. The crosshair follows your fingertip, so keeping it still keeps your aim.
- Open your fingers after each shot. Holding a pinch keeps firing and wastes bullets.

### If something goes wrong

| Problem | Try this |
| --- | --- |
| Stuck on "Initializing camera system" | Allow the camera in your browser's site settings, close other apps using it, then reload |
| Pinching does nothing on the start screen | Check for cyan lines over your hand. If there are none, improve the lighting or reload |
| No sound | Click one of the duck speed buttons before you start. Some browsers block sound until you click |

### Privacy

Hand tracking runs inside your browser. The game doesn't record your video or send it to a server.

## Where the idea came from

Duck Hunt on the NES let you point a plastic light gun at the TV. This project asks a simple question: **what if your hand was the gun?**

Webcams are everywhere, and hand tracking now runs in a browser tab, so the game needs no special controller. The original brief set three rules:

1. **Real camera input only.** No mouse aiming and no faked tracking.
2. **Keep the game retro.** Blocky ducks, blue sky, green grass and a dog that pops up between rounds.
3. **Let only the tracking feel futuristic.** That means the hand skeleton, the scan pulse and the floating camera panel.

The contrast between the 1980s look and the computer vision is the whole point.

## How I built it

I built it with AI coding tools: Replit Agent for the first versions, then Claude Code for fixes and deployment. I started from a written brief and improved it one step at a time.

| Step | What changed | Why |
| --- | --- | --- |
| 1. First version | Webcam, hand tracking and basic game | Prove that a hand could control it |
| 2. Mirroring | Flipped the tracking to match the selfie view | Moving right should move the crosshair right |
| 3. Stable game loop | Moved game state out of React state, added timed rounds | Stop the canvas from refreshing mid-game |
| 4. Better aim | Smoothing, movement prediction, bigger hitboxes and speed options | Make aiming by hand feel fair |
| 5. Limited ammo | 20 bullets per round and an ammo counter | Make each shot matter |
| 6. Auto-pause | The game pauses when your hand leaves the view | Losing tracking shouldn't cost you the round |
| 7. Promo video | A separate animated promo app | Show the idea quickly |
| 8. Hit detection fix | Shots now hit the closest duck, and stray shots no longer make ducks impossible to hit | Fix the most frustrating bug |
| 9. Deployment | Made the build work on Vercel | Let anyone play from a link |

### Built with

- **[MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)** for hand tracking
- **HTML Canvas** for the game graphics, all drawn in code
- **Web Audio API** for the sound effects, all generated in code
- **React, TypeScript, Vite and Tailwind CSS** for the app and menus
- **Framer Motion** for menu transitions

## How it works

```mermaid
flowchart LR
    A[Webcam] --> B[MediaPipe finds<br/>21 hand points]
    B --> C[Aim: wrist to<br/>index fingertip]
    B --> D[Pinch: thumb to<br/>index distance]
    C --> E[Mirror and smooth]
    E --> F[Crosshair]
    D --> G[Shoot]
    F --> H[Hit check]
    G --> H
    H --> I[Score, effects, sound]
```

- **Aiming:** the game draws a line from your wrist through your index fingertip and aims slightly past the tip. It then smooths the movement to reduce shaking.
- **Shooting:** a pinch counts when the gap between thumb and index finger is small compared with the size of your hand. That way it works near or far from the camera.
- **Hits:** if ducks overlap, the one closest to the crosshair is hit.

The whole game is in [`artifacts/duck-hunt/src/pages/Game.tsx`](artifacts/duck-hunt/src/pages/Game.tsx).

## Run it yourself

You need [Node.js 22](https://nodejs.org/) (22.12 or later) and [pnpm 10](https://pnpm.io/installation).

```bash
git clone https://github.com/yognrg/Duck_Hunt_Webcam_Edition.git
cd Duck_Hunt_Webcam_Edition
pnpm install
pnpm --filter @workspace/duck-hunt dev
```

Open <http://localhost:5173>. Use `localhost`, not your computer's IP address: browsers only allow the camera on `localhost` or HTTPS.

To make a production build:

```bash
pnpm --filter @workspace/duck-hunt build
```

The result goes to `artifacts/duck-hunt/dist/public`. [`vercel.json`](vercel.json) already has the settings for deploying to Vercel.

### Project layout

| Folder | Contents |
| --- | --- |
| `artifacts/duck-hunt` | The game |
| `artifacts/duck-hunt-promo` | The animated promo video |
| `artifacts/api-server`, `artifacts/mockup-sandbox`, `lib` | Starter code the game doesn't use |

## Known issues

- The round timer is hidden behind the score bar, and the round number is hidden behind the webcam panel.
- The tracking panel always shows "SCAN… 0%", even when tracking works. Look for the cyan lines instead.
- There is no error message if the camera is blocked or hand tracking fails to load.
- Every round ends with "CLEAR", whatever your score.
- Ducks fly faster on high refresh rate screens.
- `pnpm run build` at the top level fails on type errors. Use the game's own build command above.

## Credits

Created by **Yog**. Inspired by Nintendo's *Duck Hunt* (1984). This is an unofficial fan project, not affiliated with or endorsed by Nintendo.
