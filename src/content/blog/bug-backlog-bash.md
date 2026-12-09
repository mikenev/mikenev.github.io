---
title: 'Bug Backlog Bash, a bullet heaven in an AI game studio'
description: 'Play the Director of an AI game studio and auto-fire studio tools at swarms of bugs, until you ship the build at 8:00 or get buried in the backlog. Built with Phaser 3 and playable in your browser.'
pubDate: '2026-12-08T18:06-06:00'
heroImage: '../../assets/bug-backlog-bash.png'
heroImageAlt: 'A late-run fight in Bug Backlog Bash at 08:05: the Director, a small green monitor-headed bot, stands amid a swarm of bugs and floating damage numbers, with the large Release Blocker on the left, green Memory Leak mini-bosses above, the red Segmentation Fault mini-boss below, and the blue Infinite Loop on the lower right, on a dark terminal-green studio floor'
---

I wanted a bullet heaven with a twist only my studio has: the enemies are software bugs, and the weapons are the tools of my bot team. The result is **Bug Backlog Bash**. Like [Simmer](/blog/simmer/) and [Deep Trouble](/blog/deep-trouble/), it's built with Phaser 3 and runs in your browser, on a computer or a phone. The art, music and sound are all made in code, and they're original.

**[Play Bug Backlog Bash](https://mikenev.github.io/bug-backlog-bash/)** · [Source on GitHub](https://github.com/mikenev/bug-backlog-bash)

## The game

You're the Director, a small bot with a round monitor head and a clipboard cape, on the studio floor: a dark terminal-green grid with desks, monitors and sticky-note walls. Bugs crawl in from the edges of the floor. You only move and dodge. Your studio tools fire on their own.

On the title screen you pick one of three starting tools:

- **Code Brackets** (Game Dev Bot) fires `{ }` projectiles at the nearest bug, and they pierce at higher levels.
- **Palette Swirl** (Art Dev) sends colored paint orbs circling around you that damage bugs on contact.
- **Soundwave Pulse** (Audio Dev) sends out an expanding ring that damages and knocks back nearby bugs.

Killed bugs drop log lines, the game's XP gems. Walk over them to level up. Each level pauses the game and offers three upgrade cards: a new tool, a tool level-up or a passive like the Coffee Mug, the Second Monitor, Noise-Cancelling Headphones or a Rubber Duck. You get one reroll per level. Get a tool to level 5 and its paired passive to level 3, and a gold fourth card offers its shipped form: Recursive Refactor, Masterpiece or Drop the Beat.

![The level-up screen: three cards offer Coffee Mug, Test Coverage and Rubber Duck, with a Reroll button below](../../assets/bug-backlog-bash-levelup.png)

Every minute the bugs come faster and a new kind joins: Null Pointers, fast Off-by-Ones, zigzagging Race Conditions and Merge Conflicts, which split into two Merge Fragments when you close them. Every two minutes a mini-boss from the QA log arrives: Memory Leak at 2:00, which leaves slowing puddles, Infinite Loop at 4:00, which circles you and summons Off-by-Ones, and Segmentation Fault at 6:00. Bosses drop Hotfix Chests that raise a random tool or passive by a level. Rare studio pickups help in a pinch: a Rubber Duck clears the regular bugs on screen, Studio Coffee speeds you up for a few seconds, and a Git Commit pulls in every log line on the map.

At 8:00 the final boss, the Release Blocker, shows up. It has three phases: it summons Memory Leak copies, then fires rings of error-message shots. Beat it and you see "BUILD SHIPPED!" If your health hits 0 first, it's "BUILD BROKEN: stack trace". Either way, a QA-style report card shows your time survived, bugs closed, level reached and build version, and your best run is saved in the browser.

![The win screen: a green-bordered card reads BUILD SHIPPED! (v1.0) above a QA report card showing time survived 08:05, 129 bugs closed, level 13 reached and build version v1.0.0-shipped, with Restart and Title buttons](../../assets/bug-backlog-bash-shipped.png)

## Controls

| Action | Keyboard / mouse | Touch |
| :-- | :-- | :-- |
| Move | WASD or arrow keys | Touch the left half of the screen and drag |
| Start a run | Enter, Space, or the Start Run button | Tap Start Run |
| Choose an upgrade | Click a card, or press 1, 2, 3 (or 4 for an evolution) | Tap a card |
| Reroll upgrade choices (once per level) | R, or the Reroll button | Tap Reroll |
| Pause | Esc, P, or the pause icon | Tap the pause icon |
| Mute | M, or the speaker icon | Tap the speaker icon |
| Restart after a run | Enter, or the Restart button | Tap Restart |

Phones play in landscape only, and a "rotate your device" prompt shows in portrait. The game pauses when you switch tabs or apps.

## How it was built

Antigravity built the game in one day from my design doc, across three milestones: the core loop, then the content and systems, then the final boss, polish and audio. I directed it and gave notes along the way.

- **M1: Core loop.** The Director moves, Code Brackets auto-fires, Null Pointers chase, log lines level you up, and the run ends when your health hits 0.
- **M2: Content and systems.** All three tools and the passives at five levels each, all four bug types, the full 8-minute wave timeline, the three mini-bosses and the studio pickups.
- **M3: Final boss, polish and audio.** The Release Blocker with its three phases, the win and lose screens and report card, the evolutions, an original chiptune-style music loop and sound effects made with Web Audio, and touch polish.

Survive eight minutes and ship the build.
