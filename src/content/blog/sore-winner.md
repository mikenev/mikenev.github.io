---
title: 'Sore Winner, classic board games against a robot who cheats'
description: 'Play Tic-Tac-Toe and Drop Four against Rex, a smug little tabletop robot who cheats more the better you play. Spot the tell, hit OBJECTION! and beat him fair and square. Built with TypeScript and playable in your browser.'
pubDate: '2026-12-12T19:00-06:00'
heroImage: '../../assets/sore-winner.png'
heroImageAlt: 'A Drop Four match in Sore Winner against Pro Rex: Rex, a cream-colored toaster-sized robot with a very smug LED face, watches from the right panel while a magenta streak on the board shows he just slid one of his coral pieces, and the big red OBJECTION! button waits in the bottom-right corner'
---

Some opponents can't just win. In **Sore Winner**, you play quick rounds of Tic-Tac-Toe and Drop Four against Rex, a smug little tabletop robot. The better you play, the more he cheats. You can't stop him from trying, but you can catch him at it. Like [Fogline Candle](/blog/fogline-candle/), it runs in your browser on a computer or a phone, and the art, music and sound are all made in code and original.

**[Play Sore Winner](https://mikenev.github.io/sore-winner/)** · [Source on GitHub](https://github.com/mikenev/sore-winner)

## The game

Most turns, Rex plays a normal move. But he gets smugger as you do well: block his wins, set up your own lines, take a round, and his LED face goes from neutral to a smirk to very smug. Once he's smug enough, he starts cheating:

- **Double Move:** he sneaks in a second mark.
- **Eraser:** one of your marks disappears, leaving a faint smudge.
- **Swap:** one of your marks flickers and turns into his.
- **Slide:** in Drop Four, he nudges a piece into another column, leaving a streak.

Every cheat leaves a magenta tell for a second or two. Hit **OBJECTION!** in time, pick the suspect cell, and the board snaps back to exactly how it was. Rex gets a Strike and you earn a Gavel token. Three Strikes and he's disqualified, which wins you the match on the spot. But object when he didn't cheat and you lose a token, and he gets even smugger. Miss a cheat and it sticks, and Rex files one of his Rex Reports, a comic little card explaining why everything is extremely normal.

![Caught! In a Tic-Tac-Toe match, the banner reads CAUGHT! Swap reversed! Strike 1/3 (+150), and Rookie Rex looks shocked with zig-zag lines around his head](../../assets/sore-winner-caught.png)

The ladder is four best-of-three matches: Tic-Tac-Toe and Drop Four against Rookie Rex, then both again against Pro Rex, who thinks further ahead and gives you less time to object. Your progress saves in your browser, and cleared matches open up in Free Play.

## Controls

| Action | Keyboard / mouse | Touch |
| :-- | :-- | :-- |
| Place a mark / drop a piece | Click, or arrow keys + Enter/Space | Tap |
| OBJECTION! | O, or the red button | Tap the red button |
| Pick the suspect cell | Click it | Tap it |
| Pause | Esc, P, or the Pause button | Tap Pause |

![Sore Winner on a phone in portrait: a Tic-Tac-Toe match against Rookie Rex with the gavel tokens and strikes up top and the OBJECTION! button at the bottom right](../../assets/sore-winner-phone.png)

## How it was built

Antigravity built the game from my design doc, across five milestones: the rules and Rex's AI, the cheats and Objection system, the ladder and saves, art and audio, and the ship build. It ran its own QA against the design doc's test plan, including unit tests that check every cheat reverses exactly and that Rex's perfect Tic-Tac-Toe engine never loses.

Watch the board, trust your gut, and don't let him get away with it.
