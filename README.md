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

![SmartLimit landing page](screenshots/landing-light.png)

SmartLimit is a web app for insurance agencies. It shows clients their life and liability coverage gaps in dollars, gives them a one-page review they can actually follow, and keeps every recommendation and client decision on file. Then it handles the follow-through that usually falls through the cracks: follow-ups, quotes, renewals, and client emails.

It's live at **[smartlimit.org](https://smartlimit.org)**, free during the beta (version 0.9), with the paid 1.0 launch planned for January 2027.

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
| **Home** | One screen that tells an agent who to call first, what's overdue, which drafts to finish, and how much recommended protection is in place across the whole agency. |
| **Guided review** | An eight-step questionnaire (household, income, home, assets, liability, current coverage, goals) with the recommendation updating live as the agent types. Clients can also answer from their own phone through a secure link. |
| **Recommendation engine** | Calculates recommended liability, umbrella, and life coverage from the agency's own planning rules, checks state minimums, and was verified against the spreadsheet it replaced. |
| **Client report** | A clean, branded report on screen, as a PDF, or through a secure link the client can open and confirm. |
| **Decisions on file** | The client's answer to each recommendation (going ahead, declined, or thinking it over) is recorded with a date, so the agency's file is always clean. |
| **Follow-ups** | Every gap becomes a task with an owner and a due date, in Agenda, Focus, and Calendar views. |
| **Pipeline** | A sales board that replaces Trello. Cards move on their own as questionnaires, reviews, quotes, and proposals go out. |
| **Emails** | Every client email in one place. Suggested emails wait for the agent's approval (and edits), reminders are scheduled and stop when the client acts, and sent emails show what was opened. |
| **Insights** | Weekly numbers for the agent and the agency: reviews, gaps found, deals won, and coverage protected, with goals and badges. |
| **Marketing** | Ready-to-post social graphics and captions, in the agency's name, every week. |
| **Agency tools** | Team invites, renewal reviews, quote requests, CSV export, ⌘K search, four color themes in light and dark, two-step sign-in, and self-serve sign-up and billing. |

It works on phone, tablet, and laptop.

## Tour

### Home
![Home](screenshots/home-light.png)

### Reviews
![Reviews](screenshots/reviews-light.png)

### The guided review, with a live recommendation
![Questionnaire](screenshots/questionnaire-light.png)

### Results: the gap in dollars
![Review results](screenshots/result-light.png)

### The client report
![Client report](screenshots/report-light.png)

### Follow-ups
![Follow-ups](screenshots/follow-ups-light.png)

### A pipeline that moves itself
![Pipeline](screenshots/pipeline-light.png)

### Emails: approve, schedule, and track every client email
![Emails](screenshots/emails-light.png)

### Insights
![Insights](screenshots/insights-light.png)

### Marketing posts, ready every week
![Marketing](screenshots/marketing-light.png)

### Dark mode
![Home in dark mode](screenshots/home-dark.png)
![Emails in dark mode](screenshots/emails-dark.png)

### On a phone
<p>
  <img src="screenshots/phone-home.png" width="24%" alt="Home on a phone">
  <img src="screenshots/phone-result.png" width="24%" alt="Review results on a phone">
  <img src="screenshots/phone-pipeline.png" width="24%" alt="Pipeline on a phone">
  <img src="screenshots/phone-emails.png" width="24%" alt="Emails on a phone">
</p>

*All screenshots use a fictional agency ("Lakeshore Insurance Group") and made-up households.*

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
  App -.optional.-> Claude[Anthropic API<br/>reads dec pages]
  App -.errors.-> Sentry[Sentry]
```

- **One web app** serves the public site, the agent app, the client-facing questionnaire and report pages, and a founders' admin area.
- **Each agency's data is walled off in the database itself** with row-level security, so one agency can never see another's households, even if the app had a bug.
- **Client links are secure tokens** that expire, can be revoked, and only show what that one client needs.
- **Sign-in is hardened**: two-step sign-in, breached-password checks, and lockouts.
- **Error monitoring is privacy-first**: request bodies, cookies, and headers are never sent, because reviews hold clients' finances.
- **AI is optional and off by default**: the declarations page reader only runs when an agency's carrier allows it.

## Stack

| Area | Tool |
|---|---|
| Hosting and deploys | Vercel |
| Database, sign-in, file storage | Supabase |
| Billing | Stripe |
| Email | Resend, with Google Workspace for the team inbox |
| AI document reading | Anthropic API (Claude) |
| Error monitoring | Sentry |
| Testing | Vitest and Playwright, at phone, tablet, and laptop sizes |
| Built with | Claude Code |

## How it was built

I'm not a programmer. I built SmartLimit with **[Claude Code](https://claude.com/claude-code)**, Anthropic's AI coding agent, in my free time, and I'd rather be upfront about that than pretend otherwise.

My co-founder is a working insurance agent, and the idea grew out of the calculator spreadsheet he used with clients. My part was the product: what an agent actually needs, what the client should see, what to build next, and what to cut.

- **Set direction and made the calls.** Features, wording, pricing, branding, and the "take busywork off the agent's plate" rule that decided what got built.
- **Ran many workstreams at once.** Separate Claude Code sessions built different features in parallel, each in its own pull request, while one session kept the overall plan and project memory.
- **Reviewed everything visually.** Every screen came back as screenshots at phone, tablet, and laptop size, in light and dark. I picked between design directions, asked for changes, and approved what shipped.
- **Held a quality bar.** Every change ran automated tests before going live, with a full end-to-end run before big releases and a nightly run on the live code.
- **Kept real agents in the loop.** Beta agencies used it, and their feedback (for example, that captive agents work in a locked-down carrier CRM) changed what got built.

Claude Code wrote the code, the database changes, and the tests, opened the pull requests, and set up the services above under my direction.

**By the numbers (December 7 to 20, 2026)**

- 2 weeks from the first commit to version 0.9 live at smartlimit.org
- 176 merged pull requests
- About 80,000 lines of application code
- 828 unit tests and 275 end-to-end tests, each end-to-end test run at phone, tablet, and laptop sizes
- 76 database migrations, with every agency's data walled off by row-level security
- 54 pages and 16 API routes

## Status

Version 0.9 is in beta with agencies now. Interested in a demo? Visit **[smartlimit.org](https://smartlimit.org)** or follow SmartLimit on **[LinkedIn](https://www.linkedin.com/company/144232150/)**.

---

© 2026 Smart Limit LLC. Screenshots and text are shared for portfolio purposes. All rights reserved.
