---
title: 'Five Forks, a tiny bot studio that builds five paper gliders at once'
description: 'Run a studio of five little builder bots. Each sprint they build their own take on a paper glider, you nudge, clone or scrap the versions, send 200 tester drones at them and keep the best. Built with TypeScript and playable in your browser.'
pubDate: '2026-12-13T19:00-06:00'
heroImage: '../../assets/five-forks.png'
heroImageAlt: 'A swarm test in Five Forks: colored ghost trails from 200 tester drones fan out across a sky panel toward the 30 m target line, above five little builder bots at their workbenches, each with a paper glider on a stand, while Dot, the tiny yellow bot, blinks its head light and the cipher pad waits in the corner'
---

Why build one version when you can build five? In **Five Forks**, you run a tiny studio of five builder bots. Every sprint, each bot builds its own take on a paper glider. You tweak the versions, send a swarm of tester drones at them and keep the best one, until a design meets the client's spec before your Compute runs out. Like [Sore Winner](/blog/sore-winner/), it runs in your browser on a computer or a phone, and the art, music and sound are all made in code and original.

**[Play Five Forks](https://mikenev.github.io/five-forks/)** · [Source on GitHub](https://github.com/mikenev/five-forks)

## The game

Each contract gives you a spec, like "average flight at least 30 m, crash rate at most 20%," plus 100 Compute and six sprints. Every glider has four dials: wingspan, weight, nose angle and tail size. Each sprint goes the same way:

- **Build:** each bot mutates the current best design in its own style. Tally is careful, Moss is bold, Quill copies whatever scored best, Juniper does the opposite of your last change, and Dot is a dreamer who re-rolls things completely.
- **Direct:** spend Compute to **Nudge** a dial, **Clone** a good version into another slot, **Scrap** a bad one, or call a **Board Meeting** to cheer everyone up. Moods matter: a Distracted bot makes wilder changes, and an Inspired one builds a little better.
- **Run Swarm:** 200 tester drones fly every glider through randomized wind, and you watch the ghost trails fan out before the results come in.
- **Keep the Best:** pick a winner. It becomes the parent design for the next sprint.

Every so often, one bot's head light starts blinking a little dot-and-dash code. Match it on the cipher card, tap it out on the pad, and you get +15 Compute and a word from the bot about what it really wanted. Ignore it for too long and the bot wanders off to look at clouds for a sprint.

![The studio during the Direct phase: five bot cards with their glider stats, Dot's head light blinking, and the cipher card listing HI, OUT, WHY, HELP, BORED and SNACK with their dot-and-dash codes](../../assets/five-forks-blink.png)

There are three contracts: the Park Kite Club wants a glider that goes far, Hillside Fair adds a headwind, and Lighthouse Mail needs gliders that land in a 55 to 70 m target zone in gusty, shifting wind. Finish with Compute left over to earn more stars. Your progress saves in your browser.

## Controls

| Action | Keyboard / mouse | Touch |
| :-- | :-- | :-- |
| Pick a bot | 1–5, or click its card | Tap its card |
| Pick and nudge a dial | Arrow keys, or click − / + | Tap − / + |
| Clone / Scrap / Meeting | C then 1–5, X, M, or the buttons | Long-press a card, or the buttons |
| Run Swarm / Keep | Space or Enter | Tap the button |
| Blink code | . and -, then Enter | Tap the pad |
| Pause | Esc or P | Tap Pause |

![Five Forks on a phone in portrait, with the contract spec, Sprint 1 of 6 and 100 Compute at the top, the test sky below, and the bot cards stacked underneath](../../assets/five-forks-phone.png)

## How it was built

Antigravity built the game from my design doc, across six milestones: the flight sim, the sprint loop, the bots and blinks, contracts and saves, art and audio, and the release build. It ran its own QA against the design doc's test plan, including a balance script that plays each contract 200 times to make sure a sensible player wins and a random one usually doesn't.

Build five, test them all, keep the best.
