---
title: "Jeg fik min computer tilbage. Hvor var mine filer?"
date: 2026-12-15
lastmod: 2026-12-15
slug: "min-computer-og-min-backup"
translationKey: "min-computer-og-min-backup"
draft: false
authorship: "legacy-ai-drafted"
description: "På min fødselsdag var jeg uden min rygsæk. Da jeg fik den tilbage, ville Windows starte forfra. En personlig beretning om det, jeg kunne finde fra min telefon."
summary: "Jeg havde en plan for at genskabe min arbejdscomputer. Før jeg kunne bruge den, skulle jeg finde ud af, hvad der faktisk var gemt. Og hvor jeg skulle sætte netværkskablet i."
tags: ["DevOps", "Backup", "Git", "Obsidian"]
categories: ["Teknologi"]
author: "Evgeny Karpov"
ShowReadingTime: true
cta: "**Ved I, hvad der sker med jeres filer, hvis en computer forsvinder i morgen?** Den første samtale på 20 minutter er gratis. Vil I have styr på filer, backup og de AI-værktøjer, I bruger i hverdagen, giver en [AI-afklaring til 4.500 kr.](/ai-raadgivning/#priser) jer en skriftlig plan med pris."
---

På min fødselsdag fyldte jeg 35. Et af de spørgsmål, der optog mig den weekend, var, hvornår jeg kunne få min rygsæk tilbage.

Mandag den 14. december fik jeg den. Min ASUS Zenbook lå i den. Jeg tændte den og blev mødt af en sætning, jeg har set mange gange før og aldrig skænket en tanke.

> Lad os oprette forbindelse til et netværk

Det er en helt almindelig besked, når man pakker en ny computer ud. Det her var min arbejdscomputer.

![Min Zenbook på bordet med Windows’ netværksopsætning på skærmen.](/images/zenbook-mandag.jpg)

## Det, der lå i tasken

Siden maj har jeg arbejdet på hjemmesiden for Vintønden på Frederiksberg. Det er i den forbindelse, jeg kender Emil og Louise. Hvis du har læst med her på det sidste, har du måske set mig skrive om nogle af de ting, jeg laver for små virksomheder.

På en bar kan en fejl i en oversættelse betyde, at en gæst har læst hele siden på engelsk, trykker på knappen for at bestille et bord og pludselig står midt i en dansk formular. Det var en af de ting, jeg arbejdede med. Jeg har også siddet med en spansk udgave, en kalender med tilbagevendende arrangementer og spørgsmålet om, hvordan man viser, hvad der sker i aften, hvis aftenen slutter klokken fem i morgen.

Jeg er blevet ret glad for den slags opgaver. Man kan sætte sig på en stol med sin telefon og prøve at bestille et bord på det sted, man sidder.

I løbet af min fødselsdagsweekend opstod der en konflikt omkring min rygsæk hos Vintønden. Jeg ville have den udleveret og var uden den i flere dage. I den lå også medicin, jeg havde brug for. Det er så meget, jeg har lyst til at dele om den del.

Da jeg mandag prøvede at finde mine filer og programmer, kunne jeg ikke finde dem. For mig så det ud, som om computeren var blevet nulstillet. Det havde jeg ikke givet nogen lov til. Jeg fotograferede skærmen, anmeldte forløbet til Københavns Politi og sendte senere samme dag en præcisering af, hvad jeg havde undersøgt.

Jeg ved ikke, hvordan eller hvornår computeren er endt i den tilstand. Jeg ved heller ikke, hvem der eventuelt har nulstillet den. Billedet viser, hvad jeg sad med mandag. Det er grænsen for, hvad jeg kan dokumentere med det.

## Det grønne flueben

Jeg havde en eksamen i anvendelse af kunstig intelligens samme uge. Mit projekt hedder [Repo Radar](https://github.com/Nextoz/repo-radar). Fristen for aflevering var mandag klokken 12.

Da jeg gennemgik min mail med en AI-assistent, dukkede der en påmindelse op om fristen. Ingen kvittering. I min egen opgaveliste stod afleveringen stadig åben. Assistenten nåede at skrive et udkast til en mail, hvor jeg bad min underviser om udsættelse.

Så åbnede jeg WISEflow på telefonen.

**Afleveret. 13. december kl. 14.25.15.**

Jeg havde afleveret om søndagen. Mailen om udsættelse blev aldrig sendt.

Det er lidt pinligt at fortælle, når man selv bygger systemer, der skal give folk overblik. Jeg havde lige brugt to kilder til at gøre mig nervøs. Den tredje havde haft svaret hele tiden.

## En frisk dato på en gammel bekymring

Jeg bruger Obsidian som min anden hjerne. Der ligger projektnoter, arbejdsbeskrivelser og de små beslutninger, som jeg godt ved, at jeg ellers kommer til at bruge en halv dag på at træffe én gang til.

Jeg har skrevet en vejledning til at genskabe min arbejdsstation. Den indeholder blandt andet rækkefølgen for installation af værktøjer, placeringen af mit arkiv og de planlagte opgaver, der skal tage backup. Fra min telefon kunne jeg finde selve vejledningen i Google Drive. Det var en lettelse. Jeg havde åbenbart forudset, at den en dag skulle kunne læses et andet sted end på den maskine, den handlede om.

Så fandt jeg tre spor.

- **9. december kl. 00.21.** En automatisk mail fortalte, at synkroniseringen til GitHub var fejlet 12 gange i træk.
- **11. december kl. 01.36.** I mit private Git-arkiv ligger der igen en automatisk synkronisering af noter. Der var altså kommet indhold igennem efter advarslen.
- **14. december kl. 10.24.** Endnu en ændring. Denne gang fra Vault Companion, den app jeg bruger til at skrive i mit arkiv fra telefonen.

Den sidste dato så fantastisk ud. En backup fra samme morgen!

Så læste jeg, hvilken fil der var ændret. Det var min dagbog for mandag. Telefonen havde gemt en ny registrering. Den kunne sagtens gøre det, selv om der lå tre dages arbejde i en lokal mappe på min computer, som aldrig var nået nogen steder hen.

De tre dage er et eksempel. Jeg mangler stadig at gøre op, hvilke lokale ændringer der faktisk er væk.

Det spørgsmål, jeg nu stiller til hvert projekt, er meget konkret. **Kan jeg åbne den sidste ændring, jeg kan huske at have lavet, på en anden maskine?**

## Den dyreste fil kan være meget lille

Jeg kan hente en ny kopi af VS Code. Det er straks sværere at huske, hvilken lille ændring jeg lavede en sen aften for at få et script til at køre automatisk, også når terminalen var lukket.

I mine egne noter fandt jeg et godt eksempel. Jeg havde på et tidspunkt to mapper, som begge lignede mit rigtige Obsidian-arkiv. Den ene var en ældre kopi med 242 noter. Obsidian åbnede den gamle, mens mit aktuelle arbejde lå i den anden. Begge mapper kunne åbnes. Begge indeholdt mine ting.

Man kan altså komme temmelig langt med en gendannelse og stadig sidde og arbejde i den forkerte mappe.

Når jeg kan gå videre med gendannelsen, vil jeg derfor hente kopierne fra Drive og GitHub ned hver for sig og holde den automatiske synkronisering slukket. Jeg vil sammenligne konkrete filer, åbne et par projekter og køre dem. Først når jeg har valgt den kopi, jeg vil arbejde videre i, giver det mening at lade den skrive tilbage til de andre.

Lige nu har jeg også brug for at få afklaret, hvordan eventuelle spor på den oprindelige disk bedst bevares. Jeg har spurgt politiet og bedt en advokat om en vurdering. Jeg kan endnu ikke sætte et beløb på tabet.

## Et kabel

Midt i alt det her sad jeg stadig med Windows, der gerne ville på nettet. Listen over trådløse netværk var tom. På skærmen var der en knap, hvor jeg kunne installere en driver.

Jeg fandt et sted med et netværkskabel.

Jeg kiggede på venstre side af computeren. Så på højre. Jeg tog faktisk billeder af begge sider og bad en AI om at kigge med.

Jeg har en vejledning til, hvordan jeg genopbygger en udviklermaskine med PowerShell, Git, Docker og flere forskellige AI-værktøjer. Jeg har automatiske backups og en app, jeg selv har skrevet, så jeg kan komme til mine noter fra min telefon.

Jeg har ikke et stik til et netværkskabel.

Jeg har skrevet den første rettelse til min vejledning i hovedet.

**Læg en USB-C-adapter i tasken.**
