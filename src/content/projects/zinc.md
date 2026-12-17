---
order: 3
title: Zinc
blurb: A precise, native terminal for Windows.
icon: ../../assets/projects/icons/zinc.webp
repo: zerebos/zinc
website: https://zincterminal.dev
websiteLabel: Download Zinc
banner: ../../assets/projects/images/zinc.webp
tags: ["csharp", "winui", "libghostty"]
# TODO: Expand the development stories when I'm up for it.
# - What did I miss from macOS and Linux when I came back to Windows?
# - Which rendering or accessibility detail took more work than I expected?
# - Walk through one WinUI or Win2D bug and how I tracked it down.
---

Zinc is a native Windows terminal I built with C# and WinUI 3. It uses libghostty, the same terminal core that powers [Ghostty](https://ghostty.org).

I released [Zinc 0.1.0](/blog/meet-zinc-every-cell-exactly-right), the first stable version, on December 8, 2026. You can [download it for free](https://zincterminal.dev/#install) or [grab the source on GitHub](https://github.com/zerebos/zinc). It's open source under the Apache 2.0 license.

## Where it started

I originally wanted to help bring Ghostty to Windows. That made at least one decision easy. I'd be using `libghostty-vt`, the C library built from Ghostty's Zig code. I still had to figure out how to handle windows, tabs, settings, and input, and even what language to write it all in.

Then the [Windows port was put on hold](https://github.com/ghostty-org/ghostty/discussions/2563#discussioncomment-18856338). I'd spent years using modern terminals on macOS and Linux, and every time I came back to Windows I was a little jealous. I wanted some of the things I'd gotten used to on those platforms in an app that felt at home on Windows. So I kept going.

I made the first commit on September 25, 2026. A week later, a handful of friends already had the first build to play with.

## Phantom, Phosphor, Zinc

The project went through three names in its first week.

I called it **Phantom** at first as a nod to Ghostty. That made a lot more sense when I was still working on a Ghostty port.

The next day it became **Phosphor**, after the glowing coating on the inside of old CRT screens. That's where the green, lit-cell look came from. Unfortunately, about half the developers I showed it to immediately thought of Phosphor Icons.

The green phosphor in classic monochrome monitors is copper-doped zinc sulfide, so on October 1 I settled on **Zinc**. That gave me a handy name for the command-line tool too, `zn`, from zinc's chemical symbol. And since zinc sulfide is also used in glow-in-the-dark toys, I still got my Ghostty reference in.

*Zinc: what makes ghosts glow in the dark.*

Honestly, the Phosphor icon was a poor attempt. It took me quite a few tries to get the Zinc icon right, but I ended up with a little dot matrix of literally lit cells.

## How it's being built

I used AI pretty heavily on Zinc, especially in the first few weeks.

With Phantom I was firmly in vibe-coding territory. I'd vaguely describe what I wanted and let Claude run with it. By the time I got to Phosphor, I was picking the architecture, the tech, and the design patterns myself. I'd review the code and have Claude iterate on whatever I thought needed changing.

Once I knew I wanted to release Zinc, I got a lot more hands-on. Some changes I write entirely myself. Sometimes I'll start something and have Claude finish it, or the other way around. Either way, I read, clean up, and test every change before *I* commit it. The [rules I use when working with AI](https://github.com/zerebos/zinc/blob/main/AI_POLICY.md) grew out of this project.

I've been picky about the UI from day one. I generally stick to Windows conventions, though there are a few places where I think I can improve on them. In Settings, for example, I've put extra work into how screen readers handle expanding and collapsing sections.

## How it works

- **libghostty** is Ghostty's terminal core, called from C#. It does the parsing, keeps the screen and its scrollback, handles selection, and encodes your keys and mouse for the program you're running.
- **ConPTY** is how Windows runs a shell inside a terminal. Zinc ships the newer ConPTY from Windows Terminal, and falls back to the one built into Windows.
- **Win2D** draws the screen. Each glyph is drawn once into an atlas and then copied into its cell, so every character sits exactly on the grid.

### Every cell, exactly right
If you've ever bumped up the line height in your terminal and ended up with gaps in the vertical lines of a box, you'll understand the tagline.

Zinc uses Ghostty's sprite drawing code to draw box lines, blocks, and Powerline shapes directly in each cell. The lines go all the way to the edges even with extra spacing, and you can use Powerline prompts without a patched font.

### Settings
Having already built [Ghostty Config](/projects/ghostty-config), I was pretty sure I didn't want to dig through a config file to change a single setting in my own terminal.

Zinc still uses `config.toml`, but every setting has a control in the UI and you can preview changes as you make them. Zinc writes each change straight to the file, touching only the line it needs to. If you get carried away, you can undo everything you've changed since opening Settings in one click.

### Native to Windows
Zinc picks up your wallpaper's tint with Mica on Windows 11, runs in the notification area, and lets you pull up a quick terminal with a global hotkey. It automatically finds installed shells, WSL distributions, and even the Visual Studio developer shells.

Panes slide into place when you split, close, or move them. If you've turned off animations in Windows, Zinc skips them too.

### Workspaces and shell integration
I use Zinc as my daily driver on Windows. I can keep a project's tabs and splits together in a workspace and pick up where I left off the next time I open Zinc.

Shell integration marks each command in the gutter so it's easy to spot a failure. If I've switched to another workspace in the meantime, I get a notification like "Tests failed (exit 1) in workspace 2." You can also script the whole layout with `zn`.

## What fought back

Calling libghostty from C# turned out to be one of the easier parts, which surprised me. Most of the trouble I ran into was on the Windows side.

- **WinUI.** When WinUI fails, it often gives no real diagnostics and no way to recover. Its render loop has bottlenecks of its own, and because it's woven so deeply into Windows, other programs running on the machine can slow it down too.
- **Win2D.** Canvas lifetimes caused terminals to freeze mid-render, with nothing on screen to say why.
- **ConPTY.** I ran into delays on large writes and had trouble getting output through fast enough.

## Lit Cell

Zinc ships with two color schemes of its own, [Lit Cell](https://zincterminal.dev/lit-cell) and Lit Cell Light. For the dark version I went back to those old phosphor screens. The background is almost black with just a hint of green, and I paired the mint green with warm amber and soft pastels. For the light version I deepened the same colors so they'd be readable on a pale background.

You can go a little further with the CRT look, too. Zinc comes with shaders for scanlines, screen curvature, and even a monochrome display in Lit Cell green.

![Lit Cell in a terminal: a Powerline prompt, a colored ls listing, a git diff, and failing test output, above the scheme's 16-color palette](../../assets/projects/images/zinc/lit-cell.webp)

[Lit Cell's repo](https://github.com/zerebos/lit-cell) has ports for Ghostty, Windows Terminal, Alacritty, kitty, WezTerm, iTerm2, Konsole, foot, and VS Code.
