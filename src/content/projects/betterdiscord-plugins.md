---
order: 7
title: BetterDiscord Plugins
blurb: Plugins, a theme, and the library behind them.
icon: ../../assets/projects/icons/betterdiscord-plugins.webp
repo: zerebos/BetterDiscordAddons
website: https://betterdiscord.app/developers/Zerebos
websiteLabel: See them on BetterDiscord
banner: ../../assets/projects/images/betterdiscord-plugins/permissions-viewer.webp
tags: ["javascript", "typescript", "svelte"]
---

Before I ran BetterDiscord, I wrote plugins for it. Over the years that grew into more than two dozen plugins, a theme, and a library that a lot of other plugins were built on. I still maintain seven of them.

## Where it started

I made the repo on July 7, 2017. Within a year it had over 300 commits. My first plugin was BetterFormattingRedux, a rewrite of Anxeal's BetterFormatting that added a formatting toolbar and new options. It's still around, and still one of the most active plugins in the repo.

<video src="/assets/projects/betterdiscord-plugins/better-formatting-redux.mp4" poster="/assets/projects/betterdiscord-plugins/better-formatting-redux-poster.webp" width="768" height="198" autoplay loop muted playsinline controls aria-label="BetterFormattingRedux demo: selecting a message and applying a style from the formatting toolbar"></video>

Quite a few of my early plugins started out as someone else's work. Anxeal also wrote a couple of smaller role color plugins that I maintained as gists for a while. I eventually combined them and added a few features of my own to make BetterRoleColors.

PermissionsViewer started as a little proof of concept by noodlebox. These days it'll show you every permission for a user, a server, or a channel. I also briefly took over EmoteSearch from cate.

Then in 2019, Beard retired and handed off his Material Design Theme to me. We both agreed it needed a new name, so I continued it as [Nox](https://github.com/zerebos/Nox), a dark material theme for Discord.

## The library

You can only write the same settings panel so many times.

I started sharing code between my plugins for things like settings panels, popouts, modals, and finding my way around Discord's internals. At first it all lived in my plugins repo. In May 2018 I gave [ZeresPluginLibrary](https://github.com/zerebos/BDPluginLibrary) a repo of its own, along with a build tool on `npm` so other developers could build plugins the same way I did.

For years, you could pick just about any plugin and find "requires ZeresPluginLibrary" in the description. The big exception was [DevilBro](https://github.com/mwittrien), who had his own library called BetterDiscord For DevilBro (BDFDB). Some developers even built their own libraries on top of mine, and then built their plugins on top of *those*.

Of course, using the library came with its own bit of boilerplate. BetterDiscord doesn't manage plugin dependencies, so every plugin that used it had to check for the library and prompt you to download it if it was missing. And if I broke something in the library, I could break a whole lot of other people's plugins along with it.

Once I was running BetterDiscord, I could put those APIs where I thought they belonged in the first place. I brought almost all of them over to BetterDiscord itself, improving them as I went. Eventually there wasn't much reason to use my library anymore.

In December 2024 I rewrote my own plugins to drop the dependency and let everyone in the developer Discord know the library was going away. In February 2025 I archived the repo and left a note pointing developers to the built-in API.

Honestly, it was a huge relief. One less thing for me to maintain, and if you were installing a plugin, one less pop-up asking you to install *another* plugin.

## Letting plugins go

Every time Discord updates, there's a chance it'll break one of my plugins. Keeping two dozen of them working got to be a bit much, so I gradually cut the list down to the ones people used most. I retired a bunch in 2020, a few more in 2022, and another batch in December 2024.

In some cases Discord or BetterDiscord had already taken over the job. BDContextMenu, for example, became part of BetterDiscord itself. Where someone else had built a good replacement, like MoreRoleColors for BetterRoleColors, the old plugin's page now points there.

## Today

The seven that remain are BetterFormattingRedux, BlurNSFW, DoNotTrack, HideDisabledEmojis, HideIconBadge, PermissionsViewer, and RoleMembers. Since December 2024 they've been written in TypeScript and built from one shared source tree. RoleMembers was rebuilt with Svelte in January 2026, and PermissionsViewer got a full rewrite of its permission modals that March.

<video src="/assets/projects/betterdiscord-plugins/permissions-viewer.mp4" poster="/assets/projects/betterdiscord-plugins/permissions-viewer-poster.webp" width="902" height="838" controls muted playsinline preload="none" aria-label="PermissionsViewer demo: browsing a member's permissions by role, with each permission marked Allowed, Neutral, or Denied"></video>
