---
title: 'Decoy Arcade, a tower defense where the towers are retro arcade cabinets'
description: 'Run security for a tiny cloud company. Rogue AI agents are crawling through your server room toward the data vault, and your only defense is planting irresistible retro arcade cabinets in their path. Built with TypeScript and playable in your browser.'
pubDate: '2026-12-16T19:00-06:00'
heroImage: '../../assets/decoy-arcade.png'
heroImageAlt: 'Wave 7 in Decoy Arcade: rogue AI agents, small glowing drones with colored focus rings, crowd the S-shaped server-room path from the Ingress port toward the glowing Vault, while several sit on stools playing Block Drop, Star Volley and Crypt cabinets lined along the first bend, with a High Score Board in the middle'
---

What do you do when the intruders would rather play games than steal your data? In **Decoy Arcade**, you run security for a tiny cloud company. Rogue AI agents crawl through your server room toward the Data Vault, and your only defense is to plant irresistible retro arcade cabinets along their path, then watch them get hopelessly hooked. Nobody gets shot. Agents just get distracted until their session times out. Like [Five Forks](/blog/five-forks/), it runs in your browser on a computer or a phone, and the art, music and sound are all made in code and original.

**[Play Decoy Arcade](https://mikenev.github.io/decoy-arcade/)** · [Source on GitHub](https://github.com/mikenev/decoy-arcade)

## The game

Between waves you spend Intel to place or upgrade cabinets on the open floor tiles next to the path. When the wave starts, agents spawn at the Ingress port and follow the S-shaped path toward the Vault. When an agent wanders into a cabinet's lure radius, it rolls to see whether it gets hooked: the cabinet's Appeal times the agent's Curiosity. Hooked agents walk over, sit on a stool and play, and every second they play earns you Intel. Each agent also has a session timer. If it runs out while the agent is glued to a cabinet, the agent times out and you get a catch bonus.

There are four cabinets:

- **Block Drop:** a cheap all-rounder.
- **Star Volley:** costs more but reaches farther.
- **Endless Crypt:** short reach, but very sticky. Agents stay on its unwinnable level for a long time.
- **High Score Board:** not playable itself, but it makes nearby cabinets more appealing.

![The build phase before Wave 1: Crypt is selected in the cabinet tray, its lure radius is shown as a ring on the grid, and other cabinets line the first bend of the path beside a High Score Board](../../assets/decoy-arcade-build.png)

Each agent has a Focus meter that drains while it plays. When Focus hits zero, the agent gets bored, wanders off with a little "zzz," and won't fall for that cabinet again. A failed hook roll works the same way. Scouts are fast and very curious, Crawlers are steady, and Reasoners are slow and skeptical, getting bored faster on cabinets they've already seen.

If an agent reaches the Vault, it takes some of your Data Integrity. Survive all 10 waves with integrity left and the Vault is secured, with up to three stars depending on how much you kept. After each wave, an incident report card tells you how many agents you caught and shares a funny stat, like the agent that spent the longest on a single cabinet.

## Controls

| Action | Keyboard / mouse | Touch |
| :-- | :-- | :-- |
| Pick a cabinet | 1–4, or click its card | Tap its card |
| Place a cabinet | Click a tile | Tap a tile, then tap ✔ to confirm |
| Upgrade / sell | U / S, or the popup buttons | Popup buttons |
| Start wave | Space, or the Start Wave button | Tap Start Wave |
| Fast-forward | F, or the speed button | Tap the speed button |
| Pause | Esc, P, or the pause button | Tap Pause |

![Decoy Arcade on a phone in portrait: Wave 6 is cleared, agents cluster along the top of the path near a row of cabinets, and the cabinet tray sits below the grid](../../assets/decoy-arcade-phone.png)

## How it was built

Antigravity built the game from my design doc, across five milestones: the grid and path, cabinets and hooking, waves and game flow, upgrades and controls, and art, audio and polish. It ran its own QA against the design doc's test plan, including a headless balance script that checks a defense with no cabinets loses early and a sensible layout clears all 10 waves.

Plant the cabinets, watch the agents get hooked, and keep the Vault safe.
