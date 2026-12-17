---
order: 8
title: TableTennisDB
blurb: A table tennis bot for Discord.
icon: ../../assets/projects/icons/tabletennisdb.png
repo:  zerebos/TableTennisDB
website: https://discord.com/oauth2/authorize?client_id=317185553349214209&integration_type=1&scope=applications.commands
websiteLabel: Add to Discord
banner: ../../assets/projects/images/tabletennisdb.webp
tags: ["typescript", "discord.js", "bun"]
---

TableTennisDB is a Discord bot I started working on in 2017. It looks up equipment ratings from [RevSpin](https://revspin.net), world rankings and the event calendar from the [ITTF](https://ittf.com), live results from World Table Tennis, and college ratings from the [NCTTA](https://nctta.com). It also keeps a profile of your own setup and playing style that you can share with anyone.

## Where it started

I wrote the first version in Python using [discordbot.py](https://github.com/zerebos/discordbot.py), my own wrapper around discord.py. It took its name from TableTennisDB.com, the equipment site it pulled ratings from. It could also page through the ITTF's world rankings, filtered by gender, age group, month, and year.

And yes, `!ping` replied "Pong!", but then immediately followed up with "Hey wait, it's called Table Tennis not ping pong." It was one of the first things that came to mind when I started building the bot.

## Keeping up with Discord

In 2020 I rewrote the bot in JavaScript using [discord.js](https://discord.js.org) and its Commando framework. That's when I added personal profiles. By then TableTennisDB.com had become RevSpin, so I moved the equipment lookups over. The bot has outlived its namesake by years now.

Like a lot of bots back then, it also picked up a bit of everything along the way, including moderation, keyword reactions, and assignable roles.

I dropped all of that in 2022 when I switched from `!` commands to slash commands. I wanted to get back to table tennis, and I didn't want to fight the moderation bots over command names. Discord's new forms also meant you could edit your profile in one place instead of going back and forth with the bot. That year I added USATT and NCTTA ratings, a privacy policy, and terms of service.

In 2024 I moved the bot into Docker, put its settings in environment variables, added live results from [World Table Tennis](https://worldtabletennis.com), and fixed the ITTF calendar.

I switched to TypeScript and [Bun](https://bun.sh) in 2025. That's also when I made it possible to add the bot to your own Discord account. You can use it in DMs or in any server you're in, with the same profile everywhere.

![The /profile view command showing a player's forehand and backhand rubbers, blade, strengths, weaknesses, and playstyle](../../assets/projects/images/tabletennisdb/profile.webp)

## How it works

### Fuzzy equipment search
Nobody remembers *exactly* what a rubber is called. And even if they do, they can't always spell it correctly. So the bot keeps a cached list of every product in each of RevSpin's categories, and scores a search against all of them by string similarity. A search can start with a category, like `blade viscaria`, to narrow it down. If the best match scores high enough, it shows that product's ratings straight from its RevSpin page. Otherwise it shows the five closest matches and how well each one matched, so you can try again.

![The /revspin stats command showing Butterfly Sriver's price, user ratings, and manufacturer ratings, with a link to its RevSpin page](../../assets/projects/images/tabletennisdb/revspin-stats.webp)

### Rankings from a guessed URL
The ITTF doesn't have a rankings API. It publishes each week's rankings as an HTML file at a predictable path, built from the year, the month, and the week number. The bot builds that URL for the current week, and if this week's file isn't up yet, it falls back to last week's.

### Living downstream of other people's websites
Almost everything the bot shows comes from someone else's site, so a redesign on their end breaks a command on mine. The ITTF has moved its rankings more than once, and the World Table Tennis results come from the same API their own site uses. USATT actually blocked the bot *entirely*.

After a few failed attempts to get it working again, I reached out to USATT to ask if I could use an official API. Unsurprisingly, they told me no.

So now the USATT commands explain what happened instead of failing silently. Maybe someday they'll open up API access.
