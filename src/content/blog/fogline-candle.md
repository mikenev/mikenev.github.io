---
title: 'Fogline Candle, a vertical climber racing the rising fog'
description: 'Guide Wick, a small candle-headed sprite, up a crumbling floating tower of platforms before the rising fog catches up, and grab lanterns to push the fog back. Built with Canvas 2D and TypeScript and playable in your browser.'
pubDate: '2026-12-10T19:01-06:00'
heroImage: '../../assets/fogline-candle.png'
heroImageAlt: 'A mid-run climb in Fogline Candle at 24 m in the Garden band: Wick, a small cream-colored sprite with a candle-flame head, stands on a platform just above the lavender fog rising from below, with a lantern on a ledge to the left, embers scattered between platforms and a +10 pickup popup'
---

I wanted a short, bright climbing game where the pressure comes from below. In **Fogline Candle**, you hop up a floating tower of platforms while a lavender fog rises after you, speeding up as you climb. Grab a lantern and the fog drops back. Like [Bug Backlog Bash](/blog/bug-backlog-bash/), it runs in your browser, on a computer or a phone. The art, music and sound are all made in code, and they're original.

**[Play Fogline Candle](https://mikenev.github.io/fogline-candle/)** · [Source on GitHub](https://github.com/mikenev/fogline-candle)

## The game

You play Wick, a small round sprite with a flickering candle flame for a head. The run starts on the ground platform with the fog 4 m below. From there it's all upward: jump from platform to platform, and if you walk off one side of the screen you come out the other. Jumps have a little coyote time and jump buffering, and holding jump goes higher, so the controls stay forgiving on touch.

The fog is the clock. It rises slowly at first, speeds up over time, and hurries to catch up if you pull far ahead. When the fog gets close, the screen tints and the sound muffles. If it reaches Wick's feet, the run ends with "Swallowed by the Fog".

Two kinds of pickups float between the platforms:

- **Lanterns** push the fog down 5 m and pause it for half a second.
- **Embers** add to your score. Your score is your height in meters times 10, plus embers.

Not every platform is safe. Stone platforms are solid, cracked ones crumble shortly after you land, movers slide back and forth, spring-flower bouncers launch you high, and clouds vanish a moment after you stand on them. The tower is built from 48 hand-made chunks that are shuffled with a seed, and every jump is checked to be reachable. The seed is shown on the results screen, and you can copy a link to share it.

As you climb, the scenery changes through four height bands: the dusk-green Garden, the amber Belfry, the rainy indigo Stormdeck and the starry night of Starspire. Banners mark 30, 70, 120 and 200 m, and reaching a new best height at those marks unlocks cosmetic flame colors for Wick.

![The Starspire band at 138 m: Wick stands on a cracked platform under a night sky with stars and an aurora, a lantern glows on the right, a bouncer sits on a lower ledge, the fog laps at the bottom, and a banner reads 120 M — STARSPIRE, New Flame Unlocked: Violet Star!](../../assets/fogline-candle-starspire.png)

There are two modes. **Endless** keeps going until the fog catches you. **Summit** ends at the 200 m Summit bell, and ringing it shows "You rang the bell!" with your time.

## Controls

| Action | Keyboard / mouse | Touch |
| :-- | :-- | :-- |
| Move left / right | A/D or arrow keys | Left/right buttons at the bottom left |
| Jump (hold for higher) | Space, W, up arrow, or left click | Jump button at the bottom right |
| Pause | Esc, P, or the pause icon | Tap the pause icon |
| Mute | M, or the music icon | Tap the music icon |
| Start / retry | Enter, Space, or the button | Tap the button |

On touch screens, the on-screen buttons appear after your first touch, and you can move and jump at the same time. The game pauses when you switch tabs or apps. Add `?record=1` to the URL for a clean capture view with a small timer and no touch buttons.

![Fogline Candle on a phone in portrait: the Garden band with Wick on the ground platform, embers above, fog at the bottom, and the left, right and Jump touch buttons along the bottom](../../assets/fogline-candle-phone.png)

## How it was built

Antigravity built the game from my design doc, across six milestones: movement, the tower and fog, pickups and score, platforms and bands, touch and audio, and the ship build. I directed it and gave notes along the way. It ran its own QA against the design doc's test plan, including an automated check that the tower is reachable across 1,000 seeds.

Climb fast, grab the lanterns, and stay above the fog.
