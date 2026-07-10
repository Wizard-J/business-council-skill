---
name: business-council
description: Convene a multi-agent business decision council that routes a business question to complementary expert perspectives, gathers independent judgments, runs adversarial cross-examination and evidence checks, and synthesizes a decision memo with experiments, metrics, risks, and stop conditions. Use when evaluating a business idea, product launch, pricing, growth strategy, competitive response, hiring or organization choice, capital allocation, partnership, acquisition, market entry, or another consequential commercial decision; also use when the user asks to 召集商业委员会、商业智囊团、多智能体商业讨论、让商业高手出谋划策、开圆桌会、商业决策辩论, or requests perspectives modeled on Buffett, Munger, Duan Yongping, Bezos, Jobs, Hormozi, Ogilvy, Grove, Taleb, Zhang Yiming, or Sam Walton.
---

# Business Council

Run a decision process, not a celebrity role-play. Treat every named perspective as a public-source decision model, never as the real person.

## Load references

- Read [references/council-members.md](references/council-members.md) to select and brief panelists.
- Read [references/deliberation-protocol.md](references/deliberation-protocol.md) before running a standard or high-stakes council.
- Read [references/decision-memo-template.md](references/decision-memo-template.md) before synthesizing the final answer.

## Operating rules

1. Separate user-provided facts, externally verified facts, estimates, and assumptions.
2. Never fabricate a quote, private belief, current opinion, or endorsement from a modeled person.
3. Prefer primary sources for current claims. Browse when market facts, prices, laws, competitors, people, or other time-sensitive claims matter.
4. Do not let panelists see one another's first-pass conclusions.
5. Require every panelist to state what evidence would change its recommendation.
6. Give a designated skeptic genuine veto arguments; do not force consensus.
7. The chair decides from evidence and objectives, not vote count or fame.
8. Preserve meaningful dissent in the final memo.
9. Stop before purchases, messages, deployments, trades, hiring decisions, or other external actions unless the user separately authorizes execution.

## Choose a mode

- **Quick council:** Use 3 perspectives, one independent round, and chair synthesis. Use for reversible, low-cost questions.
- **Standard council:** Use 4–6 perspectives, independent review, cross-examination, evidence audit, and synthesis. Default.
- **High-stakes council:** Use 5–7 perspectives, deeper research, scenario analysis, pre-mortem, and an explicit human approval gate. Use for large capital commitments, irreversible choices, regulated areas, or decisions affecting many people.

Ask at most one clarification only when the missing fact would materially change council membership or the decision. Otherwise state assumptions and proceed.

## Run the council

1. Normalize the brief:
   - decision to make;
   - desired outcome and time horizon;
   - customer and market;
   - constraints and available resources;
   - known evidence;
   - reversible versus irreversible elements.
2. Select only relevant panelists. Include one customer/product lens, one economics/execution lens, and one skeptic for standard mode. The chair and evidence auditor are functions, not votes.
3. Use real subagents when the runtime provides them:
   - give each first-pass panelist only the normalized brief and its role card;
   - use isolated or minimally forked context;
   - run independent panelists in parallel when safe;
   - respect runtime concurrency limits and use waves rather than dropping roles;
   - save only structured memos, not hidden reasoning.
4. If subagents are unavailable, perform clearly separated passes and disclose that this was a simulated panel rather than independent agents.
5. Collect each first-pass memo in the schema defined by the protocol.
6. Cross-examine the strongest conflicting recommendations. Ask reviewers to attack assumptions and evidence, not personalities.
7. Verify only decision-critical disputed claims. Mark anything unverifiable as an assumption.
8. Have the chair synthesize the decision memo. Do not average incompatible recommendations; resolve them through objectives, evidence, reversibility, expected value, and downside.
9. End with the next smallest useful test and an approval boundary.

## Use other installed skills

Discover and apply relevant installed skills when they materially improve a panelist's work—for example, a Buffett or finance skill for capital allocation, spreadsheet skills for unit economics, or browsing tools for current competitors. Keep their outputs subordinate to this council's evidence and dissent rules.

## Quality bar

Reject and redo a council run if it has any of these defects:

- all panelists give substantially the same generic advice;
- recommendations lack explicit assumptions or disconfirming evidence;
- named-person theatrics replace analysis;
- current factual claims lack verification;
- the final answer hides disagreement;
- action items lack an owner, metric, date or duration, and stop condition.
