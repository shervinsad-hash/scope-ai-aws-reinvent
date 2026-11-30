# Portfolio IQ Business Plan

Scope AI · Founder working plan · November 30, 2026 · All business figures are in CAD unless marked US$.

## Executive summary

**Problem.** Before a client portfolio review, associate advisors at some independent Canadian wealth firms still piece together holdings reports, policy targets and transaction records. They spend time working out what changed, chasing unclear figures and assembling notes the lead advisor can trust. Team leads have little basis for judging whether a different workflow would reduce that work without missing important exceptions.

**Proposed agentic solution.** Portfolio IQ prepares a review brief that shows what changed, points to the evidence and surfaces questions that need a person’s judgment. The associate can resolve uncertainties in one place, and the advisor approves what is ready for the meeting.

**Business decision.** Test this workflow in two paid pilots. Look for a 30% reduction in median preparation time, zero missed material exceptions in the agreed test cases, and one firm willing to subscribe after seeing its own results.

## Customer and product

**Early buyer.** Target independent firms whose associates open multiple exports or spreadsheets to prepare reviews. The associate advisor uses it, the lead advisor approves the brief, and the owner or head of operations buys it. Prioritize firms with a consistent export format and enough portfolio reviews to measure time saved. Jump and Advisor360° already offer portfolio-aware meeting preparation, so test whether a narrow workflow for source-row verification and exception resolution fills a gap for a specific team. [Jump meeting preparation](https://jump.ai/products/meet/pre-meeting-prep) · [Advisor360° Meeting Prep](https://www.advisor360.com/meeting-prep)

**Maya Patel demo.** Show 60% to 67% reported equity exposure against the firm’s 65% review threshold. Click the figure to open the source rows and show the stale international ETF price that makes 67% provisional. Show the $25,000 cash increase. If an approved ledger is available, look up the source. If evidence is incomplete, preserve the check in the brief for the advisor. Finish by showing approval and the dated evidence trail. Maya and the holdings are fictional.

## Solution implementation and milestones

Apply Scope AI’s leadership philosophy throughout delivery. **Ambition** starts with what associates and advisors want from a better review. **Intelligence** grounds decisions in observed work and comparative results. **Trust** comes from clear ownership, source evidence and following through on commitments. The milestones below apply these founder-approved principles to Portfolio IQ.

| Milestone | Scope AI principle in practice | Delivery and decision |
|---|---|---|
| **Weeks 1–2 · Observe the work** | **People and strong ground.** Watch an associate prepare a recent review. Ask what they want to keep, where they lose time and what the advisor needs to trust a figure. | Scope AI and the design partner agree on one recurring problem, its time baseline, an acceptable export format and who owns approval. Decide whether the job is frequent enough to pursue. |
| **Weeks 3–4 · Demonstrate one review** | **Plumbing and poetry.** Build enough of the workflow for the associate to carry out a review and explain why the change matters in their own terms. | Demo Maya’s case end to end. The associate can find the source of 67%, recognize the stale price and tell which action belongs to them. Confirm what to change before the pilot. |
| **Weeks 5–8 · Prepare the paid pilot** | **Integrity and infrastructure.** Agree on responsibilities, approved data use, escalation, training and support. Give associates time to test the workflow and raise concerns. | A firm sponsor signs the pilot scope. The designated approver can inspect evidence, correct or return a brief and resume the current process if needed. Verify the approved data path before use. |
| **Weeks 9–12 · Measure and decide** | **Impact and rethinking.** Compare preparation time and quality with the current process. Ask who saved time and who took on extra work. | Use **Check → Assess → Rethink → Decide** with the sponsor. Convert if the workflow meets the pilot targets and the buyer sees value at its actual volume. Adjust or stop if the evidence points elsewhere. |

Use the **four I’s** at the pilot decision. **Intent** is a less burdensome review. **Integrity** means showing uncertainty and keeping the advisor accountable. **Infrastructure** includes secured data, a usable workflow, training and support. **Impact** is the observed change in preparation time, quality and workload.

### Feature sequence and build budget

The effort below assumes CAD 75/hour for founder time or equivalent contractor work. Hours are scope estimates. The first five features form the synthetic demo. Features six through nine prepare the controlled paid pilot.

| Phase | Feature | Hours | Labor | What must work |
|---|---|---:|---:|---|
| Demo 1 | CSV intake and Maya fixture | 12 | $900 | Validate firm, date, account and security identifiers. Accept two holdings exports and a versioned policy. |
| Demo 2 | Deterministic calculations | 24 | $1,800 | Reconcile value, calculate weights and cash changes, flag stale input and label provisional figures. |
| Demo 3 | Context and evidence | 16 | $1,200 | Store source rows, as-of dates, input and policy versions, evidence IDs and unresolved exceptions. |
| Demo 4 | Managed agent and brief | 16 | $1,200 | Deploy one LangSmith agent. It drafts the brief and maps material claims to evidence IDs. |
| Demo 5 | Validation and evaluations | 16 | $1,200 | Verify numeric claims and citations. Test stale data, incomplete ledger, missing values and mismatched accounts. |
| Pilot 6 | Firm access and data controls | 28 | $2,100 | Authorize scoped uploads and records, isolate firms, set retention and redact traces. Confirm pilot data handling. |
| Pilot 7 | Advisor review and export | 20 | $1,500 | Open evidence, edit the draft, record sign-off and export the approved version. |
| Pilot 8 | Read-only transaction MCP | 20 | $1,500 | Support one approved account-and-date ledger lookup. Use a secure file import if the pilot firm has no approved endpoint. |
| Pilot 9 | Usage budgets and run recovery | 16 | $1,200 | Track tokens, latency, requests and cost. Cap execution, handle retries and preserve a human fallback. |
| Optional | Independent verifier agent | 16 | $1,200 | Compare catches and false positives on labeled cases before enabling it. |
| Optional | Second data connector | 32 | $2,400 | Scope and price after recurring demand and provider access are confirmed. |

**Build budget.** The demo is 84 hours and $6,300 in labor. The next 84 hours bring the paid-pilot build to $12,600 in labor. Allow $2,500 for external security or privacy review and $420 for three months of pre-launch shared infrastructure, for a **$15,520 economic cost**. If the founder does the build, the modeled cash reserve is **$2,920**, before founder compensation, customer acquisition, taxes, licensed market data, and any enterprise hosting requirements.

## Agentic solution and components

**Workflow.** Upload the two snapshots and firm policy → validate and calculate → assemble the review context → retrieve evidence when needed → draft and check the brief → advisor approval → export and audit.

| Component | Responsibility |
|---|---|
| **Advisor workspace and review API** | Create the review, track status, show findings and their evidence, and save edits and approvals under the signed-in identity. |
| **Secure intake and portfolio calculations** | Store the approved files and policy version. Python validates inputs, reconciles totals, calculates weights and flags stale prices, cash changes and gaps. |
| **Context and state** | Assemble a structured record for one firm, portfolio and review date. Give the model the relevant policy excerpt, calculated facts, exception statuses and evidence IDs. Save source versions and the state needed to resume a review. |
| **Agent and model** | One LangSmith Managed Deep Agent selects a permitted follow-up when evidence is missing and drafts a structured brief. Route model calls through Bedrock once the billing and data paths are verified. |
| **Evidence tool and MCP** | Expose a read-only ledger lookup by authorized account and date. Derive access from the signed-in firm and approved scope. Return evidence IDs and clear found, missing or ambiguous results. Use an approved ledger upload when no connector exists. |
| **Verification, approval and monitoring** | Application rules check figures and citations. Material exceptions require a documented disposition before approval. Record who approved which version. Redact traces and track costs and errors per review. |

**Where a second agent fits.** Compare the baseline with a separate verifier that gets the draft and its evidence package. Give it no external tools and ask it to flag unsupported interpretations or overlooked exceptions. Measure incremental material catches, false positives and time before enabling it. The advisor remains the approval owner.

**Where automation pauses.** If the selected price or ledger evidence is missing, the brief marks that finding provisional or unresolved and routes it to the associate. Model calls and tool requests have a per-review budget. A failed run can be retried from the saved review state, and associates can complete the review using the firm’s existing workflow.

**First deployment.** Use LangSmith Cloud with synthetic data and AWS-backed tools. Before a buyer-approved data pilot, map where files, model inputs, agent state, audit logs and traces are processed and retained. Confirm the firm’s approved hosting path and obtain a BYOC quote if appropriate. Managed Deep Agents is in beta on LangSmith Cloud and BYOC. [Managed Deep Agents](https://docs.langchain.com/langsmith/python/managed-deep-agents-overview) · [LangSmith BYOC on AWS](https://www.langchain.com/blog/langsmith-byoc-aws-gc-azure)

## Advisor workspace design

Start with a desktop review workspace. The associate should be able to answer a question about a figure and open its evidence without losing their place. Design the approval path around the advisor’s existing decision rights.

| Screen | What the user can do |
|---|---|
| **Review queue** | See drafts, open issues and approvals. Open a review or start a new one. |
| **New review** | Select the household and review date, upload the two statements and select the applicable policy. Correct input issues where they appear. |
| **Review workspace** | See a concise brief on the left and inspect underlying dates, calculations and source rows on the right. Select Equity exposure, Cash change or Portfolio value to change the evidence panel. |
| **Approval and export** | Resolve or record the disposition of material issues, return the draft for edits, or approve the current version. Export the approved brief and view its review history. |

**Design details.** Show the status beside the figure using words such as *Provisional* and *Unresolved*. Keep the stale price visible from the brief and from approval. Use keyboard-accessible controls, readable tables and a single-column layout on narrow screens.

![Maya Patel review workspace](portfolio-iq-review-mockup.png)

Download the [interactive workspace mockup](portfolio-iq-review-mockup.html) to open it in a browser and inspect each finding.

## Platform options

| Option | When to choose it | Implementation path |
|---|---|---|
| **LangSmith and AWS** | First choice for the synthetic demo and continuity with Scope AI’s Learning Lab. | Keep the agent on LangSmith Managed Deep Agents. Use AWS for portfolio data, deterministic services and the intended Bedrock model path. Evaluate LangSmith BYOC on AWS if the pilot requires a customer-owned data plane. |
| **AWS-native agent hosting** | Consider if a design partner wants the agent runtime and workload operations in an approved AWS footprint. | Deploy the review logic with LangGraph on AgentCore Runtime. Use Bedrock for inference and AgentCore Gateway if needed for MCP. Revalidate permissions, tracing, region and pricing. |
| **Microsoft Azure** | Consider when a customer already requires Azure identity and hosting. | Evaluate a hosted agent on Microsoft Foundry Agent Service with Entra identity and approved MCP access. Substitute Azure storage and compute for the AWS equivalents and verify regional availability and terms. |

Keep the UI, review API, Python calculations, evidence schema and evaluation cases independent of the agent host. Use a React or Next.js web app and a versioned backend API. Provider-specific identity, storage and inference need adapters and a fresh acceptance test when changing platforms. Fund a second deployment path only when a buyer or operating requirement justifies it. [AWS AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html) · [Microsoft Foundry hosted agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)

## What to ask AWS for at re:Invent

Ask for a **30-minute working session with an AWS Startups solutions architect**, ideally with a Canadian financial-services contact. Bring one end-to-end architecture diagram or flow, the fictional Maya review, your 90-day pilot plan and the cost model. Ask to leave with a named follow-up and written answers to these decisions. [AWS Startup Plaza](https://aws.amazon.com/aws-startups/startups-at-aws-reinvent-2026/) · [AWS Startup Advisor](https://aws.amazon.com/aws-startups/advisor/)

1. **Activate and budget.** Confirm the tier Scope AI qualifies for, the account and application requirements, eligible Bedrock and AWS infrastructure spend, and the process or contact for filing. Request a bill-of-materials review for synthetic demo and pilot separately. Keep third-party LangSmith charges as their own line. [AWS Activate](https://aws.amazon.com/startups/credits/) · [Activate terms](https://aws.amazon.com/activate/terms/)

2. **Bedrock model path.** Confirm the preferred model and inference profile, where processing occurs, whether there is cross-Region routing, the exact rate and any quotas. Carry the confirmed data path to the pilot firm for review. [Bedrock regional availability](https://docs.aws.amazon.com/bedrock/latest/userguide/endpoints-region-availability.html) · [Bedrock inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-limited-model-selection.html)

3. **Account and architecture.** Ask for a minimal AWS sandbox reference covering IAM workload identity, private storage, encryption, logging and spend alerts. Ask how to test a scoped Lambda or Gateway tool call from LangSmith and when AgentCore Runtime would be a better fit.

4. **Next meeting and pilot support.** Ask who can review the data-flow design and security boundary before the first pilot. Ask whether the AWS team can introduce relevant design partners or ecosystem contacts. Scope AI owns product delivery, and the firm owns its decision to approve data use.

## Cost to deliver a review

| Scenario | Model turns | Total input / output tokens | MCP requests | Variable cost per brief |
|---|---:|---:|---:|---:|
| Fixed template baseline | 0 | 0 / 0 | 0 | $0.04 |
| One managed review agent | 3 | 14,000 / 2,400 | 3 | $0.14 |
| Review agent and verifier | 6 | 32,000 / 5,000 | 5 | $0.32 |

The base case includes a 20% usage buffer and CAD 1.40 per US$1. The Sonnet 5.5 benchmark is US$2 per million input tokens and US$10 per million output tokens. Verify the actual Bedrock price for the selected inference profile. At base usage, model inference is about $0.09 per brief, the Gateway request fee is below a cent, and the incremental backend and telemetry allowance is about $0.05. The shared platform reserve is **$140/month**, based on one US$39 LangSmith Plus operator seat, US$21 LangSmith metering reserve and US$40 AWS allowance. Verify billing and trace retention for the actual deployment. Agent model turns and gateway requests are measured separately. Paid data providers, extra environments and enterprise terms can materially change the budget. [Anthropic model rates](https://www.anthropic.com/claude/sonnet) · [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) · [AWS Gateway pricing](https://aws.amazon.com/bedrock/agentcore/pricing/) · [LangSmith pricing](https://www.langchain.com/pricing)

## Pricing and financial plan

- **Pilot.** Invoice $750 at kickoff and $750 on delivery. Include two users, one agreed export mapping, up to 20 briefs, and a comparison against the current workflow. At 10 hours of delivery work, direct cost is about $898 and contribution is about $602 before development and acquisition.

- **Subscription.** Test $499 per firm per month, invoiced monthly, for three users and 50 completed briefs. A completed brief is one household review for one date. Scope AI absorbs system retries and edits. Offer pre-approved additional briefs at $8 each. Consider a $750 standard setup fee for direct subscription customers and waive it after a paid pilot. Quote custom connector work separately.

- **Buyer value.** At 50 reviews a month and $90/hour of loaded staff time, the fee is covered by saving about 6.7 minutes per review. At 20 reviews, it takes about 16.6 minutes. A 30% reduction on a 30-minute baseline is nine minutes, worth about $675 in staff capacity at 50 reviews and $270 at 20. Check quarter-end volume and annual frequency before quoting.

| Paying firms | Monthly recurring revenue | Monthly operating surplus |
|---:|---:|---:|
| 1 | $499 | −$478 |
| 5 | $2,495 | $1,171 |
| 10 | $4,990 | $3,231 |

These scenarios assume 50 briefs and one hour of support per firm per month, a $5 per-firm billing reserve, $140 shared platform costs and $750 recurring overhead. Modeled recurring break-even is three firms. At a stable five firms, recovering the initial $15,520 would take about 13 months, before ramp, tax and one-time acquisition. Treat this as a steady-state view. An enterprise hosting quote or higher support time can materially change the break-even point.

## How to win the first customers

1. **Days 1–30.** Use the Maya demo at re:Invent and warm introductions from wealth-operations contacts. Ask associates to show a recent portfolio review with sensitive details removed. Record who gathers the reports, which checks take time, review volume by quarter, who approves the pilot and who owns the budget.

2. **Days 31–60.** Qualify design partners and sign a paid pilot with one or two firms. Confirm the export mapping, training, baseline and data approvals. Agree on which exceptions are material before measuring results.

3. **Days 61–90.** Run the four-week pilot. Time cases from gathering inputs through advisor approval and include correction effort. Compare cases of similar complexity. Record setup hours, per-brief cost, corrections and unresolved exceptions. Ask for conversion when the measured results meet the agreed targets and the economics work at the firm’s actual volume.

**First-cohort planning target.** Approach 30 relevant firms through permission-based follow-up and introductions, aim for 12 workflow interviews, six qualified demos, two paid pilots and one recurring conversion. At 35 founder hours and $300 of expenses, one conversion implies $2,925 in modeled acquisition cost and about seven months of payback on per-firm contribution before shared costs. Record actuals as you go. [CRTC guidance for commercial outreach](https://crtc.gc.ca/eng/com500/guide.htm)

> “Could you walk me through the last client review where someone had to chase down a number? If that happens regularly, I can run a four-week paid pilot on your standard export and compare the time and corrections against how your team works today.”

**Funding.** Model the business at full cost. Use AWS Activate, if approved, to offset eligible AWS spend. Keep LangSmith charges and customer revenue in the budget as separate items. [AWS Activate](https://aws.amazon.com/startups/credits/) · [AWS Activate terms](https://aws.amazon.com/activate/terms/)

[Editable financial model](portfolio-iq-financial-model.xlsx) · [Shervin’s re:Invent materials](../)
