# Freddy Rendon

**Software engineer in New York City.** At QA Wolf I cut a Playwright suite's run time by about half and investigated more than half of my team's test failures in one quarter. On my own time I build full products: a multi-tenant help desk, an events platform, and the booking site for my family's detailing business.

I started out as a field engineer, fixing RF hardware with an oscilloscope. I still debug the same way: measure first, then find the real cause.

[LinkedIn](https://www.linkedin.com/in/freddy-rendon-3302a9234/) · [Email](mailto:frendonjr03@gmail.com) · [Portfolio](https://portfolio-blond-seven-13.vercel.app)

## Projects

### [Help Desk](https://github.com/freddyrendon/helpdesk/pull/1): a Zendesk-style support platform

<a href="https://github.com/freddyrendon/helpdesk/pull/1"><img src="https://raw.githubusercontent.com/freddyrendon/helpdesk/13bea232cc340a6816180defa3e58a5a51059976/docs/screenshots/queue-light.png" width="49%" alt="Ticket queue with filters, priorities and SLA timers"></a> <a href="https://github.com/freddyrendon/helpdesk/pull/1"><img src="https://raw.githubusercontent.com/freddyrendon/helpdesk/13bea232cc340a6816180defa3e58a5a51059976/docs/screenshots/dashboard.png" width="49%" alt="Analytics dashboard with backlog, response times and SLA attainment"></a>

Agents work a live ticket queue, customers get their own portal, and managers see response times and missed deadlines.

- **Keeps companies' data apart.** Every record belongs to one organization, and asking for another's returns a 404. Browser tests check it.
- **Counts deadlines in business hours.** SLA timers follow each organization's opening hours and time zone, so a ticket sent Friday night isn't late by Saturday morning.
- **Gives every demo visitor a private copy.** About 400 sample tickets are cloned in SQL, then deleted after 24 idle hours.
- **Tested end to end** with 800+ automated tests across RSpec, Vitest and Playwright.

`Rails 8` `React 19` `TypeScript` `PostgreSQL` `WebSockets` · *Rebuild in review; hosted demo coming*

### [Aurora](https://github.com/team-8-hackathon/Aurora-App): a hackathon winner, now being made production-ready

A site and content manager for a mental health AI service, built by a team of five. It won App Academy's Fall 2023 hackathon.

- **2023:** I built the deploy pipeline. Each push to `main` built a Docker image, pushed it to AWS ECR, and updated the live EC2 server with its database migrations.
- **2026:** I moved it to Postgres and added health checks that tell "the app is down" from "the database is down". CI now boots the real container and freezes its database to prove the app keeps responding.
- **Next:** running it on [Kubernetes](https://github.com/freddyrendon/aurora-platform) with Helm, Argo CD and Terraform.

`Flask` `React` `PostgreSQL` `Docker` `AWS` `GitHub Actions`

### [Lani's Auto Detailing](https://github.com/freddyrendon/lanis-detailing): a real business, [live now](https://www.lanisdetailing.com)

My brother and I detail cars across Brooklyn and Queens. Booking used to mean phone calls and Instagram DMs. Now customers pick a package, choose a time and send the request themselves.

- **Cut the main JavaScript bundle from 4.6 MB to 392 kB.** The site was shipping every ZIP code in the US to check the 100 or so we serve.
- **Stops bad bookings early** by checking the ZIP code first, and pulls car makes and models from the federal NHTSA database.

`React` `Vite` `Vercel`

### [EventCube](https://github.com/freddyrendon/EventCube): find, save and host events

I'm taking my older Eventbrite-style app to Rails 8 one reviewed pull request at a time.

- **Gets time zones right.** Events keep their local time, and "this weekend" means the visitor's weekend.
- **Closed real security gaps.** Only the host can change an event, and forged requests are rejected.
- **150+ automated tests**, plus security scans on every pull request. Ticketing is next.

`Rails 8` `React` `Redux Toolkit` `PostgreSQL` `Docker`

### [GetFit](https://github.com/freddyrendon/getfit): a workout planner

I was a backend developer on the original four-person team in 2022. I'm now rebuilding it with a tap-a-muscle body diagram, a searchable library of 897 exercises and secure cookie logins.

`React` `Express` `MongoDB`

## Experience

**QA / Software Engineer II, QA Wolf** · Aug 2024 – Present
- Rebuilt a Playwright framework around page objects and shared locators, cutting run time by about 50%
- Investigated 6,240+ test failures in one quarter, 52% of a four-person team's total, separating real bugs from flaky tests
- Built AI agent workflows with Claude Code to migrate 1,200+ test flows

**Web Developer, Aurora** · Oct 2023 – Jan 2024
- Built the CI/CD pipeline from GitHub Actions to AWS, plus the backend for blog topics

**Software Engineer, Opal Solutions** · Dec 2022 – Mar 2024
- Improved backend and database performance, and deployed applications with Docker, AWS and Kubernetes

**Field Engineer, Checkpoint Systems** · Jun 2018 – Mar 2021
- Installed and repaired RF and RFID systems across NYC, set up the networks behind them, and trained new field engineers

## Tools

**Languages:** TypeScript, JavaScript, Ruby, Python, C#, SQL<br>
**Apps:** React, Rails, Node, Express, Flask, PostgreSQL, MongoDB<br>
**Testing:** Playwright, RSpec, Vitest, Pytest<br>
**Infrastructure:** Docker, Kubernetes, Helm, AWS, GitHub Actions, Jenkins, Linux
