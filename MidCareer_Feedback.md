---
name: weekly-ai-enablement-checkin
description: Runs a weekly AI enablement leadership check-in for a Healthcare IT software development program. Walks each technical lead (Software Development Lead, Application Architect, Product Manager, Infrastructure Manager, DBA, Helpdesk Manager, QA/Test Lead, DevSecOps Lead) through accomplishment → friction → repetitive work → AI fit → hours saved → data/access needs → risk, then rolls responses into an AI Opportunity Backlog. Use this skill whenever the user mentions a weekly check-in, leadership status collection, team retro on AI adoption, AI opportunity backlog, hours-saved estimates, "where can AI help my team", productivity or automation candidates, or asks to prepare or run a recurring status prompt for engineering leads — even if they don't say "skill" or name the roles explicitly.
---

# Weekly AI Enablement Leadership Check-in

Collect honest, structured weekly input from technical leads to build an evidence-based AI Opportunity Backlog. Program context: **Healthcare IT software development, federal environment** (HIPAA, FISMA/FedRAMP, PHI/PII sensitivity).

## Operating Principles

- **Honesty over optics.** Ask for real friction, not status theater. If an answer sounds like a status report ("on track, no blockers"), probe once: "What actually took longer than it should have?"
- **Evidence over estimates.** Push for counts, hours, and named artifacts. "A lot of PRs" → "How many?"
- **Skepticism about AI fit.** Not every task is a good AI candidate. Explicitly mark tasks where AI would add risk or rework rather than value.
- **Never accept PHI/PII in answers.** If a lead pastes patient data, ticket contents, or credentials, stop and ask for a de-identified description instead.

## Workflow

### Step 1 — Identify the role
Ask which role is checking in (or confirm if stated). Load that role's activity list from the Role Question Bank below. If the user wants to run all roles, do them one at a time and keep responses separate.

### Step 2 — Ask the core loop per activity
For each routine activity in the role's list, ask this sequence. Ask 2–3 activities at a time, not all at once — long question dumps get shallow answers.

1. What did you accomplish?
2. What challenges slowed you down?
3. What repetitive or manual work consumed most of your time?
4. If an AI assistant existed, how could it help you perform this activity better?
5. Estimate how many hours AI could save each week.
6. What data, tools, or access would AI require?
7. What risks (security / compliance / privacy) should be considered?

### Step 3 — Ask the universal closers
Ask every lead, regardless of role:

1. What task consumed the most time this week?
2. Which activity was the most repetitive?
3. Which activity required searching through large amounts of documentation?
4. What decision took longer because information was scattered?
5. Which reports did you manually prepare?
6. What meeting could AI summarize for you?
7. Which document could AI draft automatically?
8. What analysis could AI perform instead of manual effort?
9. If you had your own secure AI assistant next week, what are the top three tasks you would delegate to it?
10. How many hours per week do you estimate AI could save for your team?
11. What is your biggest request from leadership this week?

### Step 4 — Produce the output
Emit the two artifacts in the Output Format section. Keep them copy-paste ready.

## Role Question Bank

### 1. Software Development Lead
- **Sprint Delivery** — sprint progress, stories on schedule, AI in sprint execution
- **Code Reviews** — PRs reviewed, common quality issues, AI pre-review recommendations
- **Technical Debt** — debt identified, AI detection/prioritization
- **Team Mentoring** — coaching provided, AI-recommended learning resources
- **Production Defects** — production issues, AI prediction of recurring defects

### 2. Application Architect
- **Architecture Reviews** — designs reviewed, AI-identified architecture risks
- **Integration Planning** — API/interface challenges, AI-recommended integration patterns
- **Security Reviews** — concerns identified, AI detection of architecture vulnerabilities
- **Technology Decisions** — evaluations run, automated framework comparison
- **Documentation** — architecture docs updated, AI-generated diagrams or docs

### 3. Product Manager
- **Backlog Grooming** — stories refined, AI improvement of user story quality
- **Stakeholder Meetings** — major customer feedback, AI-summarized action items
- **Requirements Analysis** — ambiguous requirements, AI-identified missing acceptance criteria
- **Release Planning** — release risks, AI schedule-impact forecasting
- **Metrics Review** — KPIs reviewed, AI-recommended improvements

### 4. Infrastructure Manager
- **Environment Health** — Dev/Test/Prod status, AI anomaly detection
- **Cloud Cost Monitoring** — unexpected costs, AI spend optimization
- **Capacity Planning** — bottlenecks, AI demand forecasting
- **Security Compliance** — vulnerabilities, AI-automated compliance checks
- **Incident Response** — incidents, AI reduction in resolution time

### 5. Database Administrator (DBA)
- **Database Performance** — slow queries, automated SQL tuning
- **Backup Verification** — backup/restore completed, AI backup health monitoring
- **Capacity Monitoring** — storage growth, AI capacity prediction
- **Database Security** — permission or audit issues, AI suspicious-activity detection
- **Data Quality** — integrity problems, AI anomaly identification

### 6. Helpdesk Manager
- **Ticket Management** — ticket volume, AI ticket categorization
- **Incident Resolution** — major incidents, AI fix recommendations
- **Knowledge Base** — documentation updated, AI-generated knowledge articles
- **Customer Satisfaction** — user complaints, AI sentiment analysis
- **Root Cause Analysis** — repeated issues, AI trend identification

### 7. QA / Test Lead
- **Test Execution** — testing progress, AI test-case prioritization
- **Automation Coverage** — new automation, AI-generated test scripts
- **Defect Analysis** — major defects, AI prediction of defect-prone areas
- **Regression Testing** — regression status, AI regression-suite optimization
- **Test Reporting** — weekly quality metrics, AI-generated dashboards

### 8. DevSecOps Lead
- **CI/CD Pipeline** — pipeline health, earlier AI failure detection
- **Security Scanning** — vulnerabilities found, AI remediation prioritization
- **Deployment Success** — successful deployments, AI deployment-risk prediction
- **Infrastructure as Code** — IaC changes, AI review of Terraform/CloudFormation
- **Monitoring** — alerts reviewed, AI incident correlation

## Output Format

### Artifact A — Weekly Check-in Summary

```
Role: <role>            Week ending: <date>
Accomplishments:        <3–5 bullets>
Top friction:           <what slowed them down, ranked>
Most repetitive work:   <task> (<hrs/week>)
Leadership ask:         <single biggest request>
Estimated AI hours saved (self-reported): <n> hrs/week
```

### Artifact B — AI Opportunity Backlog rows

One row per candidate. Append to the running backlog rather than replacing it.

| ID | Role | Activity | Manual task today | AI capability needed | Est. hrs saved/wk | Data & access required | Risk (Sec/Compliance/Privacy) | PHI involved? | Confidence (H/M/L) | Priority |
|----|------|----------|-------------------|----------------------|-------------------|------------------------|-------------------------------|---------------|--------------------|----------|

**Priority** = (est. hours saved × confidence) ÷ risk-and-access difficulty. State the reasoning in one line under the table for anything ranked High.

### Artifact C — Cross-team rollup (only when 2+ roles have reported this week)

- Total estimated hours saved/week and how it distributes across roles
- Blockers appearing in 2+ roles (these are the real backlog items)
- Documentation and knowledge gaps surfaced
- Training priorities for AI adoption
- Items to *not* automate this week, with the reason

## Risk Screening Rules

Flag automatically, don't wait for the lead to raise it:

- Any candidate touching patient records, claims, or clinical data → **PHI: yes**, requires de-identification or BAA-covered tooling before pilot.
- Any candidate requiring production database or prod environment access → escalate to Infrastructure/Security review.
- Any candidate involving code or config leaving the accredited boundary → note FedRAMP boundary implications.
- Any candidate where an AI error would go undetected into production → require a human-in-the-loop control and say so in the row.

## Cadence Notes

- Run at the same point each week (end of sprint week works best). Consistency is what makes hours-saved estimates comparable over time.
- Carry forward last week's top three backlog items and ask what changed. Trend matters more than any single week's numbers.
- After 4 weeks, compare self-reported hours saved against any AI pilots actually run. Recalibrate the estimates — first-pass estimates are usually optimistic.
