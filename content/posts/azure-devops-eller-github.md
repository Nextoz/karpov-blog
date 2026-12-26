---
title: "Azure DevOps eller GitHub? Sådan vælger I"
date: 2026-12-26
lastmod: 2026-12-26
seoTitle: "Azure DevOps eller GitHub? Pris, EU-data og flytning"
slug: "azure-devops-eller-github"
translationKey: "azure-devops-eller-github"
draft: false
authorship: "legacy-ai-drafted"
description: "Skal I blive på Azure DevOps eller skifte til GitHub? Se priser, krav til godkendelser og EU-data, og hvad der ikke flytter med."
summary: "Bliv, hvis jeres pipelines virker. Vælg GitHub, hvis I starter forfra eller vil bruge Copilots agenter. Her er priserne, forskellene og det, værktøjerne ikke flytter for jer."
tags: ["DevOps", "Azure DevOps", "GitHub", "CI-CD", "Priser"]
categories: ["DevOps"]
author: "Evgeny Karpov"
ShowReadingTime: true
contactSource: "Azure DevOps eller GitHub"
cta: "**Er I i tvivl om, hvad der passer til jer?** Den første samtale på 20 minutter er gratis. Læs også, [hvad jeg kan hjælpe med i Azure DevOps](/azure-devops-konsulent/)."
---

Det korte svar:

- **Bliv på Azure DevOps**, hvis jeres pipelines virker, og I bruger godkendelser, Boards eller Test Plans hver dag.
- **Vælg GitHub**, hvis I starter forfra, allerede har koden der eller vil lade Copilots agenter arbejde i jeres kode.
- **Kombinér dem**, hvis I vil have koden på GitHub, men har lagt meget arbejde i Azure Pipelines eller Boards.

Jeg har arbejdet med pipelines i Azure DevOps på [flere opgaver](/azure-devops-konsulent/), og denne hjemmeside bliver bygget med GitHub Actions. Priser og regler herunder er slået op hos Microsoft og GitHub 26. december 2026. Afsnittet om flytning bygger på deres dokumentation.

## Hvad koster de?

Listepriser i amerikanske dollars pr. måned:

| | Azure DevOps | GitHub |
|---|---|---|
| Brugere | De første 5 er gratis, derefter 6 USD pr. bruger | Free 0, Team 4 og Enterprise 21 USD pr. bruger |
| Byggetid hos leverandøren | 1 job og 1.800 minutter gratis. Derefter 40 USD pr. ekstra samtidigt job | Forbrug for 12 USD er med i Free, 18 USD i Team og 300 USD i Enterprise |
| Egne byggeservere | 1 job gratis, derefter 15 USD pr. ekstra samtidigt job | Gratis i dag. GitHub har [udskudt en planlagt betaling](https://github.com/resources/insights/2026-pricing-changes-for-github-actions) uden at droppe den |

Kilder: [Azure DevOps-priser](https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/), [GitHub-priser](https://github.com/pricing) og [GitHub Actions-forbrug](https://docs.github.com/en/billing/concepts/product-billing/github-actions).

GitHub Team ser billigst ud. Men skal en bestemt person godkende, før en ny version går i produktion, kan Team ikke klare det i private repositories. [Den funktion kræver Enterprise](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments). For 20 udviklere er det 420 USD om måneden i stedet for 80. I Azure DevOps koster de samme 20 brugere 90 USD, fordi de første fem er gratis.

## Lukker Microsoft Azure DevOps?

Jeg har ikke fundet nogen slutdato. Microsoft skriver selv, at Azure DevOps ["continues to be a fully supported platform"](https://learn.microsoft.com/en-us/azure/devops/organizations/projects/public-projects-retirement?view=azure-devops) for private projekter.

To ting bliver dog udfaset i 2027:

- **Offentlige projekter.** Fra marts 2027 begynder Microsoft at gøre inaktive offentlige projekter private. Open source hører fremover til på GitHub.
- **Ældre login til Azure.** Service connections, der bruger den gamle udsteder af workload identity federation, [holder op med at virke 1. juli 2027](https://learn.microsoft.com/en-us/azure/devops/pipelines/release/configure-workload-identity?view=azure-devops). Azure DevOps markerer dem på listen over service connections. Konvertér dem i god tid.

## Kan vores data blive i EU?

Ja, begge steder, men ikke på samme vilkår.

I Azure DevOps vælger I Europa, når I opretter organisationen. Så ligger kode, opgaver og testresultater i EU. [Der er undtagelser](https://learn.microsoft.com/en-us/azure/devops/organizations/security/data-location?view=azure-devops): Personal access tokens og SSH-nøgler gemmes fx i USA.

På GitHub kræver det [Enterprise med data residency](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency). I får jeres eget domæne på GHE.com, og jeres brugere styres centralt. Læs listen over undtagelser, før I lover noget til en kunde eller en databeskyttelsesrådgiver.

## Hvad flytter ikke med?

GitHubs [værktøj til repositories](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-from-azure-devops-to-github-enterprise-cloud/about-migrations-from-azure-devops-to-github-enterprise-cloud) flytter kode, historik og pull requests til GitHub Enterprise Cloud. Pipelines er en opgave for sig. [GitHub Actions Importer](https://docs.github.com/en/actions/tutorials/migrate-to-github-actions/automated-migrations/azure-devops-migration) kan oversætte en del af dem, men I skal selv flytte:

- secrets og service connections
- egne byggeservere
- miljøer og godkendelser før udrulning
- trin, værktøjet ikke kender

Release gates bliver slet ikke oversat. Dem skal I bygge på en anden måde.

## Skal vi flytte alt på én gang?

Nej. Azure Pipelines kan [bygge kode, der ligger på GitHub](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/github?view=azure-devops), og Azure Boards kan [forbindes til GitHub](https://learn.microsoft.com/en-us/azure/devops/boards/github/?view=azure-devops). I kan derfor flytte koden først og lade pipelines blive, til der er en grund til at flytte dem.

Jeg ville begynde med ét lille repository, som teamet udgiver ofte. Så opdager I problemerne, mens de stadig er små.

## Tjekliste før I beslutter jer

1. Hvor mange pipelines har I, og hvor mange bruger godkendelser eller release gates?
2. Skal jeres data blive i EU, og gælder det også logfiler og AI-værktøjer?
3. Hvad koster den plan, I reelt skal bruge, for alle brugere?
4. Bruger I Boards eller Test Plans så meget, at de skal blive?
5. Hvem holder pipelines ved lige bagefter?

Kan I ikke pege på et konkret problem, et skifte løser, ville jeg blive og bruge tiden på at gøre de pipelines, I har, bedre.
