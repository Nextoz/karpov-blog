---
contactSource: "projects"
title: "Projects and experience"
seoTitle: "DevOps, platform engineering and .NET: projects and experience | Evgeny Karpov"
description: "Client projects, contract work and the systems I build and use myself: .NET, Azure DevOps, Kubernetes, observability and AI agents."
summary: "Selected experience across DevOps, platform engineering, .NET backend, cloud, CI/CD, observability and AI-assisted software development."
translationKey: "portfolio"
schemaType: "portfolio"
lastmod: 2026-12-15
url: "/en/projects/"
hidemeta: true
ShowReadingTime: false
ShowShareButtons: false
ShowWordCount: false
---

I help companies of all sizes improve their workflows and build software. My work spans .NET, Azure DevOps, cloud infrastructure and AI.

## Contract work {#contract-work}

I take freelance and contract work in Greater Copenhagen, hybrid or remote. For [the Danish Working Environment Authority](#arbejdstilsynet) (through twoday), I helped set up a new test environment and improved CI/CD pipelines. At [MyPaperFlow](#mypaperflow), I improved autoscaling with KEDA and Azure Service Bus.

See [typical tasks and terms](/en/freelance-consultant/). If you want to see code, take a look at [Repo Radar](https://github.com/Nextoz/repo-radar).

<div class="contact-cta">

**Do you have a project?** Write to {{< contact-email subject="Contract work" >}} or on LinkedIn. For workflow automation, see [AI consulting and prices](/en/ai-consulting/).

{{< contact-button subject="Contract work" label="Write about a project" >}}

</div>

---

## Projects

{{< project-cards >}}

## Short overview

- **6+ years of professional software development experience**
- **Core stack:** .NET, C#, Azure DevOps, SQL, REST APIs, Blazor
- **DevOps/platform:** CI/CD, Docker, Kubernetes, Helm, KEDA, Bicep, Terraform
- **Operations:** deployments, troubleshooting, monitoring, logs, tracing, OpenTelemetry, OpenSearch
- **Domains:** public-sector IT, payroll systems, document automation, SAP integration

## Selected experience and projects

### Vintønden — technical SEO, GEO and WordPress for a local bar {#vintonden}

**Area:** Technical SEO, GEO (visibility in AI assistants), WordPress

**Technologies:** WordPress, PHP, WP-CLI, SSH, schema.org/JSON-LD, hreflang, Playwright

**Link:** [vintonden.dk](https://vintonden.dk/)

Vintønden is a bar in Frederiksberg that I do ongoing work for. I work directly in their WordPress site and take a backup before every change.

<figure class="shot-pair">
  <a href="https://vintonden.dk/bar-copenhagen-frederiksberg/"><img src="/images/projects/vintonden-en.webp" alt="Vintønden's English page." width="960" height="600" loading="lazy"></a>
  <a href="https://vintonden.dk/bar-copenhague-frederiksberg/"><img src="/images/projects/vintonden-es.webp" alt="Vintønden's Spanish page." width="960" height="600" loading="lazy"></a>
  <figcaption>The English and Spanish pages I built. Click to see them live.</figcaption>
</figure>

#### My contribution

- Fixed the website's table-booking flow
- Structured data for the bar, its events and frequently asked questions
- Pages in Danish, English and Spanish with correct hreflang
- Metadata and sitemap clean-up, verified against the public site
- My own small WordPress plugins in PHP
- A GEO plan: which sources AI assistants use about the bar, where facts contradict each other across platforms, and a fixed visibility test

#### Why it matters

The project shows that I can turn technical analysis into concrete changes in production for a real local business, and that I can work directly with a client without a team around me.

### Torus — an expert network under PharosBio {#torus}

**Area:** AI in life science, deployment, security

**My role:** Deployment

**Link:** [pharos.bio](https://pharos.bio/)

Torus is a new expert network under PharosBio, with people from biotech, research, AI, security and DevOps. Torus will map how work actually happens and fix what doesn't work. We are starting with life science.

#### The first workshop

In November we held the first workshop. The task was to write down the problems we have seen at work ourselves. That came to 28 post-its, and none of them said the AI models are too weak. Most were about what surrounds the models: data, ownership, trust and rules. Among them:

- Knowledge that disappears when people quit
- CVEs that Defender finds. Who owns them?
- AI-generated code and analyses that are hard to verify
- "What can we share with ChatGPT?"

#### My role

I'm responsible for deployment: making sure what we build also runs in production afterwards. That means a solution has to be able to run in the client's own environment, with access, secrets and vulnerable dependencies sorted out before it goes live.

#### Why it matters

Many AI projects stop after the prototype. The move into production is the part I work on, and in life science, where data must not leak, it is the part that decides whether a solution gets used.

### twoday / Arbejdstilsynet — DevOps and Infrastructure {#arbejdstilsynet}

**Area:** DevOps, infrastructure, CI/CD, observability, public-sector IT

**Technologies:** Azure DevOps, Azure, Bicep, PowerShell DSC, IIS, OpenTelemetry, OpenSearch, C#/.NET

At twoday, I worked as a DevOps and infrastructure consultant for Arbejdstilsynet on a large .NET and Sitecore-based platform.

#### My contribution

- Built and improved CI/CD pipelines and deployment flows
- Helped establish and configure a new test environment
- Supported monitoring, troubleshooting and documentation
- Worked with infrastructure automation and environment setup
- Helped bridge development, operations and platform concerns

#### Why it matters

This experience shows my ability to work in an enterprise/public-sector environment where stability, documentation, controlled deployments and operational understanding matter.

### MyPaperFlow — Cloud DevOps, Kubernetes and SAP integration {#mypaperflow}

**Area:** DevOps, cloud infrastructure, document automation, SAP integration

**Technologies:** Azure DevOps, Docker, Kubernetes, Helm, KEDA, Azure Service Bus, Azure, Bicep, Terraform, PostgreSQL, .NET

MyPaperFlow was a cloud-based document and invoice platform with integration to SAP Business One.

#### My contribution

- Built and maintained Azure DevOps CI/CD pipelines
- Worked with Docker images, Kubernetes deployments and Helm configuration
- Improved autoscaling with KEDA based on Azure Service Bus queues
- Worked with infrastructure as code using Bicep and Terraform
- Troubleshot deployments, identities, environments and cloud components

#### Why it matters

This project demonstrates practical DevOps work beyond writing YAML: building, deploying, scaling and operating real cloud services.

### DCAB — .NET register system in the public housing sector {#dcab--public-sector-net-system}

**Area:** Backend development, public-sector systems, data, registers

**Technologies:** .NET, C#, ASP.NET, Blazor, MSSQL, Azure DevOps, OpenShift, Elasticsearch

DCAB was a central register system within the Danish public housing sector. The project involved complex domain logic, data quality, integrations and structured delivery processes.

#### My contribution

- Developed backend and Blazor features
- Worked with REST APIs, domain logic and data models
- Supported release processes and Azure DevOps workflows
- Worked with testing, quality and .NET upgrades
- Contributed to data migration and system maintenance work

#### Why it matters

This project shows experience with serious business-critical software, domain complexity and collaboration in a larger development team.

### Visma Enterprise — Payroll systems and legacy modernization

**Area:** Payroll systems, business-critical software, legacy modernization

**Technologies:** C#, ASP.NET, DB2, MSSQL, GitHub, TeamCity, Octopus Deploy, COBOL

At Visma Enterprise, I developed and maintained functionality for payroll systems.

#### My contribution

- Developed and maintained payroll functionality in C#
- Worked on implementation of the new Danish holiday act
- Worked with tax-card integration and salary-related business logic
- Analyzed production issues and rewrote legacy COBOL logic
- Supported systems where correctness directly affected salary payments

#### Why it matters

Payroll systems require precision, responsibility and understanding of business-critical software. This experience shows that I can work with legacy systems, complex rules and high-stakes production logic.

### Scouts — scheduled agents that find what is relevant {#scouts}

**Area:** AI agents, automation, operating scheduled jobs

**Technologies:** Python, PowerShell, Windows Task Scheduler, LLM APIs, Markdown, Git

Scouts are a set of scheduled jobs that gather Copenhagen events, grocery offers and new AI research every morning and write the result as Markdown in my vault. The event scouts end up as ten cards a day in my app Vault Companion, where I swipe yes or no.

#### How it works

- A cheap model reads every dated event. A stronger model only judges the shortlist.
- Sources are measured: new sources get a 14-day trial, quiet sources are flagged, and dead ones are retired.
- My swipes change how strong an interest is, which sources stay, and what gets searched for next.
- A weekly report compares what the scouts found with an independent web search, so I can see what they missed.
- Every job writes a status file. A job only counts as run when its exit code and a fresh output say so. Being registered in Task Scheduler is not enough.

#### Why it matters

It is a small system in operation with the same problems as a large one: jobs that fail silently, sources that change, and costs that have to stay low. The expensive model is only used where it makes a difference.

### Ring app — my own health data without the vendor cloud {#ring-app}

**Area:** iOS, Bluetooth, data ownership

**Technologies:** Swift, iOS, Bluetooth LE, Shortcuts, GitHub Actions

**Code:** [github.com/Nextoz/PulseLoopiOS](https://github.com/Nextoz/PulseLoopiOS)

I use an inexpensive smart ring and wanted to own my data, so I forked the open-source app PulseLoop. The app talks to the ring directly over Bluetooth, with no account and no network calls to the vendor, and the data stays on the phone until I export it myself.

#### What my fork adds

- Seven days of history and steps per 15 minutes
- A 30-day raw log of the ring's Bluetooth frames, so I can debug the protocol
- Sleep windows that can be corrected by hand
- A Shortcuts action that passes the ring's data on to my vault

The changes are built with AI agents that I direct and review. Every release goes through CI on GitHub and is installed on my own phone.

#### Why it matters

The project shows that I can get into an unfamiliar codebase on a platform I do not work with daily and ship changes that are in use every day. It also shows how I think about data: it should live somewhere I control.

### Repo Radar — an early warning for open source {#repo-radar}

**Area:** Data, automation, AI judgement checked by code

**Technologies:** Python, GitHub GraphQL API, GitHub Actions, Claude API (integration in development)

**See it live:** [Repo Radar](https://radar.karpov.dk/)

**Code:** [github.com/Nextoz/repo-radar](https://github.com/Nextoz/repo-radar)

In one week in November, almost 2 million public repositories were created on GitHub, and AI coding agents make a new one cheaper than ever. The star count is the signal most people use to find the good ones, but it can be inflated. So Repo Radar looks at how fast a star count changes, not at how big it is. It is my exam project for an AI course.

#### What runs today

- Since 13 November, a collector in GitHub Actions has typically recorded star counts several times a day and noted which repositories are on GitHub Trending. It now watches more than 90,000 repositories.
- A detector flags repositories that gain stars much faster than usual, but only when the trend holds across at least two measurements and at least six hours.
- A public scoreboard compares the alerts with GitHub Trending. On 28 December 2026, 18 alerts had come before Trending, typically about a day ahead, and 29 too late. For 17, the order could not be determined. Most of the 1,883 flagged repositories had not been seen on Trending.
- The measurements are stored as files that are only ever appended to, on a separate branch, so every finding can be rebuilt from the raw data.
- The tests for collection and detection are built on data recorded from GitHub, not on made-up repositories.

#### The first finding: a star farm

<figure>
    <img src="/images/repo-radar/star-farm.png" alt="Chart of the star counts of 16 GitHub repositories, all named ai-manus. The lines lie on top of each other: all rise from 52 to 268 stars in under a day on 13-14 November, fall to about 150 on 15 November and to 92-97 on 29 November. Three of them disappear along the way." width="1200" height="1200" style="height: auto;" loading="lazy">
</figure>

Sixteen repositories with the same name, created within two minutes of each other, went from 52 to 268 stars in under a day. Since then the stars have fallen again, at the same moments on all of them, and three have disappeared from GitHub. The data does not show who gave the stars, but this is exactly the kind of pattern a filter that only looks at star counts misses.

#### What comes next

- An AI judgement of whether a project has real substance or is mostly hype. The code that validates the format and values of the answers is in place, but the integration is not working yet
- An X-ray of the code in the repositories the radar finds. A parser maps how Python files depend on each other, but so far it only runs on Repo Radar's own code. Next come the repositories it finds and a model that explains the map

#### Why it matters

The project shows how I use AI: code counts, parses and validates, and the model is only meant to be used where a judgement is needed. It is also a small data system in operation with real problems: GitHub runs the scheduled job less often than requested, and star counts go down as well as up.

### Karpov Blog — Technical writing and personal platform {#karpov-blog}

**Area:** Technical communication, portfolio, SEO, static site

**Technologies:** Hugo, [PaperMod](https://github.com/adityatelange/hugo-PaperMod/), GitHub Pages, Markdown, GitHub Actions

This website is my personal technical blog and portfolio. I use it to write about software engineering, DevOps, AI, digitalization and technology policy.

#### My contribution

- Built and maintain the site with Hugo and GitHub Pages
- Set up content structure, SEO metadata and deployment workflow
- Use the site as a public writing platform and professional portfolio
- Write about technical topics in Danish and English with a practical engineering angle

#### Why it matters

Clear technical communication is part of senior engineering work. This site shows that I can explain technology, document ideas and think beyond code.

## Security in practice {#security}

I am not a security specialist, but I treat security as part of the delivery:

- **Vulnerable dependencies:** On MyPaperFlow I followed up on CVEs in packages and dependencies through Microsoft Defender for Cloud.
- **No long-lived secrets:** I have used OIDC workload identity federation and Key Vault instead of keys stored in pipelines.
- **Reviewing with security in mind:** In a review of an infrastructure pull request, I found a personal access token that had leaked through the deployment history.
- **AI agents:** In my own agent systems, web pages and tool output are data, never instructions. External writes, secrets, destructive Git commands and production deployments need my explicit approval.
- **Community:** I attended OWASP Copenhagen in 2025 and 2026.
