# Rocket Arena 3D — Online 1 vs 1

A small browser-based car-soccer game with automatic online matchmaking.

## Features

- Automatic 1 vs 1 matchmaking.
- Blue and orange teams.
- Player car states are shared through Socket.IO.
- The first player in a match relays the shared ball, clock and score state.
- CPU practice mode remains available.
- Desktop and touch controls.

## Run locally

Requirements: Node.js 18 or newer.

```bash
npm install
npm start
```

Open <http://localhost:3000> in two separate browser sessions (for example, two devices or a normal and private window). In each session, open the game and press **JUGAR ONLINE 1 VS 1**. The match begins after the second player joins the queue.

## Deploy

This is a Node.js web service, not a static-only website. Deploy the entire repository, including `server.js`, `package.json`, `render.yaml`, and the `public/` folder.

On Render, create a **Blueprint** from the Git repository containing `render.yaml`, review it, and deploy. The service runs `npm install` and `npm start`; Render assigns the public URL when the deployment is ready.

## Notes

This is a learning-project multiplayer implementation. It synchronizes player transforms and relays the host player's ball and score state; it is not an authoritative anti-cheat physics server and does not reproduce Rocket League's proprietary physics engine. The client loads Three.js from its CDN, so players need an internet connection.
