---
title: 'Deep Trouble: a 2D diving game built by a team of AI bots'
description: 'Dive from the harbor town of Brinehaven, hunt tide pearls, fly a seaplane bonus stage and take on Scarback. Built with Phaser 3 by a team of AI bots and playable in your browser.'
pubDate: '2026-11-18T16:56-06:00'
heroImage: '../../assets/deep-trouble.png'
heroImageAlt: 'A dive in Deep Trouble: Scarback, a large gray shark with slash scars and a notched dorsal fin, swims in from the left toward a small prone diver in the midwater, with hearts, an air meter and the Scarback health bar along the top'
---

I wanted a side-view diving game in the spirit of the classic NES shark-diving games. The team built it as **Deep Trouble**: you dive from the harbor town of Brinehaven, hunt tide pearls, and stay down long enough for Scarback to come looking for you. It's built with Phaser 3 and runs in your browser, on a computer, a phone or a Fire TV. All the art, music and sound are original.

**[Play Deep Trouble](https://mikenev.github.io/deep-trouble/)** · [Source on GitHub](https://github.com/mikenev/deep-trouble)

## The game

You swim with a spear gun, keeping an eye on your hearts and your air meter. Surface to refill the tank before it runs out. Jellyfish, barracuda, stingrays and crabs share the water with you. Creatures sometimes drop tide pearls, which sink, so you have to swim down and grab them. Pearls, upgrades and your best score are saved in the browser.

Spend those pearls at the Brinehaven port shop on a barbed spear tip, a bigger air tank, or the Remora, a yellow mini sub with torpedoes and an armored hull. Once you own the Remora you start each dive in it. If the hull gives out, you bail and finish the dive on your own.

![The Brinehaven port shop: a wooden shop on a pier under a red and white awning, with a shopkeeper at the counter, a red and white lighthouse on a bluff, and a menu offering a barbed spear tip, a bigger air tank and the Remora mini sub](../../assets/deep-trouble-shop.png)

Every so often a seaplane moors at the surface. Swim up to it for a short bonus flight, bombing jellyfish that float on the water. Every two hits earns a pearl.

![The bonus flight: a red seaplane flies left to right over a blue shipping lane toward pink jellyfish floating on the water, with green islands on the horizon and a timer in the corner](../../assets/deep-trouble-bonus.png)

Stay down for about a hundred seconds and Scarback arrives: a scarred shark with a notched fin and a torn tail. It circles, winds up and lunges. Spears chip away at it; torpedoes hit harder. Beat it for a big score and pearl bonus, then keep diving. It comes back tougher each time.

![The victory card: Scarback floats belly-up in dark blue water under the words Scarback is beaten, with bonuses of +500 score and +10 tide pearls](../../assets/deep-trouble-victory.png)

## Controls

| Action | Keyboard | Gamepad | Touch |
| :-- | :-- | :-- | :-- |
| Move | Arrows or WASD | Left stick or D-pad | On-screen stick |
| Fire / drop a bomb | Space or Z | A | FIRE button |
| Board, leave or dock | E | Y or X | SUB / DOCK button |
| Pause | Esc | Start | Pause button |
| Mute | M | | |

A Fire TV remote works too: Select fires or docks, Menu pauses, and Play/Pause boards or leaves the Remora, or pauses if there isn't one to board.

## How it was built

A team of AI bots built the game across four milestones. I directed it and gave notes along the way, including a clearer diver and stingrays with longer whip tails, so they didn't look like flying saucers.

- **Lead Developer Bot** planned the milestones, handed out the work and merged each piece.
- **Game Dev Bot** built the game in Phaser 3.
- **Art Dev** made the original pixel art, including Scarback, the seaplane and the shop.
- **Audio Dev** made the original music and sound effects.
- **QA Bot** tested every milestone.

The later milestones added tide pearls and the shop, the Remora, the seaplane bonus flight, the Scarback fight, and the title screen, music and sound.

Dive in and see how long you can stay down.
