---
title: "I got my laptop back. Where were my files?"
date: 2026-12-15
lastmod: 2026-12-15
slug: "my-laptop-and-my-backup"
translationKey: "min-computer-og-min-backup"
draft: false
authorship: "legacy-ai-drafted"
description: "On my birthday I was trying to get my backpack back. On Monday my laptop wanted to start over. Here’s what I could recover from my phone."
summary: "I’d written a guide to rebuilding my development machine. First I had to figure out what had actually been saved. And where to plug in an Ethernet cable."
tags: ["DevOps", "Backup", "Git", "Obsidian"]
categories: ["Technology"]
author: "Evgeny Karpov"
ShowReadingTime: true
cta: "**Do you know what happens to your files if a laptop disappears tomorrow?** The first 20-minute call is free. If you want your files, backups and everyday AI tools under control, an [AI assessment for DKK 4,500](/en/ai-consulting/#prices) gives you a written plan with prices."
---

I turned 35 this weekend. One of the questions on my mind on my birthday was when I’d get my backpack back.

On Monday, 14 December, I got it back. My ASUS Zenbook was inside. I switched it on and saw a sentence I’ve read dozens of times without giving it a second thought.

> Lad os oprette forbindelse til et netværk

“Let’s connect you to a network.” Perfectly ordinary words to see when you take a new laptop out of its box. This was the computer I work on.

![My Zenbook on the table showing the Windows network setup screen.](/images/zenbook-mandag.jpg)

## What was in the bag

Since May I’ve worked on the website for Vintønden, a bar in Frederiksberg. That’s how I know Emil and Louise. If you’ve been reading this blog lately, you might have seen some of the work I do for small businesses.

A translation bug at a bar can mean a guest reads an entire page in English, taps the button to book a table and lands in the middle of a Danish form. That was one of my jobs. There was a Spanish version too, a calendar of recurring events and the surprisingly interesting question of what counts as “tonight” when tonight ends at five tomorrow morning.

I’ve grown fond of this kind of work. You can sit down with your phone and try to book a table at the very place you’re sitting in.

Over my birthday weekend there was a dispute about getting my backpack back from Vintønden. I wanted it returned and was without it for several days. It also contained medication I needed. That’s as much as I want to share about that part.

When I went looking for my files and programs on Monday, I couldn’t find them. It looked to me as though the laptop had been reset. I hadn’t given anyone permission to do that. I photographed the screen, reported the incident to Copenhagen Police and followed up later that day with an account of what I’d checked.

I don’t know how or when the laptop ended up in that state. I don’t know who, if anyone, reset it. The photo shows what I was looking at on Monday. That’s as far as the evidence in that picture goes.

## The green tick

I had an applied AI exam coming up that same week. My project is called [Repo Radar](https://github.com/Nextoz/repo-radar). The submission deadline was noon on Monday.

Going through my inbox with an AI assistant turned up a deadline reminder. No receipt. My own to-do list still had the submission open. The assistant got as far as drafting an email asking my instructor for an extension.

Then I opened WISEflow on my phone.

**Submitted. 13 December at 14:25:15.**

I’d handed it in on Sunday. The email asking for an extension never went out.

It’s a little embarrassing to admit this when I build systems to help people keep track of things. I’d just used two sources to make myself anxious. A third had the answer all along.

## A very reassuring timestamp

I use Obsidian as a second brain. It holds project notes, instructions and all those little decisions that I know I’ll otherwise spend half a day making again.

I’d written a guide to rebuilding my workstation. It covers the order in which to install the tools, where my notes live and which scheduled tasks run the backups. I found the guide itself in Google Drive on my phone. That was a relief. Apparently I’d had the foresight to make sure I could read it somewhere other than the machine it was about.

Then I found three clues. All times are Copenhagen time.

- **9 December, 00:21.** An automated email said the sync to GitHub had failed twelve times in a row.
- **11 December, 01:36.** My private Git history shows an automated sync of my notes. So at least some changes had made it through after the warning.
- **14 December, 10:24.** Another commit. This one came from Vault Companion, the app I built to write to my notes from my phone.

That last timestamp looked beautiful. A backup from the very same morning!

Then I looked at which file had changed. It was Monday’s journal. My phone had saved a new entry. It could happily do that even if three days of work were sitting in a local directory on my laptop and had never made it anywhere else.

Those three days are an example. I’m still working out which local changes are actually missing.

The question I’m asking about each project now is very specific. **Can I open the last change I remember making on a different machine?**

## The most expensive file might be tiny

I can download another copy of VS Code. It’s harder to remember the small change I made late one evening to get a script to run automatically even when the terminal was closed.

My own notes gave me a particularly good example. At one point I had two directories that both looked like my real Obsidian vault. One was an older copy with 242 notes. Obsidian opened that one while my current work lived in the other. Both opened just fine. Both were full of my stuff.

You can get surprisingly far into a recovery and still be working in the wrong directory.

Once I can proceed, I’ll pull down the Drive and GitHub copies separately, with automatic sync switched off. I’ll compare individual files, open a few projects and run them. Once I know which copy I want to keep working in, I can let it write back to the others.

I also need to work out how to preserve any evidence on the original drive. I’ve asked the police and contacted a lawyer for an assessment. I can’t put a figure on the loss yet.

## A cable

In the middle of all this, Windows still wanted to get online. The list of wireless networks was empty. There was a button to install a driver.

I found a place with an Ethernet cable.

I looked at the left side of my laptop. Then the right. I actually took pictures of both sides and asked an AI for a second opinion.

I have instructions for rebuilding a development machine with PowerShell, Git, Docker and several AI tools. I have automated backups and an app I wrote myself so I can get to my notes from my phone.

I don’t have an Ethernet port.

I’ve already written the first amendment to my recovery guide in my head.

**Put a USB-C Ethernet adapter in the bag.**
