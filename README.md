<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/smartlimit-horizontal-on-dark.svg">
    <img src="screenshots/smartlimit-horizontal-on-light.svg" alt="SmartLimit" width="320">
  </picture>
</p>

<p align="center"><b>Sell more life. Cross-sell every household. Keep a clean file.</b></p>

<p align="center">
  <a href="https://smartlimit.org">smartlimit.org</a> ·
  <a href="https://www.linkedin.com/company/144232150/">LinkedIn</a>
</p>

![The SmartLimit home page, with a few of its moving nature scenes](screenshots/landing-scenes.gif)

SmartLimit is a web app for insurance agencies. It shows clients in dollars where their life and liability coverage falls short, gives them a clear report, and keeps every decision on file. Then it tells the agent what to do next for every household: send the report, ask about the quote, record the decision, or check in a year later.

It's live at **[smartlimit.org](https://smartlimit.org)** and free during the beta (version 0.9.6). You can open a **[full sample report](https://smartlimit.org/sample-report)** without signing up.

> This repository is a portfolio showcase. The product's source code lives in a separate private repository, so here you'll find screenshots, the architecture, and the story of how it was built.

---

## The problem

A good coverage review is one of the most valuable things an agent can do for a family, and one of the most tedious:

- The math lives in a spreadsheet that one person in the office understands.
- Clients rarely know their current limits, so agents dig through declarations pages by hand.
- The recommendation gets retyped into something a client can read.
- The next steps (quotes, proposals, renewals, and follow-up calls) live in sticky notes, Trello boards, and memory.

So reviews happen less often than they should, and households stay underinsured.

## What SmartLimit does

One rule decided every feature: **does it take busywork off an agent's plate?**

| | |
|---|---|
| **Home** | Who to contact first, what's due today, and where every household stands. The email is already written, so most tasks are one click. |
| **Guided review** | A step-by-step questionnaire with the recommendation updating as the agent types. Clients can also answer on their own phone through a secure link. |
| **Recommendation engine** | Works out liability, umbrella, and life coverage from the agency's own planning rules, checks state minimums, and was verified against the spreadsheet it replaced. |
| **Client report** | A branded report on screen, as a PDF, or through a secure link. |
| **Households** | One page per family: the next step, recommendations, decisions, notes, contacts, policies, and past reviews. |
| **Pipeline** | Five steps, from Review needed to Done. Drag a household along and SmartLimit asks what happened. Agencies can add boards of their own. |
| **Emails** | Drafts, scheduled, and sent emails in one place. The agent reads each draft before it goes, and reminders stop when the client acts. |
| **Insights** | Reviews, gaps found, deals won, and coverage protected, with quarterly and yearly goals. |
| **Marketing** | Social posts with captions, in the agency's name, ready to download each week. |
| **Agency tools** | Client import, renewal reminders, quote requests, a weekday morning email, team invites, CSV export, search from anywhere, and two-step sign-in. |

It works on phone, tablet, and laptop.

## The look

Most insurance software is gray tables. I wanted this to be somewhere an agent likes spending the day, so the whole product is built around simple nature art. The home page opens on one of 21 moving scenes, a different one each visit. Inside the app, each person picks from nine themes, each in light and dark: Trillium, Dunes, Cove, Milkweed, Twilight, Meadow, Lupine, First Snow, and Game Day.

![Nine themes: Trillium, Dunes, Cove, Milkweed, Twilight, Meadow, Lupine, First Snow, and Game Day](screenshots/themes.png)

## Tour

### Home: who needs you today
![Home](screenshots/home.png)

### One page per household
![A household page](screenshots/household.png)

### The review: the gap in dollars
![Review results](screenshots/review.png)

### The client report
![Client report](screenshots/report.png)

### The pipeline
![Pipeline](screenshots/pipeline.png)

### Emails
![Emails](screenshots/emails.png)

### Insights
![Insights](screenshots/insights.png)

### Marketing posts
![Marketing](screenshots/marketing.png)

### Dark mode
![Home in dark mode](screenshots/home-dark.png)
![Pipeline in the Twilight theme, in dark mode](screenshots/pipeline-dark.png)

### On a phone
<p>
  <img src="screenshots/phone-landing.png" width="19%" alt="The home page on a phone">
  <img src="screenshots/phone-home.png" width="19%" alt="The app's Home on a phone">
  <img src="screenshots/phone-household.png" width="19%" alt="A household on a phone">
  <img src="screenshots/phone-pipeline.png" width="19%" alt="Pipeline on a phone">
  <img src="screenshots/phone-emails.png" width="19%" alt="Emails on a phone">
</p>

*All screenshots use a fictional agency ("Harbor Point Insurance") and made-up households.*

## Architecture

```mermaid
flowchart LR
  Agent([Agent<br/>phone, tablet, laptop]) --> App
  Client([Client<br/>secure link]) --> App

  subgraph Vercel
    App[SmartLimit web app<br/>Next.js pages + server actions]
    Cron[Scheduled jobs<br/>morning email, reminders]
  end

  App --> DB[(Supabase<br/>Postgres, Auth, Storage)]
  Cron --> DB
  App --> Stripe[Stripe<br/>billing]
  App --> Resend[Resend<br/>email]
  Cron --> Resend
  App -.errors.-> Sentry[Sentry]
```

- **One web app** serves the public site, the agent app, the client-facing questionnaire and report pages, and a founders' admin area.
- **Each agency's data is walled off in the database itself** with row-level security, so one agency can't read another's households.
- **Client links are secure tokens** that expire, can be revoked, and only show what that one client needs.
- **Sign-in is hardened**: two-step sign-in, breached-password checks, and lockouts.
- **Error monitoring is privacy-first**: request bodies, cookies, and headers are never sent, because reviews hold clients' finances.
- **No AI in the live product**: Claude Code built SmartLimit, but the live app sends no client data to an AI service.

## Stack

| Area | Tool |
|---|---|
| Hosting and deploys | Vercel |
| Database, sign-in, file storage | Supabase |
| Billing | Stripe |
| Email | Resend, with Google Workspace for the team inbox |
| Error monitoring | Sentry |
| Testing | Vitest and Playwright, at phone, tablet, and laptop sizes |
| Code | Claude Code |
| Illustrations and motion | ChatGPT, then trimmed and fitted by Claude Code |

## How it was built

I'm not a programmer. I built SmartLimit with **[Claude Code](https://claude.com/claude-code)**, Anthropic's AI coding agent, in my free time, and I'd rather be upfront about that than pretend otherwise.

My co-founder is a working insurance agent, and the idea grew out of a calculator spreadsheet used with real clients. My part was the product: what an agent actually needs, what the client should see, what to build next, and what to cut.

- **Set direction and made the calls.** Features, wording, pricing, branding, and the "take busywork off the agent's plate" rule that decided what got built.
- **Ran many workstreams at once.** Separate Claude Code sessions built different features in parallel, each in its own pull request, while one session kept the overall plan and project memory.
- **Reviewed everything visually.** Every screen came back as screenshots at phone, tablet, and laptop size, in light and dark. I picked between design directions, asked for changes, and approved what shipped. The nature art was made with ChatGPT, and I chose which pictures made it in.
- **Held a quality bar.** Every change ran automated tests before going live, with a full end-to-end run before big releases and a nightly run on the live code.
- **Kept real agents in the loop.** Beta agencies used it, and their feedback (for example, that captive agents work in a locked-down carrier CRM) changed what got built.

Claude Code wrote the code, the database changes, and the tests, opened the pull requests, and set up the services above under my direction.

**By the numbers (December 7 to 23, 2026)**

- 17 days from the first commit to version 0.9.6
- 217 merged pull requests
- About 80,000 lines of code, plus tests
- 1,004 unit tests and 309 end-to-end tests, with the end-to-end tests run at phone, tablet, and laptop sizes
- 83 database migrations, with every agency's data walled off by row-level security
- 57 pages and 18 API routes

## Status

Version 0.9.6 is in beta with agencies now. Interested in a demo? Visit **[smartlimit.org](https://smartlimit.org)** or follow SmartLimit on **[LinkedIn](https://www.linkedin.com/company/144232150/)**.

---

© 2026 Smart Limit LLC. Screenshots and text are shared for portfolio purposes. All rights reserved.
