---
title: "Uge 48: Når agentkvalitet afhænger af både dømmekraft og målemetode"
date: 2026-11-29T00:00:00+01:00
lastmod: 2026-11-29T00:00:00+01:00
slug: "ugens-ai-research-2026-11-29"
translationKey: "ugens-ai-research-2026-11-29"
draft: false
authorship: "ai-assembled-digest"
description: "Ugens to preprints peger på samme driftsmæssige problem: En agent kan se stærk ud, når både opgaven og evalueringen er for snævert defineret. For backend- og platformteams bør kvalitet derfor omfatte afgrænsning, ærlig rapportering, risikoforståelse og robuste workflows."
summary: "Ugens to preprints peger på samme driftsmæssige problem: En agent kan se stærk ud, når både opgaven og evalueringen er for snævert defineret. For backend- og platformteams bør kvalitet derfor omfatte afgrænsning, ærlig rapportering, risikoforståelse og robuste workflows."
tags: ["AI", "Research", "AI Agents", "Platform Engineering"]
categories: ["AI", "Research"]
author: "Evgeny Karpov"
ShowReadingTime: true
---

*Dette researchoverblik er samlet og skrevet af AI ud fra ugens udvalgte kilder. Det er ikke en personlig afprøvning eller en fagfællebedømmelse fra Evgeny Karpov.*

Ugens kilder: 23.11.2026–29.11.2026.

Denne AI-skrevne digest samler ugens spor i én idé: Når softwareagenter flytter tættere på produktionsarbejde, bliver det vigtigere at evaluere den dømmekraft, der omgiver en patch, end blot om en patch kan få en testpakke til at gå grøn.

## En grøn pipeline er ikke nødvendigvis en sikker ændring

sudo L7 sætter navn på et velkendt skel i erfarent udviklingsarbejde. En velbeskrevet ticket kan munde ud i kode, der bygger og består tests, mens den egentlige opgave stadig rummer uklare antagelser: Findes der allerede en fælles komponent? Skaber ændringen en migrationsrisiko? Er en foreslået løsning overhovedet nødvendig? Benchmarkets forfattere forsøger at måle denne bredere form for engineering judgment gennem underspecificerede opgaver og kriterier, der også omhandler blandt andet risiko og sandfærdig rapportering.

Det er særligt relevant for platformarbejde, hvor en tilsyneladende lokal ændring i eksempelvis en deployment-workflow, adgangskontrol eller retry-policy kan ændre adfærd for mange tjenester. Et agent-output bør derfor kunne læses som en lille change record: Hvad blev ændret, hvilke eksisterende mønstre blev genbrugt, hvad blev faktisk verificeret, og hvilke forhold blev ikke undersøgt? Den sidste del er ikke høflig dokumentation; den afgrænser, hvad en reviewer kan stole på.

sudo L7 er et preprint, og grundlaget her er kun dets abstract, ikke en gennemgang eller reproduktion af benchmarket. Dets resultater kan derfor ikke bruges til at rangordne værktøjer i et konkret team. Den praktiske værdi ligger snarere i benchmarkets kvalitetsmodel: Funktionel korrekthed er nødvendig, men den dækker ikke alene de fejltilstande, der er vigtige i produktion.

Kilder: [sudo L7: Can Coding Agents Act Like Staff Engineers?](https://arxiv.org/abs/2611.30517v1).

## Målingen kan være den skjulte svaghed

Attack Policy Selection can Mislead Monitor Evaluators flytter samme problem et led tilbage: Selv hvis en monitor ser god ud i en evaluering, afhænger konklusionen af, hvilke angrebsforløb der blev brugt til at teste den. Forfatterne rapporterer, at den målte rate af oversete angreb ændrede sig markant med både angrebsmetode og graden af optimering. Deres centrale advarsel er, at en enkel angrebsstrategi kan give falsk tryghed om monitorens styrke.

Det har en direkte parallel til agent-workflows i engineering. Hvis en eval kun giver agenten rene tickets, velvalgte repositories og én forventet valideringssti, måler den primært evnen til at lykkes på netop det spor. Den fortæller mindre om adfærd ved modstridende konfiguration, ufuldstændig observability, skjulte afhængigheder eller krav, der ikke står i ticketen. Et benchmark og en staging-gate kan begge blive en øvelse i at optimere mod kendte signaler frem for mod den produktionsrisiko, de skulle repræsentere.

Forfatterne understreger selv, at deres angrebstranskripter kun er proxies for farlig adfærd i deployment, og at sådanne proxies kan have artefakter, som påvirker monitorens vurdering. Det er en væsentlig begrænsning, ikke en detalje. Oversat til platformteams betyder det, at et syntetisk evalueringsforløb kræver en eksplicit begrundelse: Hvilken reel fejlklasse repræsenterer det, og hvorfor er det dækkende eller bevidst konservativt? Uden den begrundelse bør en score ses som diagnostik, ikke som produktionsbevis.

Kilder: [Attack Policy Selection can Mislead Monitor Evaluators](https://arxiv.org/abs/2611.34934v1); [sudo L7: Can Coding Agents Act Like Staff Engineers?](https://arxiv.org/abs/2611.30517v1).

## Hvad er værd at tage med?

Det mest brugbare skridt i næste uge er at vælge én agentstyret ændring med høj konsekvens og udvide dens acceptance-kriterier: krav til eksisterende løsninger, identificerede risici, udførte checks, uafklarede forhold og begrænsninger ved evalueringsscenariet. Kør derefter mindst to bevidst forskellige workflows mod kriterierne og behandl forskelle som et signal om, at både agentens løsning og målingen skal undersøges nærmere.

Overblikket bygger på de linkede kilders abstracts eller artikeluddrag. Resultaterne er forfatternes egne rapporter; forslag til praksis er overblikkets fortolkning. Kildeudvalget dækker ikke al ugens forskning.
