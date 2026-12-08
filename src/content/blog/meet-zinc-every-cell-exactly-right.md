---
title: "Meet Zinc: Every Cell, Exactly Right"
blurb: "Zinc 0.1.0 is out. It's a native Windows terminal built on WinUI 3 and libghostty, free and open source."
date: 2026-12-08
tags: ["zinc", "terminal", "windows", "open-source", "libghostty"]
bannerVideo: rsibKmu4XcA
---

A year ago, when I handed off BetterDiscord, I said not to be surprised if something weird, useful, or aggressively overengineered showed up from me. *This* is that thing.

Zinc is a native terminal for Windows. It's built with WinUI 3 on top of libghostty, the same core that powers Ghostty. Today it hits 0.1.0, its first stable release. It's free, and the code is open source on [GitHub](https://github.com/zerebos/zinc).

## Why I built it

Zinc originally started as an attempt to bring Ghostty to Windows and get the port upstreamed. But all official efforts to port to Windows [were eventually paused](https://github.com/ghostty-org/ghostty/discussions/2563#discussioncomment-18856338). Then, I realized that no terminal on Windows worked the way I wanted while also feeling at home on Windows. And after years of modern terminals on macOS and Linux, I figured, why not? So I set out to build one that feels native to Windows while still feeling modern. The first commit landed on September 25 after multiple rounds of prototyping. I showed it off to a few friends, and they were eager to get their hands on it. Within a week, I had a small but solid group of testers, and they had their first build.

## Every project in its place

Workspaces are the heart of Zinc. Group a project's tabs into a workspace, split them however you like, and come back to find them exactly where you left them. Close Zinc, open it again, and every workspace, tab, and split is back. You can keep workspaces in a sidebar or run plain tabs along the top. Most of my testers ended up in the sidebar, though. Once you get a taste, it's hard to go back.

Zinc also knows what your commands are doing. Shell integration sets itself up for PowerShell, bash, zsh, fish, nushell, elvish, and osh, plus cmd (through Clink). Each command gets a mark in the gutter, so a failure stands out before you even read a line of output.

## It calls you back

When something happens out of view, Zinc tells you what happened and where. A dot lands on the tab or workspace, and the same words show up in a Windows notification:

```
Tests failed (exit 8) in workspace 2
Build finished in workspace 3
ssh needs you in "prod"
```

No more checking five tabs to see which build is done.

## Settings that explain themselves

Every setting in Zinc says what it does, in plain words. Changes apply the moment you make them, with a live preview and no Save button. The config key sits under each setting, so if you'd rather edit `config.toml` by hand, you know exactly what to write. Profiles show where a value is inherited from, and a reset arrow appears only on settings you've changed.

There are hundreds of settings. I wanted that to feel like depth, not like a maze, but you be the judge on that.

I also wanted to make sure that every setting had a GUI control and you never had to drop into `config.toml` if you didn't want to. I know not every developer is eager to dive into ricing their terminal emulator, or to dig through pages of docs to figure out how to change one setting. I'm not into that either, so Zinc will *always* have GUI settings with the best UX I can provide.

## Made for Windows

Zinc is a WinUI 3 app, so it looks and behaves like the rest of your desktop. On Windows 11 it picks up Mica from your wallpaper, or switches to a blurred acrylic if you prefer. It lives in the tray, so the quick terminal is always one global hotkey away. PowerShell, Command Prompt, WSL, Git Bash, MSYS2, Visual Studio developer shells, and SSH all show up as profiles on their own. But you can edit, tweak, and customize each one as much as you want.

## Script it with zn

Zinc comes with `zn`, a CLI for the app itself. It can open, arrange, and close windows, workspaces, panes, and terminals, type into a terminal and read it back. That means one script can set up a whole project's layout.

```sh
zn workspace new --name api --cwd .
zn pane split right -- htop
```

`zn` is off by default. Turn it on in `Settings › Terminal › Command line`, or set `remote-control = true` under `[cli]` in your config.

## Under the hood

Zinc's terminal core is libghostty. It reads what programs send and keeps the screen, the scrollback, and the selection. Box lines, blocks, and Powerline shapes are drawn as cell geometry by Ghostty's rasterizer instead of coming from your font, so they meet without seams in any font at any line height. No patched font required.

Everything around that core is Zinc's own creation, written for Windows. That includes the renderer, ligatures that still keep every character on the grid, and DirectWrite fallback for CJK, emoji, and symbols your font doesn't have.

Zinc ships with its own color schemes, [Lit Cell and Lit Cell Light](https://zincterminal.dev/lit-cell), which are now also part of [iTerm2-Color-Schemes](https://github.com/mbadolato/iterm2-color-schemes). It bundles about 1,200 other schemes and reads Ghostty theme files too.

Huge thanks to the Ghostty project and its contributors. Zinc wouldn't exist without libghostty.

## Open source

The code is on [GitHub](https://github.com/zerebos/zinc) under the Apache 2.0 license. Bug reports, ideas, and pull requests are all welcome, and the contributing guide covers how to get set up.

Zinc was written with the help of AI, to varying degrees. Early on it was definitely more agent-driven while trying to nail down the proof of concept. I was still steering and reviewing, but less directly involved in the code itself. Pretty quickly, once I realized other people might be interested in this project, I decided to be more intentional with my use of AI. Now it's just another tool in the toolbelt, and these days plenty of code, commits, and of course bugs, are written by my own two hands. I'd rather say all that up front than have anyone find out later and be disappointed. The [AI Policy](https://github.com/zerebos/zinc/blob/main/AI_POLICY.md) covers how I use AI and what I expect from contributions.

## What's not there yet

It's still not a 1.0, so here's what you should know before installing:

- **Sixel images** aren't supported yet. Kitty graphics work, animated ones included.
- **Settings import** from other terminals doesn't exist yet.
- **Very large colorful output** from Git Bash and MSYS2 is slow. Native programs and WSL are fine.
- **Builds aren't signed yet**, so SmartScreen will warn you. Choose More info, then Run anyway. The code is right there if you want to check it first.
- **English only** for now, with translations planned down the road.
- **Accessibility is a work in progress.** The biggest gap is that terminal panes have no screen reader support yet.

## Try it

Grab it from [zincterminal.dev](https://zincterminal.dev)! You'll need Windows 10 version 2004 or later, or Windows 11, on x64 or ARM64. The installer sets Zinc up for your account only, with no admin prompt, and keeps it updated. There's also a portable zip, and winget is coming.

If something breaks or feels off, open an issue on [GitHub](https://github.com/zerebos/zinc), email feedback@zincterminal.dev, or come say hi in the Discord linked on the site.

I've been building this quietly for a while with a handful of testers. It feels a little strange and nerve-wracking to finally put it out there. Zinc being so different from my past projects adds to the nerves a bit, but I'm still incredibly excited to share it!

For me, Zinc has totally changed how I develop projects on Windows and has been my daily driver for the last couple of months. I hope it finds a place in your workflow too.
