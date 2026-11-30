# Amazon leadership lessons from AWS re:Invent 2026

Shervin’s conference notes · November 30, 2026

Amazon’s slides used its Leadership Principles as guardrails for organizational design and introduced a shared vocabulary for how AI changes work. The notes below summarize those ideas, followed by practices Scope AI could test.

## Lessons from Amazon

### Use leadership principles to guide changes in how work is organized

Customer Obsession grounds decisions in the outcome people need. Ownership makes responsibility clear across handoffs. Dive Deep and Learn and Be Curious encourage leaders to check evidence and reconsider assumptions. Earn Trust and Deliver Results connect the way a team works to the outcomes it delivers. [Amazon Leadership Principles](https://www.aboutamazon.com/about-us/leadership-principles)

The slides invited teams to question job families, role guidelines, job levels, team size and structure, team scope, operating cadence, and business rituals. The “two pizza → two bagel” line raised the question of how small a team can be while still owning an outcome and having enough expertise and backup to deliver it.

### Match the speed of a decision to how easily it can be reversed

Amazon’s door metaphor distinguishes decisions that are difficult to undo from decisions that can be reversed. A small team can make a bounded, reversible decision quickly. A decision with lasting consequences calls for more evidence and a clear owner. [Amazon’s 2015 letter to shareholders](https://ir.aboutamazon.com/files/doc_financials/annual/2015-Letter-to-Shareholders.PDF)

### Give people a common vocabulary for how AI changes work

Start with the mission and work backward from the outcome. Use the three models to describe the change at the individual, team, and system levels.

| Level | AI enhanced | AI native | AI frontier |
|---|---|---|---|
| Individual | Someone uses AI to help carry out work in their existing role. | A person orchestrates their work around an explicit division of responsibilities with AI. | A named person owns delegated agent work and its results. |
| Team | Individuals use AI within the team’s existing workflow. | The team redesigns the workflow and makes the handoffs between people and AI explicit. | The team plans for agents as part of its capacity. |
| System | Provide approved tools, access, and basic policies. | Provide shared standards, infrastructure, and talent practices so workflow redesign is repeatable. | Govern autonomous work through oversight, management, and workforce planning. |

### Make agent-enabled work teachable and recoverable

The early operating principles in the slides were to make working knowledge explicit and usable, give humans responsibility for intent and judgment, set clear conditions for what agents can do, make recurring work and decisions repeatable, and make failures visible with a clear path to recovery. Draw the scope around work the team can verify and sustain. Treat these as starting principles that can improve as teams learn.

### Emerging patterns for AI-enabled work

- **Individual.** Give a person ownership of the result and responsibility for judgments the agent cannot resolve.
- **Team.** Organize around the outcome and make each handoff clear, including who reviews and who steps in when work stalls.
- **Value delivery.** Measure when the customer or next team receives usable work. Time spent waiting for review counts toward that outcome.
- **AI context.** Make the goal, instructions, relevant knowledge, quality criteria, and boundaries clear enough for others to use and check.
- **Systems.** Capture improvements in a form other teams can reuse. Give someone ownership of the shared workflow, examples, and checks so the improvement persists.

Leaders need to plan time for quality checks, assign a reviewer, and give that person the authority to return or pause work when the evidence is weak.

## Building an AI transformation portfolio

### 1. Place the bet where the outcome is constrained

Name the customer, business, or operational outcome and follow a recent case to see where progress slows. For Portfolio IQ, the outcome is an accurate, advisor-approved brief ready before the client meeting. Ask an associate to walk through a review where they had to chase down a figure. Track hands-on work and waiting time separately. If repeated comparison and verification are the constraint, test a source-linked holdings comparison. If fresh data or advisor availability is the constraint, test earlier exception routing or a clearer evidence view for sign-off.

### 2. Change the conditions around the work

Let the work teach you what to build. Follow a real case and ask what the person needed to know, which records they used, how they verified those records, and who they depended on to finish.

| Level | What to establish |
|---|---|
| Individual contribution | Specify what people frame, decide, verify, and own, and which tasks they can delegate. For Portfolio IQ, the associate resolves exceptions and the advisor approves the brief. |
| Team workflow | Specify who gathers inputs, handles exceptions, corrects source data, and approves the brief. Check the reviewers’ capacity and agree on a fallback when evidence is incomplete. |
| System conditions | Establish the relevant policy context, trusted records and their dates, access permissions, quality checks, and escalation path. For Maya’s fictional review, a stale ETF price makes the reported 67% equity exposure provisional. The workflow needs the source date, the firm’s rule, and a named person who can obtain a corrected price. |

### 3. Use evidence to decide the next investment

- **Define success before the experiment.** For the Portfolio IQ pilot, the proposed target is a 30% reduction in median preparation time and zero missed material exceptions in the agreed cases. Track elapsed time through advisor approval, hands-on effort by role, corrections, and the approval queue.
- **Establish the baseline and evidence standard.** Measure the current workflow on comparable cases, including cases with stale or missing data. Ask the advisor to agree on what counts as a material exception. A few walkthroughs can identify a constraint. Expansion calls for representative cases and evidence that the team can handle the expected review load.
- **Run, observe, and decide.** **Continue** when the early signal is promising and more evidence is needed. **Adapt** when the work exposes a different constraint or a broken handoff. **Scale** when the pilot meets its agreed targets and the team can sustain review quality and capacity. **Stop** when the constraint persists or the cost and effort outweigh the benefit.
- **Capture and share the learning.** Record the baseline, experiment, results, decision, and what would make the team revisit it. Share the note and turn recurring failures into checks or regression cases.

## Practices Scope AI could test

1. **Set the mission and give the team autonomy within it.** Use Scope AI’s ambition, intelligence, and trust lens. Ask the people doing the work what they want to achieve, which parts of the current process serve a purpose, and what they worry about losing. Agree on the outcome, the decision owner, and when to escalate. Let the team choose how to test improvements.
2. **Review job responsibilities and planning cadence with the people affected.** When the agent takes on drafting, give explicit ownership to evidence verification, exception handling, and approval. Preserve opportunities for junior staff to learn how those judgments are made. Use annual direction, quarterly investment decisions, and weekly product reviews as a starting cadence to test.
3. **Treat staffing decisions as one-way doors.** Testing an agent on sample work is reversible. Letting experienced staff go can take away expertise, relationships, and the capacity to handle exceptions. Before making workforce decisions, examine the work that disappeared, the work that moved to someone else, and what recovery requires when the agent fails.
4. **Set a baseline and run a bounded experiment.** Compare similar cases from intake to human sign-off. Measure effort by role, elapsed time, corrections, and material exceptions. Ask what got easier and what became harder. At the weekly review, decide whether to continue, adjust, or stop.
5. **Hang a sign for the next team.** Share what you tried, what worked, what failed, how you recovered, and what would justify trying again. Leaders can model this by bringing their own failed experiments to the review. Turn recurring failures into updated guidance, an explicit check, or a regression case.

### Apply it to the Portfolio IQ pilot

Treat the first pilot as **AI native**. The agent compares holdings, retrieves permitted evidence, and drafts a brief. The associate verifies uncertain figures. The advisor owns approval. When a stale price makes Maya Patel’s fictional 67% equity exposure provisional, show the source date, flag the issue for the associate, and let the team finish through its existing process if needed.

An illustrative baseline of 30 minutes compared with 21 minutes represents a 30% reduction. Check whether the associate saved time while the advisor took on extra review. Compare quality on the agreed test cases before expanding. Use measured throughput, review effort, and recovery performance before counting agents as dependable capacity. [Portfolio IQ business plan](scope-ai-portfolio/business-plan.md)

**Measure review capacity alongside delivery time.** Track elapsed time from intake to an approved brief, active review and correction time by role, and how long drafts wait for sign-off. If drafts arrive faster and the approval queue grows, check where reviewers need more time, clearer evidence, or tighter limits on what the agent handles.

### What to do Monday morning

For Scope AI, start with a short walkthrough of one recent portfolio review with the associate who prepared it and the advisor who approved it. Use a sanitized example and leave with four decisions.

1. **Name the outcome and owner.** Get an accurate brief approved before the client meeting. Confirm who owns the review and who can approve it.
2. **Pick one bottleneck.** Trace where time went from intake to sign-off. If tracing figures across exports repeatedly delays the review, test a source-linked comparison. Agree up front on the timing baseline and what counts as a material exception.
3. **Give the team and agent the context to run the test.** Write down the relevant firm policy, source and as-of dates, what the agent may retrieve, and when it hands the work back. Reserve time for the associate’s checks and the advisor’s judgment.
4. **Make useful changes repeatable.** At the next review, decide whether to keep or adjust the test. If it helped, save the workflow instructions, a sanitized example, and its verification checks in the shared playbook. Name who keeps them current. If it fell short, record what happened and where a future team should start.
