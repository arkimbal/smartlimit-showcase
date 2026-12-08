<p align="center">
  <img src="screenshots/banner.png" alt="SmartLimit: protection reviews without the busywork" width="100%">
</p>

# SmartLimit

**Protection reviews for insurance agencies, without the busywork.**

SmartLimit helps independent and captive insurance agents work out how much liability, umbrella and life coverage a household really needs, show the client in a clear branded report, and follow through on every gap. It is live at **[smartlimit.org](https://smartlimit.org)** and in beta with a working agency.

[Website](https://smartlimit.org) · [LinkedIn](https://www.linkedin.com/company/144232150/)

> This repository is a portfolio showcase. The product's source code lives in a separate private repository, so you'll find screenshots, architecture and the story of how it was built here, not the app itself.

---

## The problem

A good coverage review is one of the most valuable things an agent can do for a family, and one of the most tedious:

- The math lives in a spreadsheet that only one person in the office understands.
- Clients rarely know their current limits, so agents dig through declarations pages by hand.
- The recommendation has to be retyped into something a client can read.
- The next steps (quotes, proposals, renewals, follow-up calls) live in sticky notes, Trello boards and memory.

The result is that reviews happen less often than they should, and households stay underinsured.

## What SmartLimit does

SmartLimit turns that whole process into one guided flow. My rule for every feature was simple: **does it take tedious work off an agent's plate?**

| | |
|---|---|
| **Guided review** | An eight-step questionnaire covering household, income, home, assets, risks and current coverage. Results update live as the agent types. |
| **Recommendation engine** | Calculates a recommended liability limit, umbrella and life insurance need using the agency's own planning rules. It was checked against the original spreadsheet it replaced. |
| **SmartView client report** | A branded two-page report, on screen and as a PDF, in plain language a client can follow. Clients can read it from a secure link and confirm they've read it. |
| **SmartConnect** | The agent sends the client a secure link, and the client fills in the questions on their own phone. Their answers land straight in the agent's review. Includes booking links and referrals. |
| **Declarations page reader** | The agent uploads an auto, home or umbrella dec page (PDF or photo) and AI reads the current limits and fills them in for the agent to check. |
| **Follow-ups and decisions** | Every gap becomes a follow-up with an owner and a due date. The client's decision on each recommendation (going ahead, declined, thinking it over) is kept on record for the agency's E&O file. |
| **Quote handoff** | Turns a review's gaps into quote requests and a client proposal email. |
| **Sales pipeline** | A board that replaces the agency's Trello: cards move on their own as questionnaires, reviews, quotes and proposals go out. Imports from Trello, monday.com, Asana or a spreadsheet. |
| **Renewal reviews** | Re-review the same household each year and see what changed since last time. |
| **Agency home** | One gauge for how much recommended protection is actually in place across the whole agency, who to call first, and what's due this week. A weekday morning email sends each agent their list. |
| **Agency tools** | Team invites, offices, editable planning rules with version history, a CRM-ready note, CSV export, self-serve sign-up and billing. |

Works on phone, tablet and laptop, in dark and light themes.

## Tour

### Landing page, with a hands-on example
Visitors can change a sample household and watch the recommendation move, using the same calculation agents use.

![Landing page](screenshots/landing.png)
![Try it example](screenshots/try-it.png)

### Agency home
![Agency home](screenshots/home.png)

### The guided review
![Review questionnaire](screenshots/questionnaire.png)

### Follow-ups and client decisions, created from the review
![Follow-ups and decisions](screenshots/results.png)

### SmartView client report
![SmartView report](screenshots/report.png)

### Sales pipeline that moves itself
![Pipeline](screenshots/pipeline.png)

### Follow-ups across the agency
![Follow-ups](screenshots/follow-ups.png)

### SmartConnect: the client answers from their own device
![SmartConnect](screenshots/connect.png)

### On a phone
<p>
  <img src="screenshots/phone-home.png" width="24%" alt="Home on a phone">
  <img src="screenshots/phone-report.png" width="24%" alt="Report on a phone">
  <img src="screenshots/phone-pipeline.png" width="24%" alt="Pipeline on a phone">
  <img src="screenshots/phone-connect.png" width="24%" alt="SmartConnect on a phone">
</p>

*All screenshots use made-up sample households and a fictional agency.*

## Architecture

```mermaid
flowchart LR
  Agent([Agent<br/>phone, tablet, laptop]) --> App
  Client([Client<br/>secure link]) --> App

  subgraph Vercel
    App[SmartLimit web app<br/>pages + server actions]
    Cron[Scheduled jobs<br/>morning email, reminders]
  end

  App --> DB[(Supabase<br/>Postgres, Auth, Storage)]
  Cron --> DB
  App --> Claude[Anthropic API<br/>reads dec pages]
  App --> Stripe[Stripe<br/>billing]
  App --> Resend[Resend<br/>email]
  Cron --> Resend
  App -.errors.-> Sentry[Sentry]
```

- **One web app** serves the public site, the agent app, the client-facing SmartConnect and SmartView pages, and an admin area.
- **Each agency's data is walled off in the database itself** with row-level security, so one agency can never see another's households, even if the app had a bug.
- **Client links are secure tokens** that expire, can be revoked, and only reveal what that one client needs.
- **Error monitoring is privacy-first**: request bodies, cookies and headers are never sent, because reviews hold clients' finances.
- **Security headers, accessibility checks and end-to-end tests** run before each change ships.

## Stack

| Area | Tool |
|---|---|
| Hosting and deploys | Vercel |
| Database, sign-in, file storage | Supabase |
| Billing | Stripe |
| Email | Resend, with Google Workspace for the team inbox |
| AI document reading | Anthropic API (Claude) |
| Error monitoring | Sentry |
| Domain | Porkbun |
| Built with | Claude Code |

## How it was built

I'm not a programmer. I built SmartLimit by working with **[Claude Code](https://claude.com/claude-code)**, Anthropic's AI coding agent, and I'd rather be upfront about that than pretend otherwise.

My part was the product: what an agent actually needs, what the client should see, what to build next and what to cut. I started from a product description and the calculator spreadsheet the idea grew out of, then:

- **Set direction and made the calls.** Features, wording, pricing, branding and the "take busywork off the agent's plate" rule that decided what got built.
- **Ran several workstreams at once.** Separate Claude Code sessions built different features in parallel (the report, the pipeline, SmartConnect, billing), each in its own pull request, while one session kept the overall plan.
- **Reviewed everything visually.** Every screen came back as screenshots at phone, tablet and laptop size, in dark and light. I picked between design directions, asked for changes and approved what shipped.
- **Kept a real agency in the loop.** A partner agency used it and their feedback (for example, that they work in a locked-down carrier CRM) changed what got built.

Claude Code wrote the code, the database changes and the automated tests, opened the pull requests, and set up the services above under my direction.

**By the numbers**

- About 2 days from first commit to a live beta at smartlimit.org
- 56 merged pull requests
- 500+ automated tests, run at phone, tablet and laptop sizes
- 16 database migrations, with each agency's data walled off by row-level security

## Status

In beta with a partner agency, with a wider beta planned for January 2027.

Interested in a demo? Visit **[smartlimit.org](https://smartlimit.org)** or find SmartLimit on **[LinkedIn](https://www.linkedin.com/company/144232150/)**.

---

© 2026 SmartLimit. Screenshots and text are shared for portfolio purposes. All rights reserved.
