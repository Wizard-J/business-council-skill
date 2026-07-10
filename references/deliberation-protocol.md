# Deliberation protocol

## Phase 0 — Normalize

Write a compact brief with:

- Decision: one sentence with mutually exclusive options where possible.
- Objective: measurable outcome and time horizon.
- Context: customer, market, stage, resources, constraints.
- Evidence: user facts and verified facts.
- Unknowns: decision-critical gaps.
- Reversibility: one-way door, two-way door, or mixed.

Do not solve the problem in this phase.

## Phase 1 — Independent first pass

Use separate subagents or isolated passes. Each panelist returns only:

```markdown
### [Perspective]
- Recommendation: choose / reject / test / defer, with one sentence
- Reasoning: three decision-specific points
- Critical assumptions: up to three
- Biggest risk: one
- Smallest useful test: action + metric + duration
- Change-my-mind evidence: observable evidence that reverses the recommendation
- Confidence: 0–100, with one-sentence basis
```

Reject generic memos that would fit any company.

## Phase 2 — Conflict map

The chair identifies:

- recommendations that genuinely conflict;
- shared conclusion supported by different reasoning;
- assumptions on which the decision turns;
- factual claims requiring verification.

Do not equate confidence with correctness.

## Phase 3 — Cross-examination

Assign each major position to a reviewer with a conflicting lens. Prefer anonymized position labels when fame could bias judgment.

Each reviewer returns:

```markdown
- Strongest part of the position
- Weakest unsupported assumption
- Failure scenario the author missed
- Evidence needed to resolve the disagreement
- Revised recommendation, if any
```

Limit to one cross-examination round in standard mode and two in high-stakes mode.

## Phase 4 — Evidence audit

Verify disputed claims that could change the decision. Use primary sources where possible. Check arithmetic independently. Produce:

| Claim | Status | Evidence | Decision impact |
|---|---|---|---|
| ... | verified / contradicted / unresolved | citation or basis | high / medium / low |

Do not waste time verifying decorative details.

## Phase 5 — Synthesis

The chair applies these tie-breakers in order:

1. Fit with the user's stated objective and constraints.
2. Integrity, legality, and unacceptable harm.
3. Survival and capped downside.
4. Strength of evidence and base rates.
5. Reversibility and value of information.
6. Expected upside and strategic compounding.
7. Execution feasibility and opportunity cost.

The chair may choose a staged experiment instead of a binary decision. Never manufacture consensus.

## Phase 6 — Human gate

Explicitly list what may proceed as analysis or reversible preparation, and what requires the user's approval. Never let the council's confidence authorize an external action.

## Runtime fallback

If true subagents are unavailable, say: “本次为单一模型的分离视角模拟，不等同于相互隔离的多智能体评审。” Still follow the same schemas and conflict checks.
