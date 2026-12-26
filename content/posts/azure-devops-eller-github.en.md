---
title: "Azure DevOps or GitHub? How to choose"
date: 2026-12-26
lastmod: 2026-12-26
seoTitle: "Azure DevOps or GitHub? Price, EU data and migration"
slug: "azure-devops-or-github"
translationKey: "azure-devops-eller-github"
draft: false
authorship: "legacy-ai-drafted"
description: "Should you stay on Azure DevOps or move to GitHub? Compare prices, approvals and EU data, and see what does not migrate."
summary: "Stay if your pipelines work. Choose GitHub if you are starting fresh or want to use Copilot's agents. Here are the prices, the differences and what the tools will not move for you."
tags: ["DevOps", "Azure DevOps", "GitHub", "CI-CD", "Pricing"]
categories: ["DevOps"]
author: "Evgeny Karpov"
ShowReadingTime: true
contactSource: "Azure DevOps or GitHub"
cta: "**Not sure which one fits your team?** The first 20-minute call is free. See also [how I can help with Azure DevOps](/en/azure-devops-consultant/)."
---

The short answer:

- **Stay on Azure DevOps** if your pipelines work and you use approvals, Boards or Test Plans every day.
- **Choose GitHub** if you are starting fresh, already have the code there or want Copilot's agents to work in your code.
- **Combine them** if you want the code on GitHub but have put a lot of work into Azure Pipelines or Boards.

I have worked with Azure DevOps pipelines on [several projects](/en/azure-devops-consultant/), and this website is built with GitHub Actions. I looked up the prices and rules below with Microsoft and GitHub on 26 December 2026. The section on migration is based on their documentation.

## What do they cost?

List prices in US dollars per month:

| | Azure DevOps | GitHub |
|---|---|---|
| Users | The first 5 are free, then $6 per user | Free $0, Team $4 and Enterprise $21 per user |
| Hosted build time | 1 job and 1,800 minutes free, then $40 per extra parallel job | $12 of usage included in Free, $18 in Team and $300 in Enterprise |
| Your own build servers | 1 job free, then $15 per extra parallel job | Free today. GitHub has [postponed a planned charge](https://github.com/resources/insights/2026-pricing-changes-for-github-actions), not dropped it |

Sources: [Azure DevOps pricing](https://azure.microsoft.com/en-us/pricing/details/devops/azure-devops-services/), [GitHub pricing](https://github.com/pricing) and [GitHub Actions usage](https://docs.github.com/en/billing/concepts/product-billing/github-actions).

GitHub Team looks cheapest. But if a named person has to approve a release before it reaches production, Team cannot do that in private repositories. [That feature needs Enterprise](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments). For 20 developers, that is $420 a month instead of $80. In Azure DevOps the same 20 users cost $90, because the first five are free.

## Is Microsoft closing Azure DevOps?

I have found no end date. Microsoft itself writes that Azure DevOps ["continues to be a fully supported platform"](https://learn.microsoft.com/en-us/azure/devops/organizations/projects/public-projects-retirement?view=azure-devops) for private projects.

Two things are being retired in 2027, though:

- **Public projects.** From March 2027, Microsoft starts making inactive public projects private. Open source belongs on GitHub from now on.
- **Older sign-in to Azure.** Service connections that use the old issuer for workload identity federation [stop working on 1 July 2027](https://learn.microsoft.com/en-us/azure/devops/pipelines/release/configure-workload-identity?view=azure-devops). Azure DevOps flags them in the list of service connections. Convert them in good time.

## Can our data stay in the EU?

Yes, with both, but not on the same terms.

In Azure DevOps you choose Europe when you create the organisation. Code, work items and test results are then stored in the EU. [There are exceptions](https://learn.microsoft.com/en-us/azure/devops/organizations/security/data-location?view=azure-devops): personal access tokens and SSH keys, for example, are stored in the US.

On GitHub it takes [Enterprise with data residency](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency). You get your own domain on GHE.com, and your users are managed centrally. Read the list of exceptions before you promise anything to a customer or a data protection officer.

## What does not move with you?

GitHub's [tool for repositories](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-from-azure-devops-to-github-enterprise-cloud/about-migrations-from-azure-devops-to-github-enterprise-cloud) moves code, history and pull requests to GitHub Enterprise Cloud. Pipelines are a separate job. [GitHub Actions Importer](https://docs.github.com/en/actions/tutorials/migrate-to-github-actions/automated-migrations/azure-devops-migration) can translate some of them, but you have to move these yourself:

- secrets and service connections
- your own build servers
- environments and approvals before deployment
- steps the tool does not recognise

Release gates are not translated at all. You have to solve those another way.

## Do we have to move everything at once?

No. Azure Pipelines can [build code hosted on GitHub](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/github?view=azure-devops), and Azure Boards can [connect to GitHub](https://learn.microsoft.com/en-us/azure/devops/boards/github/?view=azure-devops). So you can move the code first and leave the pipelines until there is a reason to move them.

I would start with one small repository that the team releases often. That way you find the problems while they are still small.

## Checklist before you decide

1. How many pipelines do you have, and how many use approvals or release gates?
2. Does your data have to stay in the EU, and does that include logs and AI tools?
3. What does the plan you actually need cost for all users?
4. Do you use Boards or Test Plans so much that they have to stay?
5. Who maintains the pipelines afterwards?

If you cannot point to a specific problem that moving would solve, I would stay and spend the time improving the pipelines you have.
