---
title: "From a ring to a company: reverse engineering is a capability"
date: 2026-12-18
lastmod: 2026-12-18
seoTitle: "What is reverse engineering? An example with a smart ring"
slug: "reverse-engineering-is-a-capability"
translationKey: "reverse-engineering-er-en-kompetence"
draft: false
authorship: "legacy-ai-drafted"
description: "What reverse engineering is, why it is legal and common when done properly, and why I think the ability to understand other people's technology is the basis for new products."
summary: "A cheap smart ring taught me that understanding an unknown technology now takes an evening instead of a month. That is not a hack. It is a capability you can build products and a company on."
tags: ["AI", "Reverse Engineering", "Bluetooth", "Data Ownership", "Open Source", "Startup"]
categories: ["AI", "Security"]
author: "Evgeny Karpov"
ShowReadingTime: true
cta: "**Do you have a system or device you can't get your own data out of?** The first 20-minute call is free. An [AI assessment](/en/ai-consulting/#prices) for DKK 4,500 excl. VAT gives you a written assessment of what can be done and what it would cost.\n\nIf you are an investor or a potential partner, I am happy to tell you more about what I am building in a confidential conversation."
contactSource: "reverse engineering"
---

In November I wrote about [the 191-kroner ring](/en/posts/reverse-engineering-with-ai/). That post was about the method: how I used a coding agent to map the Bluetooth protocol of a cheap smart ring in one evening.

This post is about what that experience made me do next.

I have started building a company on it. Not on the ring itself, but on the ability the ring showed me I have: understanding a poorly documented technology and building something better on top of it.

I am keeping the product details to myself for a little while longer. But I can explain the idea behind it, and that is what this post is about.

## What is reverse engineering?

Reverse engineering means working backwards. You start with a finished product and figure out how it works.

A chef who tastes a dish and works out the recipe is reverse engineering. So is a mechanic who opens the bonnet of a car she has never seen before, and an archaeologist working out how a tool was used.

In software and electronics it looks like this:

1. **Observe.** What does the device send, and how does it respond? You listen to the traffic between a ring and its app, or between two systems.
2. **Find the pattern.** Which byte is the command? Where is the timestamp? What changes when you go for a walk?
3. **Form a hypothesis.** "These 15 numbers are steps per minute."
4. **Cross-check it.** Add the numbers up and compare them with something measured another way. In my case, the ring's own step total for the day, which comes from a completely different command.
5. **Build.** Once you know how something works, you can write your own app, integration or analysis for it.

It is not about breaking in. It is about understanding something that is already on your own desk.

**Having trouble getting your own data out of a system or device?** Let's have a free 20-minute call about the data you need. [Get in touch](/en/contact/), or [see what an AI assessment includes and costs](/en/ai-consulting/#prices).

## Others did it before me

I did not start from zero, and that is an important part of the story.

The developer Saksham Bhutani has written a good walkthrough of how he [mapped the protocol of a 7-dollar AliExpress smart ring](https://sakshambhutani.xyz/hacking/2_hacking/). It is the same ring family as mine.

He listened to the Bluetooth traffic between the ring and the official app with a small USB sniffer and Wireshark. From those recordings he mapped around 25 commands: time, steps, heart rate, blood oxygen, battery and so on. He wrote a small command-line tool in Python and used an AI model himself to help analyse the recordings. He is also behind PulseLoop, an open source iPhone app for the same rings.

And then he shared all of it openly: notes, protocol table and code.

That is how the field works. One person maps something and shares it, and the next person can build on it. My own ring turned out to do some things differently from what was described. What I found went into my own copy (a fork) of PulseLoop, which is published under the CC BY 4.0 licence.

That culture is also why you can use a smartwatch with an open source app like Gadgetbridge today, open Word files in programs other than Word, and share files between Windows and Linux. All of that started with someone sitting down and figuring out how something worked.

## Is it legal?

Often, yes, within clear limits. It is worth saying clearly, because reverse engineering is often confused with breaking into systems. They are two completely different things.

EU law makes room for reverse engineering in several contexts, but always with conditions:

- **Trade secrets.** The EU Trade Secrets Directive treats observing, studying, disassembling or testing a product you have lawfully acquired as lawful, as long as you are not bound by a valid agreement that restricts it.
- **Software.** The EU Software Directive gives a lawful user of a program the right to observe and test how it works while using it. The code itself may only be analysed in narrow cases: when it is necessary to make an independently created program work with it, the information is not available elsewhere, and the result is not used to build a competing program.
- **Data.** The EU Data Act, which has applied since September 2025, gives users of connected products the right to access the data their devices generate, with certain exceptions.

The direction is clear: you should be able to understand what you have bought and access the data your own devices generate.

But legal does not mean anything goes. That is why I work by a few clear principles, and they are part of the business, not a footnote:

- I only work on devices and systems I lawfully own myself, or that a customer owns and has asked me to examine.
- I do not circumvent encryption, copy protection or access controls.
- I write my own code and only reuse open source under its licence, crediting the people I build on.
- I only process data I am authorised to handle.
- If I find a security issue, I tell the manufacturer before I tell anyone else.

I am not a lawyer, and this is not legal advice. When a task sits close to a line, I ask a lawyer. But most work of this kind is neither secret nor controversial. It is engineering.

## What AI has changed

Reverse engineering is not new. What is new is the price.

The expensive part has always been the reading: going through thousands of lines of other people's code, cross-checking old forum posts, writing one-off tools and keeping track of what has been tested. That typically took weeks. In my case it took an evening.

The ring's protocol was mapped in one evening. The next day there was a working app, built without owning a Mac and tested on my own phone. It did something the original open source app could not: fetch steps minute by minute, which we had decoded and cross-checked against the ring's own daily total, plus seven days of history and a raw log of everything the ring sent.

But AI does not do it all. In my case it was me sitting with the ring on my finger who could see that the LED was not lit. It was me who decided which commands must never be sent. And every time a hypothesis became knowledge, it was because we checked it against something independent.

The bottleneck has moved from reading to verifying. And verifying properly is a craft.

## Why it is a business

This is the part about the future.

The world is full of technology that is good enough but hard to build on:

- Cheap hardware with decent sensors and poor apps.
- Devices where the user's data ends up in a manufacturer's cloud and is hard to get at.
- Older business systems nobody can explain any more, but the company still runs on.
- Vendors that have closed down, and file formats nobody has documentation for.

In every case the hardware or the system is not the problem. The problem is that nobody understands it well enough to build on it.

If you can understand an unknown technology in an evening instead of a month, the maths changes. Suddenly it pays to build new products for existing hardware, and to help companies get their own data out of systems they own.

That is what I am building a company on. Not one ring, but a method:

1. **Identify** what you actually have.
2. **Map** how it works, with AI doing the reading and a person doing the checking.
3. **Cross-check** every assumption against something independent.
4. **Build** a product that is better, more private and more open than what you started with.

What makes the method more than a hobby is that it repeats. Every project leaves behind tools, checklists, test data and rules for what must never be sent to a device. So the next project does not start from zero.

The value lies in what I build myself: software that gives people control of their own devices and data, and that makes systems that used to stand apart work together.

The ring was the first example. I don't think it will be the last.

## My conclusion

A year ago I would have called taking a smart ring apart a weekend hobby. Today I think it is one of the clearest examples of what AI changes.

Understanding technology you did not make yourself is becoming much cheaper. Those who can do it quickly, carefully and legally can build products that used to be too expensive to make.

That is the capability I am building a company on. The ring cost 191 kroner. What it taught me is worth more.

## Read also

- [Reverse engineering with AI: the 191-kroner ring](/en/posts/reverse-engineering-with-ai/)
- [AI Agents Need Memory](/en/posts/ai-agents-need-memory/)
- [What does an AI consultant cost?](/en/posts/what-does-an-ai-consultant-cost/)

## Sources

- [Saksham Bhutani: Hacking a $7 AliExpress Smart Ring](https://sakshambhutani.xyz/hacking/2_hacking/)
- [PulseLoop iOS](https://github.com/saksham2001/PulseLoopiOS) (CC BY 4.0)
- [saksham2001/Smart-Ring-Protocol](https://github.com/saksham2001/Smart-Ring-Protocol), protocol notes and code
- [Directive (EU) 2016/943 on trade secrets](https://eur-lex.europa.eu/eli/dir/2016/943/oj), Article 3
- [Directive 2009/24/EC on the legal protection of computer programs](https://eur-lex.europa.eu/eli/dir/2009/24/oj), Articles 5, 6 and 8
- [Regulation (EU) 2023/2854, the Data Act](https://eur-lex.europa.eu/eli/reg/2023/2854/oj)
- [Gadgetbridge](https://gadgetbridge.org/), open source app for wearables
