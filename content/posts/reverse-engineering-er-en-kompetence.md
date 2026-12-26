---
title: "Fra en ring til en virksomhed: reverse engineering er en kompetence"
date: 2026-12-18
lastmod: 2026-12-18
seoTitle: "Hvad er reverse engineering? Et eksempel med en smart ring"
slug: "reverse-engineering-er-en-kompetence"
translationKey: "reverse-engineering-er-en-kompetence"
draft: false
authorship: "legacy-ai-drafted"
description: "Hvad reverse engineering er, hvorfor det er lovligt og almindeligt, når det gøres rigtigt, og hvorfor jeg tror, evnen til at forstå andres teknik er grundlaget for nye produkter."
summary: "En billig smart ring lærte mig, at det at forstå en ukendt teknologi nu tager en aften frem for en måned. Det er ikke et hack. Det er en kompetence, man kan bygge produkter og en virksomhed på."
tags: ["AI", "Reverse Engineering", "Bluetooth", "Data Ownership", "Open Source", "Startup"]
categories: ["AI", "Security"]
author: "Evgeny Karpov"
ShowReadingTime: true
cta: "**Har I et system eller en enhed, I ikke kan få jeres egne data ud af?** Den første samtale på 20 minutter er gratis. En [AI-afklaring](/ai-raadgivning/#priser) til 4.500 kr. ekskl. moms giver jer en skriftlig vurdering af, hvad der kan lade sig gøre, og hvad det vil koste.\n\nEr du investor eller mulig partner, fortæller jeg gerne mere om det, jeg bygger, i en fortrolig samtale."
contactSource: "reverse engineering"
---

I november skrev jeg om [ringen til 191 kroner](/posts/reverse-engineering-med-ai/). Det indlæg handlede om metoden: hvordan jeg med en coding agent kortlagde Bluetooth-protokollen i en billig smart ring på en aften.

Dette indlæg handler om, hvad det forløb fik mig til at gøre bagefter.

Jeg er gået i gang med at bygge en virksomhed på det. Ikke på ringen som sådan, men på den evne, ringen viste mig, at jeg har: at forstå en dårligt dokumenteret teknologi og bygge noget bedre ovenpå.

Detaljerne om produktet holder jeg for mig selv lidt endnu. Men selve ideen bag kan jeg godt forklare, og det er den, dette indlæg handler om.

## Hvad er reverse engineering?

Reverse engineering betyder at arbejde baglæns. Man starter med et færdigt produkt og finder ud af, hvordan det virker.

En kok, der smager en ret og regner opskriften ud, laver reverse engineering. Det samme gør en mekaniker, der åbner motorhjelmen på en bil, hun aldrig har set før, og en arkæolog, der finder ud af, hvordan et redskab blev brugt.

I software og elektronik ser det sådan ud:

1. **Observér.** Hvad sender enheden, og hvad svarer den? Man lytter til trafikken mellem en ring og dens app, eller mellem to systemer.
2. **Find mønstret.** Hvilken byte er kommandoen? Hvor står tidsstemplet? Hvad ændrer sig, når man går en tur?
3. **Lav en hypotese.** "Disse 15 tal er skridt pr. minut."
4. **Kontrollér den.** Læg tallene sammen, og sammenlign med noget, der er målt på en anden måde. I mit tilfælde ringens egen totaltæller for dagen, som hentes med en helt anden kommando.
5. **Byg.** Når man ved, hvordan noget virker, kan man skrive sin egen app, integration eller analyse til det.

Det handler ikke om at bryde ind. Det handler om at forstå noget, der allerede ligger på ens eget bord.

**Kan I ikke få jeres egne data ud af et system eller en enhed?** Lad os tage en gratis samtale på 20 minutter om, hvad I gerne vil have adgang til. [Kontakt mig](/kontakt/), eller [se, hvad en AI-afklaring indeholder og koster](/ai-raadgivning/#priser).

## Andre har gjort det før mig

Jeg startede ikke fra nul, og det er en vigtig del af historien.

Udvikleren Saksham Bhutani har skrevet en fin gennemgang af, hvordan han [kortlagde protokollen i en smart ring til 7 dollar fra AliExpress](https://sakshambhutani.xyz/hacking/2_hacking/). Det er den samme ringfamilie som min.

Han lyttede til Bluetooth-trafikken mellem ringen og den officielle app med en lille USB-sniffer og Wireshark. Ud fra de optagelser kortlagde han cirka 25 kommandoer: tid, skridt, puls, iltmætning, batteri og så videre. Han skrev et lille kommandolinjeværktøj i Python og brugte selv en AI-model til at hjælpe med at analysere optagelserne. Han står også bag PulseLoop, en open source-app til iPhone til de samme ringe.

Og så delte han det hele åbent: noter, protokoltabel og kode.

Det er sådan, feltet fungerer. Én person kortlægger noget, deler det, og den næste kan bygge videre. Min egen ring viste sig at gøre nogle ting anderledes end beskrevet. Det, jeg fandt, byggede jeg ind i min egen kopi (en fork) af PulseLoop, som er udgivet under CC BY 4.0-licensen.

Den kultur er også grunden til, at du i dag kan bruge et smartwatch med en open source-app som Gadgetbridge, åbne Word-filer i andre programmer end Word og dele filer mellem Windows og Linux. Alt det startede med, at nogen satte sig ned og fandt ud af, hvordan noget virkede.

## Er det lovligt?

Ofte, ja, inden for klare rammer. Det er værd at sige tydeligt, fordi reverse engineering tit bliver forvekslet med indbrud i systemer. Det er to helt forskellige ting.

EU-retten giver plads til reverse engineering i flere sammenhænge, men altid med betingelser:

- **Forretningshemmeligheder.** EU's direktiv om forretningshemmeligheder regner det som lovligt at observere, undersøge, skille ad eller teste et produkt, man lovligt har anskaffet, så længe man ikke er bundet af en gyldig aftale, der begrænser det.
- **Software.** EU's softwaredirektiv giver den, der lovligt bruger et program, ret til at observere og teste, hvordan det fungerer, mens man bruger det. Selve koden må kun analyseres i snævre tilfælde: når det er nødvendigt for at få et selvstændigt program til at fungere sammen med det, oplysningerne ikke findes andre steder, og resultatet ikke bruges til at lave et konkurrerende program.
- **Data.** EU's dataforordning (Data Act), som har gældt siden september 2025, giver brugere af forbundne produkter ret til at få adgang til de data, deres enheder skaber, med visse undtagelser.

Retningen er tydelig: Man skal kunne forstå det, man har købt, og få adgang til de data, ens egne enheder skaber.

Men lovligt betyder ikke, at alt er tilladt. Derfor arbejder jeg efter nogle faste principper, og de er en del af forretningen, ikke en fodnote:

- Jeg arbejder kun på enheder og systemer, jeg selv lovligt ejer, eller som en kunde ejer og har bedt mig undersøge.
- Jeg omgår ikke kryptering, kopibeskyttelse eller adgangskontrol.
- Jeg skriver min egen kode og genbruger kun open source under dens licens, med kredit til dem, jeg bygger videre på.
- Jeg behandler kun data, jeg har lov til at behandle.
- Finder jeg et sikkerhedsproblem, fortæller jeg det til producenten, før jeg fortæller det til andre.

Jeg er ikke jurist, og dette er ikke juridisk rådgivning. Når en opgave ligger tæt på en grænse, spørger jeg en jurist. Men det meste af denne slags arbejde er hverken hemmeligt eller kontroversielt. Det er ingeniørarbejde.

## Hvad AI har ændret

Reverse engineering er ikke nyt. Det, der er nyt, er prisen.

Det dyre har altid været læsearbejdet: at gennemgå tusindvis af linjer andres kode, sammenholde gamle forumindlæg, skrive engangsværktøjer og holde styr på, hvad man har testet. Det tog typisk uger. I mit forløb tog det en aften.

Ringens protokol blev kortlagt på en aften. Dagen efter lå der en fungerende app, bygget uden at jeg ejer en Mac og testet på min egen telefon. Den kunne noget, den oprindelige open source-app ikke kunne: hente skridt minut for minut, som vi havde afkodet og kontrolleret mod ringens egen dagstotal, plus syv dages historik og en rå log over alt, ringen sendte.

Men AI gør ikke det hele. I mit forløb var det mig, der sad med ringen på fingeren og kunne se, at dioden ikke lyste. Det var mig, der besluttede, hvilke kommandoer der aldrig måtte sendes. Og hver gang en hypotese blev til viden, skete det, fordi vi kontrollerede den mod noget uafhængigt.

Flaskehalsen er flyttet fra at læse til at kontrollere. Og at kontrollere ordentligt er et håndværk.

## Hvorfor det er en forretning

Her er den del, der handler om fremtiden.

Verden er fuld af teknologi, der er god nok, men svær at bygge videre på:

- Billig hardware med udmærkede sensorer og dårlige apps.
- Enheder, hvor brugerens data ender i en producents cloud og er svære at få fat i.
- Ældre forretningssystemer, som ingen længere kan forklare, men som virksomheden stadig kører på.
- Leverandører, der er lukket, og filformater, ingen har dokumentation til.

I alle tilfælde er hardwaren eller systemet ikke problemet. Problemet er, at ingen forstår det godt nok til at bygge videre.

Hvis man kan forstå en ukendt teknologi på en aften i stedet for en måned, ændrer regnestykket sig. Pludselig kan det betale sig at bygge nye produkter til eksisterende hardware og at hjælpe virksomheder med at få deres egne data ud af systemer, de selv ejer.

Det er det, jeg bygger en virksomhed på. Ikke én ring, men en metode:

1. **Identificér**, hvad man faktisk har.
2. **Kortlæg**, hvordan det virker, med AI til at læse og et menneske til at kontrollere.
3. **Kontrollér** hver antagelse mod noget uafhængigt.
4. **Byg** et produkt, der er bedre, mere privat og mere åbent end det, man startede med.

Det, der gør metoden til mere end en hobby, er, at den kan gentages. Hvert forløb efterlader værktøjer, tjeklister, testdata og regler for, hvad der aldrig må sendes til en enhed. Det næste forløb starter derfor ikke fra nul.

Værdien ligger i det, jeg selv bygger: software, der giver folk kontrol over deres egne enheder og data, og som får systemer, der før stod hver for sig, til at arbejde sammen.

Ringen var det første eksempel. Jeg tror ikke, den bliver det sidste.

## Min konklusion

For et år siden ville jeg have kaldt det en weekendhobby at skille en smart ring ad. I dag tror jeg, det er et af de tydeligste eksempler på, hvad AI ændrer.

Det bliver meget billigere at forstå teknologi, man ikke selv har lavet. De, der kan gøre det hurtigt, ordentligt og lovligt, kan bygge produkter, som før var for dyre at lave.

Det er den kompetence, jeg bygger en virksomhed på. Ringen kostede 191 kroner. Det, den lærte mig, er mere værd.

## Læs også

- [Reverse engineering med AI: ringen til 191 kroner](/posts/reverse-engineering-med-ai/)
- [AI-agenter skal bruge hukommelse](/posts/ai-agenter-skal-bruge-hukommelse/)
- [Hvad koster en AI-konsulent?](/posts/hvad-koster-en-ai-konsulent/)

## Kilder

- [Saksham Bhutani: Hacking a $7 AliExpress Smart Ring](https://sakshambhutani.xyz/hacking/2_hacking/)
- [PulseLoop iOS](https://github.com/saksham2001/PulseLoopiOS) (CC BY 4.0)
- [saksham2001/Smart-Ring-Protocol](https://github.com/saksham2001/Smart-Ring-Protocol), protokolnoter og kode
- [Direktiv (EU) 2016/943 om forretningshemmeligheder](https://eur-lex.europa.eu/eli/dir/2016/943/oj), artikel 3
- [Direktiv 2009/24/EF om retlig beskyttelse af edb-programmer](https://eur-lex.europa.eu/eli/dir/2009/24/oj), artikel 5, 6 og 8
- [Forordning (EU) 2023/2854, dataforordningen (Data Act)](https://eur-lex.europa.eu/eli/reg/2023/2854/oj)
- [Gadgetbridge](https://gadgetbridge.org/), open source-app til wearables
