---
title: "Reverse engineering with AI: the 191-kroner ring"
date: 2026-11-11
lastmod: 2026-12-18
slug: "reverse-engineering-with-ai"
translationKey: "reverse-engineering-med-ai"
draft: false
authorship: "legacy-ai-drafted"
description: "I bought a cheap smart ring, got a different model than expected and used AI to map its Bluetooth protocol. Here is the method, the mistakes and the rules."
summary: "AI makes it much cheaper to read an unknown protocol. It does not make it cheaper to prove you read it correctly. A story with a smart ring, a Windows PC and a coding agent."
tags: ["AI", "AI Agents", "Reverse Engineering", "Bluetooth", "Security", "Data Ownership"]
categories: ["AI", "Security"]
author: "Evgeny Karpov"
ShowReadingTime: true
cta: "**Do you have a system or device you can't get your own data out of?** The first 20-minute call is free. An [AI assessment for DKK 4,500](/en/ai-consulting/#prices) gives you a written assessment of what is possible and what it costs."
---

I ordered a smart ring for 191 Danish kroner (about 26 euros), shipping included.

The listing said "R09", and I expected a COLMI R09, because there is good open source for that one. I had prepared: a protocol table, two reference projects and a plan for getting the measurements into my own vault rather than a manufacturer's cloud.

Then the ring arrived.

The box said "SMART RING" and listed five model numbers with checkboxes. None of them was ticked, and R09 was not on the list. The manual asked me to install a completely different app from the one I had read about.

All my preparation fitted a different ring.

This post is about what I did next, and what I learned about using AI for reverse engineering. The short version: AI makes the reading much cheaper. The proof costs the same as before.

## Why not just use the manufacturer's app?

There were three reasons.

The app requires an account, and its privacy label mentions contact details and location. I want my sleep and heart-rate data, but I don't need anyone else to have it.

The Gadgetbridge developers have also reported that an app in the same family sends data to its cloud without TLS.

And the ring shows blood sugar. It has no sensor for that. According to the source code of the open-source app PulseLoop, the number is calculated from the user profile: sex, age, height and weight. Change the profile and the blood sugar changes.

That is not a measurement. It is a spreadsheet with Bluetooth.

## Step 1: Find out what you actually have

The first thing I asked my coding agent to do was not to fetch data. It was to work out which device was on the table.

A Bluetooth scan returned the name `SMART_RING` and a service with the id `0x56FF`. The ring receives commands on one characteristic and answers on another. Every message is 20 bytes, the command is in the first byte, and there is neither a checksum nor encryption.

The COLMI rings use a different service and 16 bytes with a checksum. So nothing in my prepared parsers could be reused.

That sounds like a detail, but it is where most projects like this go wrong. Had the agent been allowed to continue with the protocol we believed in, it would have sent commands to a device that understands something else by the same bytes.

## Step 2: Read what others have already found

I was not the first person with a ring like this. There is a write-up about the family, an open-source iPhone app (PulseLoop), a pull request to Gadgetbridge and an analysis of the manufacturer's SDK.

This is where AI is genuinely strong. Reading thousands of lines of Swift someone else wrote and pulling a protocol table out of them used to take days. Now it takes minutes.

It also found a contradiction. PulseLoop's documentation says the ring family has no temperature sensor. But the code reads a bitmask of the ring's features, where bit 10 means temperature. On my ring, bit 10 is set.

The documentation and the code disagreed, and neither could settle it. Only the ring could.

There was a dead end too. We found a protocol document from the manufacturer in a public repo. It described a different device family with a different service and different messages. It looked authoritative and was useless.

## Step 3: Ask the ring, but only with read commands

The lab itself is modest: a Windows PC, Python and the `bleak` library. The agent wrote a handful of small scripts to scan, send queries, fetch history and decode the answers.

The rules mattered more than the code:

- Queries first. Settings may only be changed with commands whose effect we already know, such as setting the clock.
- Every raw answer is saved exactly as it arrived.
- A written list of what must never be sent: anything on the ring's two firmware services, reset, unbinding and test mode.

That last list is not pedantry. The ring can update its firmware over the air. An agent that "just tries" an unknown command on the wrong service can turn the ring into a very small piece of jewellery.

## Step 4: Prove it against something you can see

The best finding came from a command documented as sleep history.

On my ring it answered with something else: one message per quarter of an hour, each with 15 small numbers. The hypothesis was steps per minute. But a hypothesis about bytes is cheap, and AI produces them in bulk.

The test was simple. We added up all the per-minute values for the day. The sum was 1459. The ring's own daily total, fetched with a completely different command, also said 1459.

<figure>
  <a href="/images/ring-frame-decoded.svg" aria-label="View the diagram at full size">
    <img src="/images/ring-frame-decoded.svg" alt="A 20-byte Bluetooth message taken apart: the first byte is the command 0x10, the next four are a timestamp, and the last fifteen are steps per minute. The sum for the day is 1459, the same as the ring's own total." width="760" height="594" style="height: auto;" loading="lazy">
  </a>
  <figcaption>One message from the ring (labels in Danish). The bytes and per-minute values are an example; the layout and the sum are from my own ring.</figcaption>
</figure>

Only then was it knowledge and not a guess. And it was data the open-source app did not decode.

The counterexample is just as instructive. Another command returns five numbers every half hour. The first two look like blood pressure. The last three might be fatigue, stress and HRV, in some order.

A language model will happily label them with great confidence. In my notes they are still marked unverified until they are compared with the manufacturer's app for the same period.

Temperature got the same treatment. The decoder only accepts values that land between 30 and 43 degrees after scaling. Everything else is shown as nothing, but stays in the raw log so it can be decoded properly later.

## What didn't work

**Measuring on command.** From the PC we could not start a heart-rate measurement. The ring echoed the command as an acknowledgement, but the LED stayed off and no data came. We tried several variants of the start sequence.

My contribution was to sit with the ring on my finger and say "no, it still isn't lit". The agent cannot see an LED. In this project I was its sensor.

**The ring stopped measuring.** That same evening there was no light, no new measurements, and the step counter stood still while I walked around. My first thought was that we had broken it.

The log said otherwise. The first command from the PC was sent at 18:57. The 18:45 measurement was already missing. The fault started before we touched the ring.

A factory reset in the manufacturer's app fixed it, and wiped the ring's history at the same time.

I took two things away from that. Timestamp everything, because it is the only alibi you have. And fetch data often, because the device is not an archive.

## From protocol to app, without a Mac

The protocol was mapped in an evening. The next day an app build was ready.

I forked PulseLoop, which is published under CC BY 4.0, and had the agent add what we had found: seven days of history, steps per quarter hour, a raw log of every message for 30 days, editable sleep windows and a shortcut that hands the data on to my own system. No account and no cloud.

There was one practical problem: I have a Windows PC, and an iPhone app has to be built on a Mac.

The solution was a macOS runner in GitHub Actions that tests the code and builds the app. I install the result from Windows with a free signature that expires every seven days.

The iOS simulator has no Bluetooth. So every real test happens on my own phone with the ring on my finger. The agent writes the code, CI builds it, and I am the test environment.

## What AI is good and bad at in reverse engineering

After this project, this is how I would divide it.

**AI is good at:**

- reading unfamiliar code and documentation quickly and across sources
- writing throwaway tools: a scanner, a decoder, a script to fetch history
- suggesting how bytes might be split up
- keeping a lab journal, so you know the next day what has been tested

**AI is bad at:**

- telling the difference between what it knows and what it guesses. Both are phrased with the same confidence.
- seeing the physical world. Is the LED on? Is the ring on a finger? Only the human knows.
- noticing that a source is wrong. It inherits errors from documentation that looks official.
- stopping. An agent wants to keep going, even when the next step is a command nobody knows the effect of.

That changes the division of labour. The bottleneck used to be reading and understanding. Now the bottleneck is checking.

## My rules

1. **Identify before you reuse.** The name in the listing is not the device's identity.
2. **Read other people's work first.** Most of it has been found by someone. Credit them, and respect the licence.
3. **Start with read commands.** Write down what must never be sent before the agent gets access.
4. **Keep the raw answers.** Build test data from what the device actually sent. Never invent it.
5. **A parser is only right when it agrees with something independent.** A total, a screen in the original app or another measurement.
6. **Mark everything as verified or unverified.** Even when it is tempting not to.
7. **Don't experiment on the device you depend on.** If you want to try your own firmware, buy another ring.
8. **Keep raw data private.** My recordings contain the device's address and health data. They never go into a repo.

## It's not just rings

I have used a ring as the example, but the method is the same when you face a legacy system without documentation, a file format from a vendor that has shut down, or an integration with an API nobody can explain any more.

For a platform engineer, that is a fairly ordinary working day. The difference is that it now pays to understand systems you used to leave alone, because the reading was too expensive.

There is a flip side. A lot of cheap electronics has been protected by the fact that nobody could be bothered to look. The connection to my ring is unencrypted. According to the analysis of the manufacturer's SDK, firmware updates are fetched over plain HTTP with an MD5 sum as the only check.

If it takes me an evening to read the protocol, it takes others an evening too. That is no reason to panic. It is a reason to stop counting obscurity as security.

A final note: I worked on my own ring and my own data, stayed away from the firmware and built on open source with a named licence. I am not a lawyer, so check the rules yourself before you tinker with other people's software.

## My conclusion

The ring cost 191 kroner. What I got for the money was less a health product and more an exercise in finding out what a device actually does.

AI made the exercise possible in an evening. It read the sources, wrote the tools and kept the notes.

But every time something became knowledge, it was because of a check it could not perform itself: a sum that matched, an LED that didn't light, and a timestamp that showed the fault came before us.

AI read the protocol. The ring had to confirm it.

## Read also

- [AI Agents Need Memory](/en/posts/ai-agents-need-memory/)
- [DevOps Is Not a Pipeline](/en/posts/devops-is-not-a-pipeline/)
- [AI-tokens er billige. Regningen er det ikke.](/posts/ai-tokens-er-billige-regningen-er-det-ikke/) (in Danish)

## Sources

- [PulseLoop iOS](https://github.com/saksham2001/PulseLoopiOS) (CC BY 4.0), which my fork builds on
- [My fork: Nextoz/PulseLoopiOS](https://github.com/Nextoz/PulseLoopiOS)
- [Write-up about the 56ff rings](https://sakshambhutani.xyz/hacking/2_hacking/)
- [Gadgetbridge pull request #5326](https://codeberg.org/Freeyourgadget/Gadgetbridge/pulls/5326)
- [Pipeliner/jring-client](https://github.com/Pipeliner/jring-client), analysis of the manufacturer's SDK
- [bleak](https://github.com/hbldh/bleak), Bluetooth LE for Python
