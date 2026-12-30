---
contactSource: "projekter"
title: "Projekter og erfaring"
seoTitle: "DevOps, platform engineering og .NET: projekter og erfaring | Evgeny Karpov"
description: "Kundeprojekter, kontraktopgaver og de systemer, jeg selv bygger og bruger: .NET, Azure DevOps, Kubernetes, observability og AI-agenter."
summary: "Udvalgte projekter og erfaringer inden for DevOps, platform engineering, .NET backend, cloud, CI/CD, observability og AI-assisteret softwareudvikling."
translationKey: "portfolio"
schemaType: "portfolio"
lastmod: 2026-12-15
hidemeta: true
ShowReadingTime: false
ShowShareButtons: false
ShowWordCount: false
---

Jeg hjælper små og store virksomheder med at forbedre deres arbejdsgange og udvikle software. Jeg arbejder med .NET, Azure DevOps, cloud-infrastruktur og AI.

## Kontraktopgaver {#kontraktopgaver}

Jeg tager freelance- og kontraktopgaver i Storkøbenhavn, hybrid eller remote. For [Arbejdstilsynet](#arbejdstilsynet) (via twoday) var jeg med til at etablere et nyt testmiljø og forbedrede CI/CD-pipelines. På [MyPaperFlow](#mypaperflow) forbedrede jeg autoskaleringen med KEDA og Azure Service Bus.

Se [typiske opgaver og rammer](/freelance-konsulent/). Vil du se kode, så kig på [Repo Radar](https://github.com/Nextoz/repo-radar).

<div class="contact-cta">

**Har du en opgave?** Skriv til {{< contact-email subject="Kontraktopgave" >}} eller på LinkedIn. Vil I automatisere en arbejdsgang? Se [AI-rådgivning og priser](/ai-raadgivning/).

{{< contact-button subject="Kontraktopgave" label="Skriv om en opgave" >}}

</div>

---

## Projekter

{{< project-cards >}}

## Kort overblik

- **6+ års professionel erfaring med softwareudvikling**
- **Kernestack:** .NET, C#, Azure DevOps, SQL, REST APIs, Blazor
- **DevOps/platform:** CI/CD, Docker, Kubernetes, Helm, KEDA, Bicep, Terraform
- **Drift:** deployments, fejlsøgning, monitoring, logs, tracing, OpenTelemetry, OpenSearch
- **Domæner:** offentlig IT, lønsystemer, dokumentautomatisering, SAP-integration

---

## Vintønden — teknisk SEO, GEO og WordPress for en lokal bar {#vintonden}

**Område:** Teknisk SEO, GEO (synlighed i AI-assistenter), WordPress  
**Teknologier:** WordPress, PHP, WP-CLI, SSH, schema.org/JSON-LD, hreflang, Playwright

**Link:** [vintonden.dk](https://vintonden.dk/)

Vintønden er en bar på Frederiksberg, som jeg løbende løser opgaver for. Jeg arbejder direkte i deres WordPress-site og tager backup før hver ændring.

<figure class="shot-pair">
  <a href="https://vintonden.dk/bar-copenhagen-frederiksberg/"><img src="/images/projects/vintonden-en.webp" alt="Vintøndens engelske side." width="960" height="600" loading="lazy"></a>
  <a href="https://vintonden.dk/bar-copenhague-frederiksberg/"><img src="/images/projects/vintonden-es.webp" alt="Vintøndens spanske side." width="960" height="600" loading="lazy"></a>
  <figcaption>De engelske og spanske sider, jeg har lavet. Klik for at se dem live.</figcaption>
</figure>

### Mit bidrag

- Rettede bordbookingen på hjemmesiden
- Structured data til baren, events og ofte stillede spørgsmål
- Sider på dansk, engelsk og spansk med korrekt hreflang
- Oprydning i metadata og sitemap, verificeret mod det offentlige site
- Egne små WordPress-plugins i PHP
- En GEO-plan: hvilke kilder AI-assistenter bruger om baren, hvor fakta modsiger hinanden på tværs af platforme, og en fast test af synligheden

### Hvorfor det er relevant

Projektet viser, at jeg kan omsætte teknisk analyse til konkrete ændringer i produktion for en rigtig lokal virksomhed, og at jeg kan arbejde direkte med en kunde uden et team omkring mig.

---

## Torus — ekspertnetværk i regi af PharosBio {#torus}

**Område:** AI i life science, deployment, sikkerhed  
**Min rolle:** Deployment

**Link:** [pharos.bio](https://pharos.bio/)

Torus er et nyt ekspertnetværk i regi af PharosBio med folk fra biotech, forskning, AI, sikkerhed og DevOps. Torus skal kortlægge, hvordan arbejdet faktisk foregår, og rette det, der ikke virker. Vi starter med life science.

### Den første workshop

I november holdt vi den første workshop. Opgaven var at skrive de problemer op, vi selv har set på arbejdet. Det blev til 28 post-its, og ingen af dem handlede om, at AI-modellerne er for dårlige. De fleste handlede om det omkring modellerne: data, ejerskab, tillid og regler. Blandt andet:

- Viden, der forsvinder, når folk siger op
- CVE'er, som Defender finder. Hvem ejer dem?
- AI-genereret kode og analyser, der er svære at verificere
- »Hvad må vi dele med ChatGPT?«

### Min rolle

Jeg står for deployment: at det, vi bygger, også kører i drift bagefter. Det betyder, at en løsning skal kunne køre i kundens eget miljø, og at adgang, secrets og sårbare afhængigheder er på plads, før den går i drift.

### Hvorfor det er relevant

Mange AI-projekter stopper efter prototypen. Overgangen til drift er den del, jeg arbejder med, og i life science, hvor data ikke må slippe ud, er det den del, der afgør, om en løsning bliver brugt.

---

## twoday / Arbejdstilsynet — DevOps og Infrastruktur {#arbejdstilsynet}

**Område:** DevOps, infrastruktur, CI/CD, observability, offentlig IT  
**Teknologier:** Azure DevOps, Azure, Bicep, PowerShell DSC, IIS, OpenTelemetry, OpenSearch, C#/.NET

Hos twoday arbejdede jeg som DevOps- og infrastrukturkonsulent for Arbejdstilsynet på en større .NET- og Sitecore-baseret platform.

### Mit bidrag

- Byggede og forbedrede CI/CD pipelines og deployment flows
- Var med til at etablere og konfigurere et nyt testmiljø
- Understøttede monitoring, fejlsøgning og dokumentation
- Arbejdede med infrastrukturautomatisering og miljøopsætning
- Var med til at bygge bro mellem udvikling, drift og platform

### Hvorfor det er relevant

Erfaringen viser, at jeg kan arbejde i enterprise- og offentlig IT, hvor stabilitet, dokumentation, kontrollerede deployments og driftsforståelse er afgørende.

---

## MyPaperFlow — Cloud DevOps, Kubernetes og SAP-integration {#mypaperflow}

**Område:** DevOps, cloud-infrastruktur, dokumentautomatisering, SAP-integration  
**Teknologier:** Azure DevOps, Docker, Kubernetes, Helm, KEDA, Azure Service Bus, Azure, Bicep, Terraform, PostgreSQL, .NET

MyPaperFlow var en cloud-baseret dokument- og fakturaplatform med integration til SAP Business One.

### Mit bidrag

- Byggede og vedligeholdt Azure DevOps CI/CD-pipelines
- Arbejdede med Docker images, Kubernetes deployments og Helm-konfiguration
- Forbedrede autoskalering med KEDA baseret på Azure Service Bus queues
- Arbejdede med infrastructure as code i Bicep og Terraform
- Fejlsøgte deployments, identities, miljøer og cloud-komponenter

### Hvorfor det er relevant

Projektet viser praktisk DevOps-erfaring med rigtige cloud-systemer: mere end YAML, nemlig arbejdet med at bygge, deploye, skalere og drifte services i rigtige miljøer.

---

## DCAB — .NET-registersystem i den almene boligsektor {#dcab--offentligt-net-system}

**Område:** Backendudvikling, offentlig IT, data, registre  
**Teknologier:** .NET, C#, ASP.NET, Blazor, MSSQL, Azure DevOps, OpenShift, Elasticsearch

DCAB var et centralt registersystem inden for den almene boligsektor. Projektet involverede kompleks domænelogik, datakvalitet, integrationer og strukturerede leveranceprocesser.

### Mit bidrag

- Udviklede backend- og Blazor-features
- Arbejdede med REST APIs, domænelogik og datamodeller
- Understøttede releaseprocesser og Azure DevOps workflows
- Arbejdede med test, kvalitet og .NET-opgraderinger
- Bidrog til datamigrering og systemvedligeholdelse

### Hvorfor det er relevant

Projektet viser erfaring med forretningskritisk software, komplekse domæner og samarbejde i et større udviklingsteam.

---

## Visma Enterprise — Lønsystemer og legacy-modernisering

**Område:** Lønsystemer, forretningskritisk software, legacy-modernisering  
**Teknologier:** C#, ASP.NET, DB2, MSSQL, GitHub, TeamCity, Octopus Deploy, COBOL

Hos Visma Enterprise udviklede og vedligeholdt jeg funktionalitet til lønsystemer.

### Mit bidrag

- Udviklede og vedligeholdt lønfunktionalitet i C#
- Arbejdede med implementering af den nye ferielov
- Arbejdede med eSkattekort-integration og lønrelateret forretningslogik
- Analyserede produktionsfejl og omskrev legacy COBOL-logik
- Understøttede systemer hvor korrekthed direkte påvirkede lønudbetalinger

### Hvorfor det er relevant

Lønsystemer kræver præcision, ansvarlighed og forståelse for forretningskritisk software. Erfaringen viser, at jeg kan arbejde med legacy, komplekse regler og produktionsnær fejlsøgning.

---

## Scouts — planlagte agenter, der finder det relevante {#scouts}

**Område:** AI-agenter, automatisering, drift af planlagte jobs  
**Teknologier:** Python, PowerShell, Windows Task Scheduler, LLM API'er, Markdown, Git

Scouts er et sæt planlagte jobs, der hver morgen samler københavnske events, dagligvaretilbud og ny AI-research og skriver resultatet som Markdown i mit vault. Event-scouterne ender som ti kort om dagen i min app Vault Companion, hvor jeg swiper ja eller nej.

### Sådan virker det

- En billig model læser alle daterede events. En stærkere model vurderer kun shortlisten.
- Kilderne bliver målt: nye kilder prøves i 14 dage, stille kilder markeres, og døde kilder tages ud.
- Mine swipes ændrer, hvor stærk en interesse er, hvilke kilder der bliver, og hvad der søges efter næste gang.
- En ugentlig rapport sammenligner scouternes fund med en uafhængig websøgning, så jeg kan se, hvad de overså.
- Hvert job skriver en statusfil. Et job tæller først som kørt, når exit code og et friskt output siger det. At det står i Task Scheduler, er ikke nok.

### Hvorfor det er relevant

Det er et lille system i drift med de samme problemer som et stort: jobs, der fejler stille, kilder, der ændrer sig, og omkostninger, der skal holdes nede. Den dyre model bruges kun dér, hvor den gør en forskel.

---

## Ring-app — egne sundhedsdata uden leverandørens cloud {#ring-app}

**Område:** iOS, Bluetooth, dataejerskab  
**Teknologier:** Swift, iOS, Bluetooth LE, Shortcuts, GitHub Actions

**Kode:** [github.com/Nextoz/PulseLoopiOS](https://github.com/Nextoz/PulseLoopiOS)  
**Indlæg:** [Reverse engineering med AI: ringen til 191 kroner](/posts/reverse-engineering-med-ai/)

Jeg bruger en billig smart ring og ville eje mine egne data. Derfor har jeg forket open source-appen PulseLoop. Appen taler direkte med ringen over Bluetooth, uden konto og uden netværkskald til leverandøren, og data bliver på telefonen, indtil jeg selv eksporterer dem.

### Det har jeg tilføjet i min fork

- Syv dages historik og skridt pr. 15 minutter
- En rå log over ringens Bluetooth-frames i 30 dage, så jeg kan fejlsøge protokollen
- Søvnvinduer, der kan rettes i hånden
- En Shortcuts-handling, der sender ringens data videre til mit vault

Ændringerne er bygget med AI-agenter, som jeg styrer og reviewer. Hver release går gennem CI på GitHub og installeres på min egen telefon.

### Hvorfor det er relevant

Projektet viser, at jeg kan sætte mig ind i en fremmed kodebase på en platform, jeg ikke arbejder med til daglig, og levere ændringer, der er i brug hver dag. Det viser også, hvordan jeg tænker om data: de skal ligge et sted, jeg selv kontrollerer.

---

## Repo Radar — tidligt varsel for open source {#repo-radar}

**Område:** Data, automatisering, AI-vurdering kontrolleret af kode  
**Teknologier:** Python, GitHub GraphQL API, GitHub Actions, Claude API (integration under udvikling)

**Se den live:** [Repo Radar](https://radar.karpov.dk/)  
**Kode:** [github.com/Nextoz/repo-radar](https://github.com/Nextoz/repo-radar)

I en uge i november blev der oprettet næsten 2 millioner offentlige repositories på GitHub, og AI-kodeagenter gør det billigere end nogensinde at lave et nyt. Stjernetallet er det signal, de fleste bruger til at finde de gode, men det kan pustes op. Repo Radar ser derfor på, hvor hurtigt stjernetallet ændrer sig, ikke på hvor stort det er. Det er mit eksamensprojekt på et AI-kursus.

### Det kører i dag

- En collector i GitHub Actions har siden 13. november typisk gemt stjernetal flere gange i døgnet og noteret, hvilke repositories der er på GitHub Trending. Den følger nu over 90.000 repositories.
- En detektor finder repositories, der får stjerner markant hurtigere end normalt, og varsler først, når tendensen holder over mindst to målinger og mindst seks timer.
- En offentlig resultattavle sammenligner varslerne med GitHub Trending. Den 28. december 2026 var 18 varsler kommet før Trending, typisk omkring et døgn før, og 29 for sent. For 17 kunne rækkefølgen ikke afgøres. De fleste af de 1.883 varslede repositories var ikke set på Trending.
- Målingerne ligger som filer, der kun bliver tilføjet til, på en separat branch, så hvert fund kan genskabes fra de rå data.
- Testene af indsamling og detektion bygger på data, der er optaget fra GitHub, ikke på opdigtede repositories.

### Det første fund: en stjernefarm

<figure>
    <img src="/images/repo-radar/stjernefarm.png" alt="Graf over stjerner på 16 GitHub-repositories, der alle hedder ai-manus. Linjerne ligger oven i hinanden: alle stiger fra 52 til 268 stjerner på under et døgn den 13.-14. november, falder til omkring 150 den 15. november og til 92-97 den 29. november. Tre af dem forsvinder undervejs." width="1200" height="1200" style="height: auto;" loading="lazy">
</figure>

16 repositories med samme navn, oprettet inden for to minutter, gik fra 52 til 268 stjerner på under et døgn. Siden er stjernerne faldet igen, samtidig på dem alle, og tre af dem er forsvundet fra GitHub. Data viser ikke, hvem der gav stjernerne, men det er præcis den slags mønster, et filter, der kun ser på stjernetallet, ikke opdager.

### Det næste

- En AI-vurdering af, om et projekt har reel substans eller mest er hype. Koden, der kontrollerer svarenes format og værdier, er på plads, men integrationen virker endnu ikke
- Et røntgenbillede af koden i de repositories, radaren finder. En parser kortlægger, hvordan Python-filer afhænger af hinanden, men kører indtil videre kun på Repo Radars egen kode. Næste skridt er de fundne repositories og en model, der forklarer kortet

### Hvorfor det er relevant

Projektet viser, hvordan jeg bruger AI: Koden tæller, parser og validerer, og modellen skal kun bruges dér, hvor der skal en vurdering til. Det er også et lille datasystem i drift med rigtige problemer: GitHub kører det planlagte job sjældnere end bestilt, og stjernetal går både op og ned.

---

## Karpov Blog — Teknisk formidling og personlig platform {#karpov-blog}

**Område:** Teknisk formidling, portfolio, SEO, statisk website  
**Teknologier:** Hugo, [PaperMod](https://github.com/adityatelange/hugo-PaperMod/), GitHub Pages, Markdown, GitHub Actions

Denne hjemmeside er min personlige tekniske blog og portfolio. Jeg bruger den til at skrive om software engineering, DevOps, AI, digitalisering og teknologipolitik.

### Mit bidrag

- Bygger og vedligeholder siden med Hugo og GitHub Pages
- Arbejder med indholdsstruktur, SEO metadata og deployment workflow
- Bruger siden som offentlig skriveplatform og professionel portfolio
- Skriver om tekniske emner på dansk med en praktisk engineering-vinkel

### Hvorfor det er relevant

Klar teknisk formidling er en del af senior engineering-arbejde. Siden viser, at jeg kan forklare teknologi, dokumentere idéer og tænke ud over selve koden.

---

## Sikkerhed i praksis {#sikkerhed}

Jeg er ikke sikkerhedsspecialist, men jeg arbejder med sikkerhed som en del af leverancen:

- **Sårbarheder i afhængigheder:** På MyPaperFlow fulgte jeg løbende op på CVE'er i pakker og afhængigheder via Microsoft Defender for Cloud.
- **Ingen langlivede secrets:** Jeg har brugt OIDC workload identity federation og Key Vault i stedet for nøgler, der ligger i pipelines.
- **Review med sikkerhedsbriller:** I et review af en infrastruktur-PR fandt jeg et personal access token, der var lækket gennem deployment-historikken.
- **AI-agenter:** I mine egne agentsystemer er websider og tool-output data, aldrig instruktioner. Eksterne skrivninger, secrets, destruktive Git-kommandoer og deployments til produktion kræver min udtrykkelige godkendelse.
- **Fællesskab:** Jeg har deltaget i OWASP Copenhagen i 2025 og 2026.
