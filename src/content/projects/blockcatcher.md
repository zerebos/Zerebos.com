---
order: 4
title: Block Catcher
blurb: A tiny arcade game about catching falling blocks.
icon: ../../assets/projects/icons/blockcatcher.png
repo:  zerebos/BlockCatcher
website: https://zerebos.github.io/BlockCatcher/
websiteLabel: Play the demo
banner: ../../assets/projects/images/blockcatcher.png
tags: ["typescript", "webgl", "bun"]
---

You get a paddle, sixty seconds, and a steady rain of colored blocks. Pink blocks are big, slow, and worth 1 point. Purple ones are worth 5. The small, fast cyan blocks are worth 25. Reach 500 points before the clock runs out and you win. The arrow keys move the paddle, and space starts and pauses the game.

That's it. That's the *whole* game.

## Where it started

A few of us built Block Catcher in 2016 for a graduate-level computer graphics class. We used plain WebGL and the helper libraries from the course. The paddle was green, the blocks were red, blue, and white, and you only needed 250 points to win. Each block type had its own fragment shader, and we used a translation matrix in the vertex shader to move everything around.

It got one patch in 2018 to fix a jittery paddle and a bug that made the screen flicker every time you caught a block. Then it sat untouched for five years.

## Why I keep coming back to it

It turns out a tiny game I finished years ago is a great place to try out new tools. If an experiment goes sideways, the worst I've done is break Block Catcher.

In 2023 I converted the loose scripts and prototypes to classes, set up webpack and linting, and started deploying to GitHub Pages with GitHub Actions. Around the same time I dug up a [JavaFX version](https://github.com/zerebos/BlockCatcherFX) from my college days, which lives in its own repo.

In 2025 I moved the whole thing to TypeScript and [Bun](https://bun.sh) and started writing tests. I also gave it the neon look it has now and added sound effects, a volume slider, and the ability to pause. After tweaking how often the blocks spawn, I bumped the score you need to win up to 500.

In 2026 I added a local leaderboard. I gave it a small provider interface so if I ever want a global leaderboard, I can swap it in without touching the game itself.

## How it's built

I still use plain WebGL, though these days one pair of shaders handles everything. The game builds each block's vertex buffer when it spawns. After that, moving it is just a matter of updating its position uniforms.

The blocks themselves get reused. When you catch one or it falls off the screen, it goes back into a pool. That saves the garbage collector some work mid-game.

The game doesn't even need any audio files. I use the Web Audio API to generate a little square-wave blip when you catch a block. The more points it's worth, the higher the pitch, so catching a cyan block sounds a lot more satisfying than catching a pink one.

A canvas game is tricky to make accessible to screen readers. I used ARIA live regions to announce the score, time remaining, and game status. The canvas can take keyboard focus and describes the controls, and the volume slider and leaderboard form have labels too.

Before every deploy, GitHub Actions runs the test suite using Bun's test runner and Happy DOM to stand in for the browser.

That's about ~150 tests all for a game where you... catch falling blocks. Worth it.
