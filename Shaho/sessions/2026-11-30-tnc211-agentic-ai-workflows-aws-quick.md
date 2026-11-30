# TNC211 – AWS Partner: Agentic AI workflows for business users on AWS Quick

Monday, November 30 · 1:00 PM · AWS Partner Bootcamp, level 200
Speakers: Diana Diaz (Sr GenAI Readiness Specialist, AWS) and Gaby Chaib (Partner Enablement Manager – France & South, AWS)

I switched to this one instead of "Streamlining claims processing with AWS Quick" at Caesars Palace. Same product, but this one is aimed at partners, which fits better since I'm here for Knowit.

![Title slide](../photos/sessions/aws-quick/00-title.jpg)

## Background: what AWS Quick is

AWS Quick (formerly Amazon Quick Suite) is AWS's AI workspace for business users. Its main parts:

- **Chat agents and research:** ask a question and Quick searches your business data and the web, then builds a cited report
- **Quick Flows:** automate routine tasks by describing them in plain language, with no code
- **Quick Automate:** multi-step agentic automation for bigger business processes across systems
- **Quick Sight:** the BI and dashboards part (what used to be QuickSight)
- **Spaces and custom agents:** shared spaces where a team and its agents work from the same files and data. You can publish approved agents for things like a deal desk, legal review or IT help desk.

Recent additions:
- Third-party agents (Box, Canva, PagerDuty) callable from Quick (January 2026)
- Autonomous agents where you set how much autonomy they get, from step-by-step approval to goal-based execution (June 2026)

Users sign in through IAM Identity Center or federation. There are extensions for Chrome, Edge, Firefox, Outlook, Word and Teams.

Customers on stage at re:Invent this week include Allianz, Cox Automotive, Mondelez, DXC and Southwest Airlines.

## Notes from the session

It's a hands-on workshop, about 1 hour 20 minutes including ~15 minutes of setup. You build things in a ready-made AWS account.

![Room](../photos/sessions/aws-quick/01-room.jpg)

### The story: Paulo, HR director at AnyCompany

Paulo is new to AWS Quick. He wants "an HR assistant that answers from our policies and handles routine requests." Today his team's knowledge is spread across shared drives, policy documents, HR system records and employee data files. They spend hours a week searching and answer the same questions every week.

![Meet Paulo](../photos/sessions/aws-quick/02-meet-paulo.jpg)

### How AWS pitches Quick

"Your AI assistant for work": questions → answers → actions → outcomes.
- **Deeply personalized:** shaped by your tools, data and preferences
- **Changes how you work:** it doesn't just answer, it acts for you
- **AI you can trust:** built on AWS security and governance

![Your AI assistant for work](../photos/sessions/aws-quick/03-your-ai-assistant-for-work.jpg)

### Four needs, four Quick capabilities

| Paulo today | Capability | With Quick |
|---|---|---|
| Spends hours searching for information to answer HR questions | **Chat** (cited answers) | Asks one question and gets an answer with citations |
| Documents sit in different places, so every answer starts with a search | **Spaces** (shared knowledge) | Two shared HR spaces the whole team can ask |
| Checks jobs and time off in the HR system by hand | **Actions** (act in other systems) | Lists jobs, opens tickets and requests time off from chat |
| Answers the same HR questions every week | **Agents** (custom assistants) | The HR Policy Assistant answers for him |

![Four needs, four capabilities](../photos/sessions/aws-quick/04-four-needs-four-capabilities.jpg)

### The workshop path: from one question to a team assistant

Do the modules in order, because Agents builds on what you create in Spaces and Actions.

1. **Chat (~10 min):** attach `employee_handbook.pdf` and ask about performance reviews → cited answers
2. **Spaces (~15 min):** create "HR – Company Policies" and "HR – Operations" for the team → shared context
3. **Actions (~25 min):** connect the HR APIs, open a ticket, request time off → real actions
4. **Agents (~15 min):** build the HR Policy Assistant and the HR Leave Helper → self-serve HR

![From one question to a team assistant](../photos/sessions/aws-quick/05-from-one-question-to-team-assistant.jpg)

**Finished early?** Skip the "Building Apps" module (about 50 minutes, too long for the session). Do **Quick Sight** instead: upload `employee_data.csv`, ask workforce questions in plain language and generate a dashboard. It takes ~25 minutes and has no prerequisites. You'll find it under "AI & BI with Quick Sight" in the workshop's left menu.

![Quick Sight extra module](../photos/sessions/aws-quick/06-quick-sight-extra-module.jpg)

## How to join the workshop (for Shervin)

**Before you start:**
- You get a ready-made AWS account with everything set up
- **Available today only.** Access ends when the session ends.
- Use the event's Region (us-east-1). Other Regions are blocked.
- Don't upload personal or confidential data
- Sign out of any other AWS sessions in your browser first

**Steps:**
1. Go to **catalog.workshops.aws/join** and sign in with an email one-time password
2. Enter the 12-digit event access code. It's shown on the screen in the room, and I'm not putting it in this public repo, so ask me or the hosts.
3. Accept the terms and join
4. Choose **Get started**
5. Under "AWS account access", open the AWS console (us-east-1)
6. Open **AWS Quick** and choose the workshop user, so you don't need a password

![Before you start](../photos/sessions/aws-quick/07-before-you-start.jpg)

### The other way in: the participant portal

There's also a portal route, where you don't need an AWS account or the console at all:

1. Open the workshop portal URL and enter the event password (ask me, they're not in this repo)
2. Choose **Request Quick login** to get your own username
3. Either install AWS Quick on your machine, or choose **Launch cloud desktop**, which sets up AWS Quick and Chrome for you in 3–5 minutes
4. Open AWS Quick, choose **Continue with SSO** and sign in with what the portal shows

Every portal login gets its own connector login, so your tickets, time off and emails stay separate from everyone else's.

### What the workshop guide covers

The full guide is at [catalog.workshops.aws/amazon-quick-suite-workshop](https://catalog.workshops.aws/amazon-quick-suite-workshop):

- **Getting started:** get a login, sign in, download the materials, find your way around (including the Customize hub)
- **Chat:** ask questions, follow-ups and web search, then upload a document and ask about it
- **Spaces:** create "HR – Company Policies" and "HR – Operations", upload documents, ask across both, then edit, share and manage them
- **Connect your APIs:** add the HR API from an OpenAPI spec with OAuth sign-in, review the tools, share the connector, use it in chat and **approve a write action**
- **Build your own agents:** build one from a description (setup questions → draft → test → publish) or start from scratch in the editor and link the connector yourself
- **Building Apps:** a survey management app with data, permissions and an AI survey assistant (~50 minutes)
- **AI & BI with Quick Sight:** upload a CSV, import it into SPICE and build a dashboard

The sample data is all made up for "AnyCompany": an employee handbook, leave policy, onboarding checklist, performance review guidelines, an employee CSV, applicant tracker, helpdesk requests, job descriptions, and an interview recording with its transcript and scorecard.

The connector step stood out to me: a write action (opening a ticket, requesting time off) needs your approval before it runs. That's the human-in-the-loop part, the same idea as the approval step in Portfolio IQ.

## Why it matters for Knowit

Quick is a no-code agent and automation platform aimed squarely at business users, with partners doing the rollout, governance and custom agents. That makes it a likely consulting offer. It's also worth comparing with our Power Platform work (Power Apps + Power Automate), since it covers the same ground on AWS.

Sources: [AWS Quick](https://aws.amazon.com/quick/), [Quick FAQs](https://aws.amazon.com/quicksuite/faqs/), [Quick at re:Invent 2026](https://aws.amazon.com/blogs/machine-learning/your-complete-guide-to-aws-quick-at-aws-reinvent-2026/), [autonomous agents announcement](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-quick/), [third-party agents](https://aws.amazon.com/about-aws/whats-new/2026/01/3p-agent-in-quick)
