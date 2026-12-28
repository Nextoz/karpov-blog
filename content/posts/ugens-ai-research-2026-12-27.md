---
title: "Uge 52: Agenters skjulte execution bliver platformens nye kontrolflade"
date: 2026-12-27T00:00:00+01:00
lastmod: 2026-12-27T00:00:00+01:00
slug: "ugens-ai-research-2026-12-27"
translationKey: "ugens-ai-research-2026-12-27"
draft: false
authorship: "ai-assembled-digest"
description: "Agenters usynlige runtime-kode, kombinerede integrationsflader og ufuldstændig recovery flytter kontrollen fra patch-review alene til observerbar execution, capabilities og livscykluschecks."
summary: "Agenters usynlige runtime-kode, kombinerede integrationsflader og ufuldstændig recovery flytter kontrollen fra patch-review alene til observerbar execution, capabilities og livscykluschecks."
tags: ["AI", "Research", "AI Agents", "Platform Engineering"]
categories: ["AI", "Research"]
author: "Evgeny Karpov"
ShowReadingTime: true
---

*Dette researchoverblik er samlet og skrevet af AI ud fra ugens udvalgte kilder. Det er ikke en personlig afprøvning eller en fagfællebedømmelse fra Evgeny Karpov.*

Ugens kilder: 21.12.2026–27.12.2026.

Ugens preprints peger på samme driftsmæssige skifte: Agenters sikkerhed og kvalitet afgøres ikke kun af den synlige patch, men af hele kæden af runtime-kode, integrerede komponenter, memory og recovery efter fejl.

## Agentens arbejdsrum er nu en del af supply chain

Denne uges fælles tråd er, at agenters risiko ikke kun ligger i den patch, der ender i pull requestet. Karpov Blog læser udviklingen som et platformsspørgsmål: Når en agent kan hente dependencies, køre tests, aktivere skills og bruge værktøjer, bliver selve execution-forløbet en del af den software, der skal kontrolleres. Dette er en AI-udarbejdet digest baseret på abstracts fra nyere preprints, ikke en gennemgang eller reproduktion af de fulde studier.

What You Don't See Is What You Run beskriver “ephemeral software”: kode, som agenten skriver eller henter og kører, uden at den nødvendigvis indgår i den afleverede ændring. Forfatterne rapporterer, at sådanne kald forekommer i en betydelig del af undersøgte GitHub Agentic Workflows, og at en decoy-hemmelighed kunne lækkes via en installeret testdependency uden alarm fra den undersøgte detector. Deres pointe er ikke, at alle agentkørsler er kompromitterede, men at patch-, prompt- og kommandohistorik alene kan mangle den kode, der forklarer en hændelse.

SkillSpector peger på den samme grænse fra distributionssiden. En skill er ikke blot instruktionstekst; den kan samle metadata, permissions, dependencies og hjælpeprogrammer. Scannerens design med statiske analyser, manifestkontrol og advisory semantiske signaler er interessant som en publish- eller install-gate. Men forfatterne angiver selv, at de ikke kan dokumentere præcision eller recall uden et mærket korpus. Det taler for at bruge fund som reviewspor, ikke som automatisk bevis for sikkerhed eller usikkerhed.

Kilder: [What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents](https://arxiv.org/abs/2612.41217v1); [SkillSpector: A Pre-Publication Security Control for Agent Skills](https://arxiv.org/abs/2612.38115v1).

## Komponenter kan være uskadelige hver for sig og farlige sammen

Cross-Carrier Composition Attacks flytter reviewopgaven fra den enkelte integration til samspillet mellem dem. Studiet beskriver angreb, hvor to ændrede komponenter fra forskellige lag, eksempelvis skill, memory eller MCP-værktøj, passerer hver sin kontrol og først overskrider en sikkerhedsgrænse, når agenten bruger dem i samme opgave. For en platform betyder det, at et katalog med godkendte enkeltdele ikke automatisk giver en godkendt runtime-kombination.

Forfatterne rapporterer succesfulde angreb på en hold-out-model og undvigelse af de detectorer, der vurderede de enkelte carriers. Abstractet siger dog ikke, hvor repræsentative komponenterne eller miljøet er for en konkret virksomheds stack. Den praktiske læsning er derfor at modellere capabilities på tværs: Hvem kan læse kontekst eller secrets, hvem kan skrive til netværket, og hvilke kombinationer opstår i en workflow? Et review af skill, memory og tool bør også omfatte deres fælles dataflow.

Kilder: [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397v1).

## Korrekt output er ikke nok: bevar fixet, beskyt dataene

To andre preprints gør kvaliteten af en agentkørsel mere flerdimensionel. Patch-Conditioned Regression Recovery undersøger situationen, hvor en agent faktisk fikser den ønskede adfærd, men samtidig skaber en regression. På benchmarkets delvise succeser var fuld recovery fortsat svær på tværs af de testede modelfamilier. Det vigtige for backend- og platformteams er ikke benchmarkscoren i sig selv, men at en grøn deltest ikke nødvendigvis siger, om agenten kan reparere sin egen bivirkning uden at fjerne den oprindelige løsning.

PurpAgent argumenterer tilsvarende for at omsætte repository-evidens til konkrete security obligations i den samme coding-trajectory. Forfatterne rapporterer bedre fælles funktionel og sikkerhedsmæssig beståelse i deres evaluering, men resultaterne er knyttet til deres harness, benchmarks og execution-budget. Det er mere robust at gøre sikkerhedsforpligtelser eksplicitte i CI, såsom autorisationscheck, inputgrænser eller secret-håndtering, end at antage at en funktionelt god patch også er sikker.

Auth2State udvider perspektivet til agent memory. Studiet finder, at modeller kan følge givne autorisationer, men har svært ved løbende at udlede og fastholde dem, og at standard-ingestion kan afvige fra eksplicitte beslutninger. Især kan udløbne oplysninger forblive læsbare ved id efter senere sletning. Tallene bygger på syntetiske personas og et benchmark, så de kan ikke direkte oversættes til en produktionspolicy. Alligevel er livscyklussemantikken konkret: retention, expiry og deletion skal verificeres i lagerlaget og retrieval-stien, ikke kun beskrives i agentens instruktioner.

Kilder: [Patch-Conditioned Regression Recovery from Partial Success in Coding Agents](https://arxiv.org/abs/2612.41320v1); [PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651v1); [Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](https://arxiv.org/abs/2612.40465v1).

## Hvad er værd at tage med?

Et afgrænset næste skridt er at vælge ét agentdrevet CI-workflow med adgang til test- eller deployhemmeligheder og inden for den næste sprint kræve tre ting: isoleret execution uden standardadgang til hemmeligheder, en bevarende sessionrecord af downloads og udgående kald, samt en eksplicit recovery-check efter patchen. Det løser ikke komponentkombinationer eller hukommelsespolitik generelt, men gør én højrisikoflade både mere begrænset og mere undersøgelig.

Overblikket bygger på de linkede kilders abstracts eller artikeluddrag. Resultaterne er forfatternes egne rapporter; forslag til praksis er overblikkets fortolkning. Kildeudvalget dækker ikke al ugens forskning.
