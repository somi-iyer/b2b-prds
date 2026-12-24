# [AI NATIVE PRODUCT / FEATURE NAME] - PRD
## Intention - This one is co-created with AI based on recent learnings on native AI-Product Management and general Product Management experience from the past 

<!--
HOW TO USE THIS TEMPLATE
- Replace every [SQUARE BRACKET] placeholder with real content.
- Delete the HTML comment blocks once a section is filled, or keep them for reviewers.
- Keep each section short. If a section needs more than a page, link to a supporting doc.
- Do not remove sections. If one does not apply, write "N/A" and give a one-line reason.
-->

| Field | Value |
|---|---|
| Owner | [PM NAME] |
| Status | [Draft / In Review / Approved / Shipped] |
| Version | [v0.1] |
| Last updated | [YYYY-MM-DD] |
| Stakeholders | [Eng, Design, Data/ML, Legal, Support, etc.] |

---

## 1. Opportunity: User, Workflow, Problem, Hypothesis, Strategy Fit
### 1.1 User
[WHO is the user? Role, context, and segment size.]
<!-- Be specific. "Support agents at mid-size SaaS companies handling 50+ tickets/day" beats "customer support teams". Name one primary user; list secondary users separately. -->

### 1.2 Workflow
[WHAT is the user trying to get done today, step by step, and where does AI step in?]
<!-- Describe the current end-to-end workflow, then mark the step(s) this AI product changes. -->

### 1.3 Problem
[WHAT is painful, slow, costly, or error-prone in this workflow?]
<!-- State the problem without describing the solution. Include frequency and severity. Include data as evidence that proves that the problem is real and worth solving. -->

### 1.4 Hypothesis
[WHAT outcomes (for the user or the business) do we assume the intended solution will deliver, and HOW will we know the assumption is right?]
<!-- Do not explain the detailed solution here. Assumptions must be falsifiable. Name the metric and threshold that would prove it wrong. -->

### 1.5 Strategy Fit
[HOW does the intended solution support company/product strategy?]
<!-- Link to a strategic goal, OKR, or roadmap theme. Say why this and why now. -->

---

## 2. Solution: In Scope, Non-Goals, AI Applicability and Readiness, Potential Side-Effects, Work Breakdown
### 2.1 In Scope
- [ITEM 1]
- [ITEM 2]
<!-- List what is in scope. -->

### 2.2 Non-Goals
- [WHAT we are explicitly not doing, and WHY]
<!-- Non-goals prevent scope creep. Also include tempting adjacent ideas the team has agreed to defer. -->

### 2.3 AI Applicability and Readiness
- [DOES this problem really need AI to solve it? Why or why not?]
- [WHAT alternatives do we have? Non-AI solution, AI solution, build or buy.]
- [DO we have what the AI needs to solve the problem, and WHAT are the gaps?]
<!-- Data, context, knowledge base, tools etc., policies, skilled workforce. -->

### 2.4 Potential Side-Effects
- [POSSIBLE UNINTENDED CONSEQUENCE and HOW we will watch for it]
<!-- Think second-order: impact on other teams, user trust, over-reliance on AI, cost/latency, bias or fairness, privacy, support load, and effects on adjacent products. -->

### 2.5 Work Breakdown
[HOW will we deliver value in phases?]
<!-- Think of how you will deliver maximum value early and mitigate risks incrementally. One row per phase. -->

| Phase | Scope | Value delivered | Risk mitigated |
|---|---|---|---|
| [1] | [WHAT is built or Which Part is solved] | [WHAT value users or the business get] | [WHAT risk this phase reduces] |
| [2] | [SCOPE] | [VALUE] | [RISK] |

---

## 3. Rubric, Judges, Guardrails, Test Cases, Evals and Thresholds
### 3.1 Rubric
[HOW is a single AI output scored as good or bad?]
<!-- Define scoring criteria and rubric weights for each output. Weights should add up to 100%. This determines the weighted score of one output. For example, if one output scores Accuracy 4, Helpfulness 5, Tone 3: Weighted score = (0.5 × 4) + (0.3 × 5) + (0.2 × 3) = 4.1 out of 5. -->

| Criterion | Weight | 1 (Poor) | 3 (Acceptable) | 5 (Excellent) |
|---|---|---|---|---|
| [e.g. Accuracy] | [X%] | [DESCRIBE] | [DESCRIBE] | [DESCRIBE] |
| [e.g. Helpfulness] | [X%] | [DESCRIBE] | [DESCRIBE] | [DESCRIBE] |

### 3.2 Judges, Guardrails, Test Cases, Evals and Thresholds
[HOW is the complete AI product determined as fit for purpose across multiple outputs?]
<!-- For Guardrails: WHAT must the AI never do? Think safety, privacy, compliance, and brand rules (e.g. no PII leakage, no legal/medical advice). These need to be countered by blocking, re-writing, or escalation to a human. -->
<!-- For Evals: Think HOW will we measure quality before and after launch and detect regressions? For each eval, determine the dimension and the threshold on metrics like average weighted score or pass rate, and associate multiple slices or sets of test cases as applicable. Also set the type (deterministic/subjective), the judge (code and/or LLM and/or human), and the judge prompt or rubric version. -->
<!-- For Test Cases: organize by scenario as always. Consider scope: single step / agent / P2P / workflow. Tag each case to a set or slice. Note the input source: golden dataset, historical usage, live usage. -->
- [GUARDRAIL 1]
- [GUARDRAIL 2]
- [TESTCASE 1]
- [TESTCASE 2]
- [EVAL 1]
- [EVAL 2]

---

## 4. Prototype
- **Working prototype:** [LINK]
- **Decision log:** [LINK or table below]
<!-- Link the latest working prototype (not just mockups). The decision log records key choices (model, prompt, UX, data) so future readers know why things are the way they are. Add a row per meaningful decision. -->

| Date | Decision | Options considered | Rationale | Decided by |
|---|---|---|---|---|
| [YYYY-MM-DD] | [DECISION] | [A / B / C] | [WHY] | [NAME] |

---

## 5. Rollout and Rollback
### 5.1 Exposure
[WHO sees this first, and how does exposure grow?]
<!-- Define cohorts (internal, beta, % of users, regions, customer tiers) and how users are assigned (feature flag, allowlist). -->

### 5.2 Ramp Gates
<!-- Each stage must pass its gate before expanding. Gates should use eval, quality, safety, and business metrics, not just time elapsed. -->

| Stage | Exposure | Duration | Gate to advance (metric ≥ / ≤ threshold) |
|---|---|---|---|
| 1 | [Internal / 1%] | [X days] | [GATE] |
| 2 | [10%] | [X days] | [GATE] |
| 3 | [50%] | [X days] | [GATE] |
| 4 | [100%] | — | [GATE] |

### 5.3 Kill Switch
- **Trigger conditions:** [METRIC / INCIDENT THAT FORCES ROLLBACK]
- **Owner (who can pull it):** [NAME / ROLE]
- **Mechanism:** [FEATURE FLAG / CONFIG / MODEL VERSION REVERT]
- **Time to disable:** [X minutes]
- **Fallback experience:** [WHAT USERS SEE AFTER ROLLBACK]
<!-- Test the kill switch before launch. Rollback should not require a code deploy if possible. -->

---

## 6. Release Criteria, Change Log, Lessons Learnt
### 6.1 Release Criteria
<!-- Go/no-go checklist. Every item must be checked (or explicitly waived with an approver) before full release. -->

- [ ] Eval thresholds met
- [ ] Guardrails tested and passing
- [ ] Kill switch tested
- [ ] Legal / privacy / security review complete — [APPROVER]
- [ ] Monitoring and alerts in place — [DASHBOARD LINK]
- [ ] Support and documentation ready
- [ ] [ADD CUSTOM CRITERIA]

### 6.2 Change Log
<!-- Record every change to scope, model, prompts, thresholds, or rollout after approval. Newest first. -->

| Version | Date | Change | Reason | Author |
|---|---|---|---|---|
| [v0.1] | [YYYY-MM-DD] | [WHAT CHANGED] | [WHY] | [NAME] |

### 6.3 Lessons Learnt
<!-- Fill in after launch and revisit at 30/90 days. Be candid and specific. -->

- **What worked:** [ITEM]
- **What did not:** [ITEM]
- **Surprises (including AI failure modes):** [ITEM]
- **What we would do differently:** [ITEM]
- **Follow-ups:** [ITEM]
