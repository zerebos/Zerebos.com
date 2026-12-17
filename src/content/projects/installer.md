---
order: 6
title: Installer
blurb: A desktop app that puts BetterDiscord into Discord.
icon: ../../assets/projects/icons/installer.png
repo: BetterDiscord/Installer
website: https://betterdiscord.app
banner: ../../assets/projects/images/installer.webp
tags: ["go", "wails", "svelte", "sveltekit", "typescript", "goreleaser"]
---

BetterDiscord is a client mod for Discord, and for most people the installer is the first piece of it they ever touch. Across all its releases, the installer alone has been downloaded more than 17 million times.

It's a strange project to work on. The installer's whole job is to edit the files of an app I don't control, on a machine I've never seen, and then get out of the way. If it does that well, nobody really thinks about it. If it doesn't, someone's Discord stops opening entirely.

Even finding Discord gets a little complicated. There are three release channels (Stable, PTB, and Canary), native installs, per-user Flatpaks, and even the occasional Windows install you have to find from inside WSL.

If Discord is running and holding its files open, the installer has to close it, wait for it to *actually* exit, make the changes, and start it back up. And when something goes wrong halfway through, it has to put everything back the way it found it.

## Where it started (Electron, 2021)

The first version shipped in March 2021 as an Electron app with a Svelte 3 frontend. We spent a lot of that first month on the feel of it, with custom page transitions, a native-looking macOS titlebar, live install logs that scroll as they stream in, and a layout that stays small and focused on the one thing you came to do. [Tropical](https://github.com/tropicaaal) did most of the initial design, and I tweaked it as I went along. I also leaned on [Gibbu](https://github.com/Gibbu) quite a bit for sanity checks.

That version did its job for years. It survived through the 1.x releases and a change to how BetterDiscord injected itself in late 2022.

The download was about **79 MB**, and people weren't shy about telling me how they felt about that. Shipping a whole copy of Chromium for a tool most people run once and forget was one of the most common complaints about the installer. Keeping a portable 32-bit Windows build working also pinned the app to an old Electron, while the webpack toolchain around it was aging faster than the app itself.

<!-- TODO: if I ever do a project page for the CLI, I should link that instead -->
In the meantime, I'd written the [BetterDiscord CLI](https://github.com/BetterDiscord/cli) in Go, which already knew how to find Discord and install BetterDiscord into it. Wails would let me use Go for the installer's backend too, so I could stop maintaining two versions of the same code.

## The long road to Wails

Replacing Electron was obviously the right call. Actually doing it took more than three years.

The port itself didn't take *that* long. The old installer kept working, so there was never much urgency to replace it. Then there was the matter of how BetterDiscord actually gets into Discord.

I wanted to change that at the same time, which meant coordinating a breaking change with the BetterDiscord client. Shipping the rewrite first would've meant breaking things twice. So the branch sat until both were ready.

### May 2023
Right after the last Electron release (v1.3.0), I started a Wails prototype on the side to see how a Go backend with a web frontend would hold up.

### March 2024
I moved the repo over to the Wails layout and ported the core install logic to Go. Then life and other BetterDiscord work took over, and the branch sat untouched.

### June 2025
I picked it back up and rebuilt the frontend from scratch on SvelteKit and Svelte 5 runes, added initial Snap and Flatpak support, and brought the backend in line with the BetterDiscord CLI's Go modules so both tools find and patch Discord the same way. Along the way I scaffolded the same app in Tauri and in Wails' v3 alpha to make sure Wails v2 was still the right bet.

### February 2026
I added a page where you can pick what you want the installer to repair. It also backs up key files before it starts. Around the same time I added keyboard navigation and the first proper test suites for both the frontend and backend.

![The installer's Configure Repair step, with checkboxes to disable all plugins, disable all themes, and reset BetterDiscord settings](../../assets/projects/images/installer/repair-config.webp)

### July 2026
Releases moved to GoReleaser, which builds every platform from one config and publishes to winget and Homebrew. A full pre-merge review of the branch fixed bugs, hardened the backend, and rewrote the docs.

### August 2026
The rewrite merged and shipped as **v2.0.0**.

## Rethinking how BetterDiscord gets in

The old method overwrote a file inside one of Discord's internal modules. That worked, but Discord's own updater would silently replace that module fairly often, so people had to run the installer again after updates.

The new method shadows Discord's `app.asar` instead, which changes less often. The installer moves Discord's original archive aside and puts a tiny loader in its place, which starts BetterDiscord and then hands off to the real Discord. Because the loader runs before Discord's updater does, BetterDiscord can keep itself injected across Discord updates, and most people only ever need to run the installer once.

Since this means rearranging files inside another app's install folder, every step is guarded. The installer probes whether it can write before it changes anything. It rolls back if any step fails. It handles the case where a previous uninstall left things half finished. And it restores Discord's original files *exactly* on uninstall. It was painstakingly verified by hand on native Windows (with Discord both closed and running), macOS, native Linux, and per-user Flatpak.

## The result

| | Electron (v1.3.0) | Wails (v2.0.0) |
| --- | --- | --- |
| Windows | ~79 MB | ~11 MB |
| macOS | ~78 MB | ~8 MB (universal) |
| Linux | ~79 MB | ~4 MB |

Even the universal macOS build came in at about 8 MB. On Linux you can get the installer as an AppImage or a plain zip. We've also seen fewer bug reports since the rewrite shipped.

I still think the most valuable code in an installer is the code for when things go wrong. If an install fails halfway through and you can still open Discord, that code did its job.
