# Kairo Rush

[Drive in Neo Tokyo](https://imim77.github.io/kairo-rush/)

## Play with friends

Open **Friends → Create room → Copy invite**. Send the link privately to up to three friends. Each guest opens the link and selects **Join room**. All players can explore the city and see one another on the map. The host can press **R** or choose **Start sprint** in the room to line everyone up for a five-gate race.

Keep the host tab open. Leaving as the host ends the room. New drivers can join between races. The race clock keeps going in menus. Online sprints use a clear course and drivers can pass through each other.

## Controls

| Key | Action |
| --- | --- |
| WASD or arrows | Accelerate, brake, reverse and steer |
| Space | Drift |
| R | Solo sprint or host a room sprint |
| X | Recover to a street or previous gate |
| C / G | Change camera or paint |
| T / J | Change weather or fly over the city |
| Tab / Esc | Map or pit menu |

On phones, use the on-screen controls. A WebGL 2 browser is required.

## Hosting and privacy

This repository contains the playable static build. Serve the root over HTTPS or use a local HTTP server for development. The game uses [PeerJS](https://peerjs.com/) for WebRTC connections. Multiplayer starts when you create or join a room. Connections may reveal network addresses to peers. Only share the invite with trusted friends. Some restrictive networks block WebRTC.

The host distributes car positions, paint, checkpoint progress and timing. Results are client-reported and intended for friendly racing. No game account or persistent multiplayer leaderboard is required.

Third-party notices are in the LICENSE.txt files.
