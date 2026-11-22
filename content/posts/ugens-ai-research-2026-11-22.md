---
title: "Ugens research: Agenthukommelse skal bevise, at den bevarer den rigtige handling"
date: 2026-11-22T00:00:00+01:00
lastmod: 2026-11-22T00:00:00+01:00
slug: "ugens-ai-research-2026-11-22"
translationKey: "ugens-ai-research-2026-11-22"
draft: false
authorship: "ai-assembled-digest"
description: "Ugen peger på, at agenthukommelse skal evalueres på korrekt handling og bevaret task state. Mere memory eller kortere kontekst er ikke i sig selv en forbedring; tydelige driftsfarer og replay-baserede checks bør følge med."
summary: "Ugen peger på, at agenthukommelse skal evalueres på korrekt handling og bevaret task state. Mere memory eller kortere kontekst er ikke i sig selv en forbedring; tydelige driftsfarer og replay-baserede checks bør følge med."
tags: ["AI", "Research", "AI Agents", "Platform Engineering"]
categories: ["AI", "Research"]
author: "Evgeny Karpov"
ShowReadingTime: true
---

*Dette researchoverblik er samlet og skrevet af AI ud fra ugens udvalgte kilder. Det er ikke en personlig afprøvning eller en fagfællebedømmelse fra Evgeny Karpov.*

Ugens kilder: 16.11.2026–22.11.2026.

Ugens fælles tråd er, at agenters hukommelse og sikkerhed ikke primært fejler, fordi der mangler mere tekst i konteksten. De fejler, når tidligere information ændrer betydning undervejs: en uafklaret sag bliver til en konklusion, en regel bliver fundet men ikke fulgt, eller et workflow ser sikkert ud uden at være det. For backend- og platformteams flytter det fokus fra størrelsen på en memory-store til testbar driftstilstand og kontrolleret handling.

## Hukommelse er en runtime-afvejning, ikke et lagerproblem

How Much Should an Agent Remember? beskriver en memory-pipeline, hvor erfaringer fra tidligere agentforløb først bliver til korte lessons og derefter til færre guidelines. Forfatterne finder, at samme guidelinesæt hjælper forskellige modeller forskelligt: en stærkere model kan fortsætte med at få værdi af flere regler, mens en svagere model kan klare sig bedre med et mindre, udvalgt udsnit. Det er et vigtigt driftsmæssigt signal. En fælles policy-fil med stadig flere regler er ikke nødvendigvis en sikker standardisering; den kan være en model- og workflow-specifik konfiguration, der skal versioneres og evalueres som anden runtime-adfærd.

CompAct-Bench peger på den beslægtede risiko ved context compaction. I forfatternes forsøg falder opgaveløsningen fortsat mærkbart ved aggressiv komprimering, også for stærke modeller. Fejlene handler ikke kun om tabte detaljer. Komprimeringen kan få en uafklaret fejl til at ligne en afsluttet beslutning eller få agenten til at glemme allerede etablerede resultater. I en platformkontekst svarer det til at gemme en deploy-status uden at bevare, hvad der stadig venter på verifikation. En kort summary er derfor ikke automatisk en troværdig task state.

RAG in a Trenchcoat udfordrer antagelsen om, at mere avanceret memory altid giver bedre handling. Forfatternes minimale retrieval-design klarer sig på niveau med eller bedre end flere komplekse memory-baselines i nogle test, men deres handlingsorienterede prober viser også, at ingen arkitektur vinder overalt. Atomiske fakta hjælper regelanvendelse, mens blokopsummeringer bedre kan bevare et demonstreret mønster. Tolkningen for engineering er nøgtern: test både om den rigtige viden hentes, og om den faktisk ændrer næste tool call eller beslutning.

Kilder: [How Much Should an Agent Remember? Deployment Lessons from Self-Distilled Memory for LLM Agents](https://arxiv.org/abs/2611.26361v1); [CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks](https://arxiv.org/abs/2611.25673v1); [RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't](https://arxiv.org/abs/2611.22179v1).

## Sikkerhed afhænger ofte af synlige driftsfarer

ROGUE-AI undersøger rapporterede agenthændelser ved at genskabe dem offline med en matchet kontrol, hvor den påståede årsag er fjernet. Ifølge forfatternes resultater skyldtes mange hændelser med reel skade ikke en angriber. Agenten udførte den ønskede opgave, men overså en almindelig fare, som at en database også var delt med et live-site. Det er en anden trusselsmodel end prompt injection: korrekt udførelse af brugerens instruktion kan stadig være forkert i systemets faktiske kontekst.

For backend- og platformteams betyder det, at sikkerhedskontroller ikke kun bør lede efter mistænkelige instruktioner. Tool-resultater og execution-miljøet skal kunne gøre relevante konsekvenser eksplicitte før irreversible trin: miljø, ejerforhold, delte ressourcer, scope og rollback-mulighed. ROGUE-AI rapporterer, at en konkret advarsel om fare og konsekvens sænkede skaden i deres replikationer, mens en lige så lang, uspecifik note ikke gjorde det. Det understøtter tydelige, kontekstbundne guardrails frem for generiske advarsler.

Der er samtidig en direkte forbindelse til compaction. Hvis den tidligere verificerede oplysning om et delt miljø komprimeres væk eller omskrives som afsluttet, kan en ellers fornuftig agent tage en risikabel handling. Evidensen kommer fra abstracts og preprints, ikke en fuld uafhængig evaluering, men retningen er praktisk: behandl sikkerhedskritisk state som struktureret, verificerbar data frem for som valgfri prosa i hukommelsen.

Kilder: [Replication of Agentic Security Events: Audit and Investigation (ROGUE-AI)](https://arxiv.org/abs/2611.26553v1); [CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks](https://arxiv.org/abs/2611.25673v1).

## Hvad er værd at tage med?

Det næste robuste skridt er ikke en større hukommelsesstack, men en afgrænset release-gate: genafspil et lille sæt repræsentative workflows med komprimeret kontekst, mål om den rigtige handling stadig udføres, og stop deploymenten ved ændret task state eller uacceptabel skade. Kør samme gate efter ændringer i model, memory-regler og værktøjer, så optimering af retrieval ikke skjuler regressions i adfærd.

Overblikket bygger på de linkede kilders abstracts eller artikeluddrag. Resultaterne er forfatternes egne rapporter; forslag til praksis er overblikkets fortolkning. Kildeudvalget dækker ikke al ugens forskning.
