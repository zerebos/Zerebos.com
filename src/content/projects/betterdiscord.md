---
order: 1
title: BetterDiscord
blurb: The Discord customization project.
icon: ../../assets/projects/icons/betterdiscord.png
repo: BetterDiscord/BetterDiscord
website: https://betterdiscord.app
banner: ../../assets/projects/images/bdbanner.webp
tags: ["typescript", "electron", "bun", "open-source"]
---

BetterDiscord is a client mod for Discord. It lets you add plugins and themes to your copy of the app and gives developers the APIs to build them.

I didn't create BetterDiscord. I started out writing [plugins](/projects/betterdiscord-plugins) for it in 2017 and somehow ended up running the project for the next eight years.

## Inheriting a legacy (2017–2020)

Between writing my own plugins and taking over a few whose authors had moved on, I got to know a lot of the other plugin developers. We all had a few things we wished BetterDiscord could do.

In October 2017 I forked it, partly as a learning exercise and partly so I could add some of those APIs myself. I also fixed a few things, like making BetterDiscord load locally instead of from a remote server.

I never really advertised the fork, but every time the official version broke, more people showed up. Eventually the moderators and helpers in the BetterDiscord server started pointing people to my fork. I wasn't even on the staff yet.

By then enough people were using it that I gave it a name, BandagedBD, and forked the installer so people could install it directly.

In early 2018 the official BetterDiscord broke *completely* for a while. I helped Jiiks, its creator, get it working again, but development on that version pretty much stopped there. The moderators were pointing people to BandagedBD everywhere they could, and eventually even the official website pointed there.

At that point I was maintaining BetterDiscord. It'd be another couple of years before I could call it that.

Jiiks' energy went into BDv2, a ground-up rewrite that started in early 2018. Some of us helped, but it was mostly a siloed effort, and a lot of us didn't agree with the decisions being made. Meanwhile I was prototyping a client mod of my own, Zipcord, with a totally different architecture. In mid-2020, after Zipcord showed up on GitHub, Jiiks gave me their blessing to use the BetterDiscord name and branding.

Around the same time, the first core team formed. Pu, square, and Green took on the website. The project moved into its own GitHub organization, and I kept working on the client (still mostly on my own). Later, after Jiiks' Discord account was deleted, I appealed to Discord and took ownership of both community servers as the project's lead.

## The rewrite (2019–2021)

BandagedBD was still a layer of patches on top of code I hadn't designed myself, so in May 2019 I started rewriting the client from scratch. That first burst lasted about a month before life got busy, and the rewrite sat for a year. I picked it back up in July 2020, moved it to the BetterDiscord name, and wrote a migration so people's existing BetterDiscord data carried over.

Discord's switch to context isolation broke the way BandagedBD loaded, so in March 2021 I split the new client into three small packages (an injector, a preload script, and the renderer) and shipped it as BetterDiscord 1.0. BandagedBD got a final "unsupported" notice a few weeks later.

I ended up shelving Zipcord. The more I worked on BetterDiscord, the clearer it became that I couldn't merge the two without putting a lot of restrictions on what plugins could do.

## Keeping it alive (2021–2024)

Discord changed things on us just about every week, usually without warning. I spent a lot of time keeping up. We changed how BetterDiscord injected itself, added a Webpack API so plugin developers could find Discord's internals without guessing, and switched to the Apache 2.0 license.

Most of that work was still mine. Until 2024 I wrote somewhere between 72 and 82 percent of the commits each year, and most changes went straight in rather than through pull requests. Contributors like Strencher and Tropical helped a great deal, but the client mostly moved when I moved it.

In 2022, I tried to fix the codebase's growing pains with a proper monorepo. Strencher kept at it into 2023. We ended up dropping it. We'd moved a lot of code into new packages, but we hadn't fixed any of the things that made it a pain to work on.

## Protecting users

An app that runs other people's code inside your chat client is an obvious target. Before the current website existed, there were a couple of incidents where plugins stole account tokens. Once I was the de facto maintainer, I added protections in the client to stop the low-effort versions of those attacks.

The bigger fix came from the core team's new website, which added an addon store with a review process for both submissions and updates.

Since then we've had exactly one *incident*, and it wasn't even a security issue. A developer who stopped supporting their plugin pushed an update that made the plugin delete itself. Because it changed files on users' computers without them asking, we counted it as a failure on our end.

We were also deliberately conservative about Discord's terms of service. Our communication with Discord started strong, then grew sparse, and eventually stopped. So we had to make our own calls on a lot of things. BetterDiscord's users skewed more toward everyday people than other client mods' users did, so we banned plugins for message logging and for showing hidden channels (for privacy reasons), and self-botting (because it puts accounts at risk). That stance cost us users, and it gave another client mod, Vencord, a real boost.

## Building a team (2024–2025)

In 2024, one user's frustration over a GitHub issue escalated far past anything a GitHub issue should, and it took me most of a year to come back. For months, almost nothing happened in the repository.

[doggybootsy](https://github.com/doggybootsy) had already built a client mod of their own. As soon as they hinted that they wanted to do more with BetterDiscord, I started pulling them into just about everything. I asked for their opinions, brought them into the core team's private server, and we started deciding together what to work on and when. [Arven](https://github.com/zrodevkaan) came along with them.

Working with them is what brought me back.

After watching how BDv2 had been run... I wanted the opposite. The developers doing the actual work should also be part of the decisions.

In 2025 we moved the build to [Bun](https://bun.sh) and [esbuild](https://esbuild.github.io), converted the client to TypeScript, and reorganized the code for `1.13`. The idea was to make it easier for other people to work on BetterDiscord. The tricky part was figuring out when to move things around while those same people were still learning where everything was.

That year we merged **73 pull requests** from other contributors. I pushed 13 commits directly, and for the first time I wrote less than half of the commits to the project.

<!-- Chart generated with the help of Claude Code (Opus 5.5) -->
<figure class="bar-chart">
<div class="chart-legend"><span><i class="chart-series-1"></i>Commits I pushed directly</span><span><i class="chart-series-2"></i>Pull requests merged from others</span></div>
<svg class="chart-wide" viewBox="0 0 640 280" role="img" aria-labelledby="bd-commits-wide-title bd-commits-wide-desc"><title id="bd-commits-wide-title">Commits I pushed directly versus pull requests merged from others, per year from 2020 to 2025</title><desc id="bd-commits-wide-desc">2020: 48 direct commits, 14 pull requests from others; 2021: 52 direct commits, 14 pull requests from others; 2022: 55 direct commits, 11 pull requests from others; 2023: 19 direct commits, 14 pull requests from others; 2024: 16 direct commits, 3 pull requests from others; 2025: 13 direct commits, 73 pull requests from others.</desc><line x1="28" x2="636" y1="252" y2="252" class="chart-baseline"/><text x="22" y="252" dy="0.32em" text-anchor="end" class="chart-axis">0</text><line x1="28" x2="636" y1="194" y2="194" class="chart-grid"/><text x="22" y="194" dy="0.32em" text-anchor="end" class="chart-axis">20</text><line x1="28" x2="636" y1="136" y2="136" class="chart-grid"/><text x="22" y="136" dy="0.32em" text-anchor="end" class="chart-axis">40</text><line x1="28" x2="636" y1="78" y2="78" class="chart-grid"/><text x="22" y="78" dy="0.32em" text-anchor="end" class="chart-axis">60</text><line x1="28" x2="636" y1="20" y2="20" class="chart-grid"/><text x="22" y="20" dy="0.32em" text-anchor="end" class="chart-axis">80</text><path d="M53.7,252V116.8Q53.7,112.8 57.7,112.8H73.7Q77.7,112.8 77.7,116.8V252Z" class="chart-series-1"><title>2020: 48 commits pushed directly by me</title></path><path d="M79.7,252V215.4Q79.7,211.4 83.7,211.4H99.7Q103.7,211.4 103.7,215.4V252Z" class="chart-series-2"><title>2020: 14 pull requests merged from others</title></path><text x="78.7" y="272" text-anchor="middle" class="chart-axis">2020</text><path d="M155,252V105.2Q155,101.2 159,101.2H175Q179,101.2 179,105.2V252Z" class="chart-series-1"><title>2021: 52 commits pushed directly by me</title></path><path d="M181,252V215.4Q181,211.4 185,211.4H201Q205,211.4 205,215.4V252Z" class="chart-series-2"><title>2021: 14 pull requests merged from others</title></path><text x="180" y="272" text-anchor="middle" class="chart-axis">2021</text><path d="M256.3,252V96.5Q256.3,92.5 260.3,92.5H276.3Q280.3,92.5 280.3,96.5V252Z" class="chart-series-1"><title>2022: 55 commits pushed directly by me</title></path><path d="M282.3,252V224.1Q282.3,220.1 286.3,220.1H302.3Q306.3,220.1 306.3,224.1V252Z" class="chart-series-2"><title>2022: 11 pull requests merged from others</title></path><text x="281.3" y="272" text-anchor="middle" class="chart-axis">2022</text><path d="M357.7,252V200.9Q357.7,196.9 361.7,196.9H377.7Q381.7,196.9 381.7,200.9V252Z" class="chart-series-1"><title>2023: 19 commits pushed directly by me</title></path><path d="M383.7,252V215.4Q383.7,211.4 387.7,211.4H403.7Q407.7,211.4 407.7,215.4V252Z" class="chart-series-2"><title>2023: 14 pull requests merged from others</title></path><text x="382.7" y="272" text-anchor="middle" class="chart-axis">2023</text><path d="M459,252V209.6Q459,205.6 463,205.6H479Q483,205.6 483,209.6V252Z" class="chart-series-1"><title>2024: 16 commits pushed directly by me</title></path><path d="M485,252V247.3Q485,243.3 489,243.3H505Q509,243.3 509,247.3V252Z" class="chart-series-2"><title>2024: 3 pull requests merged from others</title></path><text x="484" y="272" text-anchor="middle" class="chart-axis">2024</text><path d="M560.3,252V218.3Q560.3,214.3 564.3,214.3H580.3Q584.3,214.3 584.3,218.3V252Z" class="chart-series-1"><title>2025: 13 commits pushed directly by me</title></path><path d="M586.3,252V44.3Q586.3,40.3 590.3,40.3H606.3Q610.3,40.3 610.3,44.3V252Z" class="chart-series-2"><title>2025: 73 pull requests merged from others</title></path><text x="585.3" y="272" text-anchor="middle" class="chart-axis">2025</text><text x="572.3" y="208.3" text-anchor="middle" class="chart-value">13</text><text x="598.3" y="34.3" text-anchor="middle" class="chart-value">73</text></svg>
<svg class="chart-narrow" viewBox="0 0 360 300" role="img" aria-labelledby="bd-commits-narrow-title bd-commits-narrow-desc"><title id="bd-commits-narrow-title">Commits I pushed directly versus pull requests merged from others, per year from 2020 to 2025</title><desc id="bd-commits-narrow-desc">2020: 48 direct commits, 14 pull requests from others; 2021: 52 direct commits, 14 pull requests from others; 2022: 55 direct commits, 11 pull requests from others; 2023: 19 direct commits, 14 pull requests from others; 2024: 16 direct commits, 3 pull requests from others; 2025: 13 direct commits, 73 pull requests from others.</desc><line x1="28" x2="356" y1="272" y2="272" class="chart-baseline"/><text x="22" y="272" dy="0.32em" text-anchor="end" class="chart-axis">0</text><line x1="28" x2="356" y1="209" y2="209" class="chart-grid"/><text x="22" y="209" dy="0.32em" text-anchor="end" class="chart-axis">20</text><line x1="28" x2="356" y1="146" y2="146" class="chart-grid"/><text x="22" y="146" dy="0.32em" text-anchor="end" class="chart-axis">40</text><line x1="28" x2="356" y1="83" y2="83" class="chart-grid"/><text x="22" y="83" dy="0.32em" text-anchor="end" class="chart-axis">60</text><line x1="28" x2="356" y1="20" y2="20" class="chart-grid"/><text x="22" y="20" dy="0.32em" text-anchor="end" class="chart-axis">80</text><path d="M38.3,272V124.8Q38.3,120.8 42.3,120.8H50.3Q54.3,120.8 54.3,124.8V272Z" class="chart-series-1"><title>2020: 48 commits pushed directly by me</title></path><path d="M56.3,272V231.9Q56.3,227.9 60.3,227.9H68.3Q72.3,227.9 72.3,231.9V272Z" class="chart-series-2"><title>2020: 14 pull requests merged from others</title></path><text x="55.3" y="292" text-anchor="middle" class="chart-axis">2020</text><path d="M93,272V112.2Q93,108.2 97,108.2H105Q109,108.2 109,112.2V272Z" class="chart-series-1"><title>2021: 52 commits pushed directly by me</title></path><path d="M111,272V231.9Q111,227.9 115,227.9H123Q127,227.9 127,231.9V272Z" class="chart-series-2"><title>2021: 14 pull requests merged from others</title></path><text x="110" y="292" text-anchor="middle" class="chart-axis">2021</text><path d="M147.7,272V102.8Q147.7,98.8 151.7,98.8H159.7Q163.7,98.8 163.7,102.8V272Z" class="chart-series-1"><title>2022: 55 commits pushed directly by me</title></path><path d="M165.7,272V241.3Q165.7,237.3 169.7,237.3H177.7Q181.7,237.3 181.7,241.3V272Z" class="chart-series-2"><title>2022: 11 pull requests merged from others</title></path><text x="164.7" y="292" text-anchor="middle" class="chart-axis">2022</text><path d="M202.3,272V216.2Q202.3,212.2 206.3,212.2H214.3Q218.3,212.2 218.3,216.2V272Z" class="chart-series-1"><title>2023: 19 commits pushed directly by me</title></path><path d="M220.3,272V231.9Q220.3,227.9 224.3,227.9H232.3Q236.3,227.9 236.3,231.9V272Z" class="chart-series-2"><title>2023: 14 pull requests merged from others</title></path><text x="219.3" y="292" text-anchor="middle" class="chart-axis">2023</text><path d="M257,272V225.6Q257,221.6 261,221.6H269Q273,221.6 273,225.6V272Z" class="chart-series-1"><title>2024: 16 commits pushed directly by me</title></path><path d="M275,272V266.6Q275,262.6 279,262.6H287Q291,262.6 291,266.6V272Z" class="chart-series-2"><title>2024: 3 pull requests merged from others</title></path><text x="274" y="292" text-anchor="middle" class="chart-axis">2024</text><path d="M311.7,272V235.1Q311.7,231.1 315.7,231.1H323.7Q327.7,231.1 327.7,235.1V272Z" class="chart-series-1"><title>2025: 13 commits pushed directly by me</title></path><path d="M329.7,272V46.1Q329.7,42.1 333.7,42.1H341.7Q345.7,42.1 345.7,46.1V272Z" class="chart-series-2"><title>2025: 73 pull requests merged from others</title></path><text x="328.7" y="292" text-anchor="middle" class="chart-axis">2025</text><text x="319.7" y="225.1" text-anchor="middle" class="chart-value">13</text><text x="337.7" y="36.1" text-anchor="middle" class="chart-value">73</text></svg>
</figure>

## Handing it off

By then I could see that my burnout was holding BetterDiscord back. I'd also spent eight years working on it, and part of me still didn't want to let go.

When I officially stepped back in December 2025, doggybootsy took over as lead developer and Arven joined the core team. I wrote about it in [Passing the Torch](/blog/betterdiscord-passing-the-torch).

Of course, every time I thought I was "done," there was something else to hand over. A year later I'm still answering architecture questions and reviewing PRs.

In August 2026 the team shipped `1.14` with a new injection method and a published types package for plugin developers. They didn't have to wait on me to ship it.

Handing it off was the hardest call I ever made on the project, and *by far* the best one for it.

## In the news

- Article on WIRED by Cecilia D'Anastasio: [BetterDiscord Lets Users Mod the App to Their Heart's Content](https://www.wired.com/story/betterdiscord-lets-users-mod-chat-app/)
- Article on PC Gamer by Morgan Park: [The best Discord themes and plugins](https://www.pcgamer.com/the-best-discord-themes-and-plugins/)
- Article on MakeUseOf by Nico Posateri: [How to Set Up and Use BetterDiscord](https://www.makeuseof.com/how-to-set-up-use-betterdiscord/)
- Article on OnlineTechTips by Emma Collins: [What Is BetterDiscord?](https://www.online-tech-tips.com/software-reviews/what-is-betterdiscord-and-how-to-install-it/)
