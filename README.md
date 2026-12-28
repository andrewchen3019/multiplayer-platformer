# Multiplayer Platformer

A real-time multiplayer platformer that runs in the browser. Players share one randomly generated world, collect coins, buy upgrades and battle each other.

I wrote this project from scratch, without the use of AI agents. I drafted it in 2022 and completed it in 2024. The game engine is custom too: the physics, collisions, rendering and multiplayer sync are all my own plain JavaScript, with no existing engine or front-end framework. See [Project history](#project-history) for later changes.

![Two players on a platform, with chat and an event log at the side](docs/gameplay.jpg)

## Features

- **Shared world:** everyone who joins plays in the same randomly generated map of platforms, coins and spikes
- **Real-time multiplayer:** movement, shots and collected coins are sent to every player as they happen
- **Combat:** buy a gun, click to aim and shoot, and knock out opponents who start with five hearts
- **Store:** spend coins on speed, potions, revives, a gun and ammo
- **Chat and event log:** talk to other players and see every hit and death
- **Characters:** choose from eight skins

## Run it locally

You need [Node.js](https://nodejs.org) installed.

```bash
git clone https://github.com/andrewchen3019/multiplayer-platformer.git
cd multiplayer-platformer
npm install
node index.js
```

Open http://localhost:3000 in your browser. To play with a second player, open the same address in another window. Set the `PORT` environment variable to use a different port.

To enter the game, type a username and the Pledge of Allegiance shown on screen, then pick a skin. Use a different username for each player.

## Controls

| Action | Control |
| --- | --- |
| Move | Left and right arrow keys |
| Jump | Up arrow or space |
| Shoot (after buying the gun) | Click where you want to aim |
| Use a potion | Click the potion button at the top right of the game |
| Open the store | Click **Store** in the sidebar |

A revive is used automatically when you run out of hearts.

## How it works

The server generates the world when it starts and sends the same copy to every player who joins. After that, it only passes along changes.

Each browser runs its own physics and sends its position to the server 20 times a second. The server forwards it to the other players, whose browsers move that character smoothly toward the new position instead of jumping straight to it.

| File | Purpose |
| --- | --- |
| `index.js` | Web server, world generation and multiplayer events |
| `users.js` | List of connected players and their state |
| `public/main.js` | Physics, collisions, drawing, store, combat and chat |
| `public/index.html`, `public/style.css` | Page layout and styling |

Built with Node.js, Express, Socket.IO and the HTML5 Canvas API.

## Not finished yet

- **Bomb:** it can be bought and counts down, but the explosion currently crashes the server. Buying it also does not deduct any coins.
- **Bomb booster, teleporter, teleporter portals, assassin and assassination booster:** these are listed in the store but cannot be bought and have no effect.

## Possible improvements

- **Move by time, not by frame.** The physics advance once per frame, so the game runs twice as fast on a 120 Hz screen as on a 60 Hz one.
- **Let the server decide.** Each browser reports its own position and hits, and the server trusts it. Checking these on the server would prevent cheating.
- **Give every coin an ID.** Coins are identified by their place in a list, so two players collecting coins at the same moment could remove the wrong one.
- **Only load what is nearby.** Every browser checks every platform in the world on each frame. Splitting the world into regions would cut most of that work.

## Project history

- **2022:** first draft
- **2024:** completed the game, written from scratch without the use of AI agents
- **2025:** minor changes
- **December 2026:** small fix to shooting and a rewritten README, both done with AI assistance
