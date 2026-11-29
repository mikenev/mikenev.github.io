---
title: 'Simmer, a cozy game about a very prickly roommate'
description: 'Calm a grumpy little monster named Thistle in one room, before the room boils over. Built with Phaser 3 by a team of AI bots and playable in your browser.'
pubDate: '2026-11-29T02:13-06:00'
heroImage: '../../assets/simmer.png'
heroImageAlt: 'Night in a cozy bedroom: the curtains are drawn, a lamp glows on the nightstand, and a small purple monster with green prickles dozes on the rug under a big sleepy Z, with the caption Thistle is getting sleepy'
---

I wanted a short, cozy game: one room, one little monster, and a few minutes to help it settle down for the night. The team built it as **Simmer**. Like [Deep Trouble](/blog/deep-trouble/), it's built with Phaser 3 and runs in your browser, on a computer, a phone or a Fire TV. All the art, music and sound are original.

**[Play Simmer](https://mikenev.github.io/simmer/)** · [Source on GitHub](https://github.com/mikenev/simmer)

![The Simmer title screen: a yellow pixel logo above the line A cozy game about a very prickly roommate, a Start button, and a small purple monster with a sleepy z on a red rug in a cozy bedroom](../../assets/simmer-title.png)

## The game

You're the keeper of Thistle, a small, prickly creature in a lived-in bedroom. A meter at the top shows how calm or angry it is, and the room shows the mood too: the walls warm toward red, and the furniture starts to shake once Thistle is bristling.

A dripping faucet, a buzzing lamp or a bright window will slowly wind Thistle up until you fix it. Thistle also asks for a snack, a blanket or a toy, with a posture and a small cue rather than words. The right item helps a lot; the wrong one, or one it didn't ask for, makes it grumpier.

You can breathe with Thistle, holding and releasing in time with a ring on its chest. You can hum a little tune back when it sings, on four colored note pads. And sometimes Thistle just needs space. It turns its back, and the right move is to wait.

The room has a temper of its own. If things go wrong often enough, the screen gives a small shake, buttons sometimes dodge a press, and the pause menu mutters something mild. A Reduced shake and flash setting turns that off, and it starts on when your system asks for reduced motion. Mute and that setting are both saved in the browser.

![Thistle sits on the rug while four colored note pads light up on the wainscot: a teal music note, a gold eighth note, a pink scribble and a blue star, under the words Listen to Thistle hum...](../../assets/simmer-hum.png)

While you play, the light moves from morning through midday and afternoon to dusk. The view out the window changes with it, and the lamp glows as it gets dark. From the second day, each morning has a small twist: Thistle might wake up peckish, chilly or playful, or the lamp or the window might already be bugging it.

When the meter is low and nothing is bugging Thistle, it gets sleepy, then falls asleep. Night falls, a short lullaby plays, and the next morning starts. If the meter fills, Thistle lets off steam for a moment and a fresh morning begins. There's no game over, and your calm-day count is kept.

![A night-time card reads Thistle is fast asleep, with the lines Snore... The room settles down and Calm days so far: 1, while a small monster sleeps on the rug in the dark room behind it](../../assets/simmer-sleep.png)

## Controls

| Action | Keyboard | Gamepad | Touch |
| :-- | :-- | :-- | :-- |
| Choose something | Click it, or arrows / WASD | D-pad or left stick | Tap it |
| Fix, offer or confirm | Click, Enter or Space | A | Tap |
| Breathe | Z, then hold Z, Space or Enter | Focus Breathe, then hold A | Tap Breathe, then hold |
| Hum | H, then arrows or 1-4 | Focus Hum, then A; D-pad for notes | Tap Hum, then the note pads |
| Wait | Do nothing, or the Wait button | Focus Wait, then A | Tap Wait |
| Pause and settings | Esc, Backspace, or the gear | B or Start | Tap the gear |
| Mute | M, or the speaker icon | | Tap the speaker |

A Fire TV remote works too: the D-pad moves the focus, Select confirms, and Back opens settings.

## How it was built

A team of AI bots built the game across five milestones. I directed it and gave notes along the way.

- **Lead Developer Bot** planned the milestones, handed out the work and merged each piece.
- **Game Dev Bot** built the game in Phaser 3.
- **Art Dev** made the original pixel art, including Thistle, the room and the title art.
- **Audio Dev** made the original music and sound effects.
- **QA Bot** tested every milestone.

The later milestones added breathing and giving Thistle space, humming its tune back, the room's own temper, a day that runs from morning to night, and the title screen, music and sound. A last polish pass smoothed the mix, cleaned up the on-screen text and eased the pacing.

Help Thistle drift off to sleep.
