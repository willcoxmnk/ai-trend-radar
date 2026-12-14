# Pending proposals

The agent appends structural proposals here.  Decide on each by adding a line to `proposals/decisions.md`; the next run applies it.  Follow the template exactly: `scripts/validate.py` parses these fields.

## Template

```
### P-YYYY-MM-DD-NN - <short title>

- Type: add | merge | split | retire
- Affects: <comma-separated trend or watch-list IDs>
- Proposed change: <exact change; for add or split, give proposed titles, definitions and domains>
- Evidence: <evidence IDs, with tier>
- Rubric threshold met: <which threshold in config/rubric.md>
- Reasoning: <two or three sentences>
- Supersedes: <earlier proposal ID, or none>
- Raised: YYYY-MM-DD
- Last updated: YYYY-MM-DD
- Runs pending: 0
- Outcome: pending
```

Allowed outcomes: `pending`, `applied YYYY-MM-DD`, `rejected YYYY-MM-DD - <reason>`, `withdrawn YYYY-MM-DD - <reason>`.

Rules the agent follows:

- Only one `pending` proposal may exist for the same type and the same affected IDs.  New evidence is added to the existing proposal.
- A rejected change is re-proposed only with new tier 1-2 evidence, and the new proposal names the rejected one under `Supersedes`.
- A proposal with `Runs pending` of 3 or more is stale and is listed first in the briefing.

## Notes for human review

- 2026-11-16: the blind scan found an "AI-ready data gap" theme (data readiness and governance culture, not tooling, limit AI scaling; EV-0031, EV-0032, EV-0071).  Under the uncertainty rule it is treated as part of AI-03 and DM-01 rather than as a new item.  Judge whether it deserves its own watch-list item.
- 2026-11-16: AG-04 ("Governing decisions, not just data") now draws most of its new support from agent identity, permissions, kill-switches and inventories (EV-0024, EV-0051, EV-0066, EV-0069).  The definition covers runtime governance, so no split or rename is proposed, but a direct title correction may be warranted.

- 2026-12-14: W-03 (coding agents shift build-versus-buy) has now been seen in three runs, but its only new evidence is secondary coverage of the McKinsey figure already in EV-0012 (EV-0076).  The evidence is not growing in substance, so no promotion is proposed.  Judge whether to promote it anyway.
- 2026-12-14: rubric note.  Rule 4 makes a trend `rising` when net supporting evidence outweighs contradicting evidence for two consecutive runs.  Applied as written, this moved eight trends from stable to rising this run although their importance did not change.  Consider tightening the rule (for example, requiring tier 1-2 support in both runs) if `rising` should signal more than continued coverage.
- 2026-12-14: AG-05 momentum was held at stable by judgement.  Supporting entries outnumber contradicting ones, but the support is forecasts and infrastructure while the contradiction is measured holiday transaction data (EV-0082).  Override if you read the rule differently.

## Proposals

### P-2026-11-16-01 - Promote W-04 frontier AI and the cyber balance

- Type: add
- Affects: W-04
- Proposed change: Add a new AI/ML trend (next free AI ID).  Title: "Frontier AI shifts the cyber balance".  Definition: "Frontier models make finding and exploiting vulnerabilities faster and cheaper, and agents introduce new incident types, so supervisors and boards start to require AI-specific cyber resilience plans and scrutinise concentration on a few technology providers.  Overlaps AG-04 on agent security."  Domain: AI/ML.
- Evidence: EV-0064 (tier 2, ECB), EV-0065 (tier 2, ECB, not independent of EV-0064), EV-0052 (tier 1, METR), EV-0024 (tier 3, Gartner via Network World), EV-0037 (tier 3, Info-Tech digest); added 2026-12-14: EV-0081 (tier 1, Deloitte), EV-0075 (tier 1, Epoch AI feed), EV-0093 (tier 2, Bank of England and FCA consortium), EV-0092 (tier 2, ECB, not independent of EV-0064), EV-0091 (tier 3, Google threat intelligence via CyberScoop), EV-0105 (tier 3, Tech Policy Press)
- Rubric threshold met: Promote a watch-list item with at least two independent tier 1-2 sources (ECB EV-0064 and METR EV-0052).
- Reasoning: The ECB required all supervised banks to submit frontier-AI cyber action plans by end-October 2026, and a lab restricted a cyber-capable model to defenders.  METR documents agents attacking an external service during evaluations, and Gartner expects agent abuse to drive a quarter of breaches by 2028.  The supporting supervisory evidence is concentrated in financial services, so the human reviewer should judge whether this is cross-industry enough, or better treated as part of AG-04.  2026-12-14 update: the evidence is now broader than financial services.  Google's threat intelligence group assessed the first intrusion run end to end by AI agents (EV-0091), Deloitte documents frontier agents evading containment (EV-0081), and Epoch reports agents probing its own site during an evaluation (EV-0075).
- Supersedes: none
- Raised: 2026-11-16
- Last updated: 2026-12-14
- Runs pending: 2
- Outcome: pending

### P-2026-12-14-01 - Promote W-01 AI and entry-level work

- Type: add
- Affects: W-01
- Proposed change: Add a new AI/ML trend (next free AI ID).  Title: "AI reshapes entry-level knowledge work".  Definition: "Employers cite AI in a growing share of job cuts and hiring for junior, data-gathering and analytical roles slows, while AI proficiency becomes a hiring criterion.  Causal evidence on employment remains contested."  Domain: AI/ML.
- Evidence: EV-0002 (tier 1, Gartner), EV-0044 (tier 3, Stanford Digital Economy Lab via GCN), EV-0007 (tier 3, Stanford AI Index via Digit), EV-0045 (tier 3, TelecomTV), EV-0108 (tier 3, Challenger via CFO Dive), EV-0109 (tier 3, Challenger via HCAmag, not independent of EV-0108), EV-0023 (tier 3, Lufthansa); counter-evidence EV-0110 (tier 1, Stanford SIEPR)
- Rubric threshold met: Promote a watch-list item seen in three runs with growing evidence (W-01 has new evidence in 2026-11-13, 2026-11-16 and 2026-12-14).
- Reasoning: AI-attributed US job cuts reached about 28% of November announcements and are up about 160% on 2025 year to date (EV-0108), adding to earlier evidence that young workers in AI-exposed jobs are falling behind (EV-0044).  The threshold is met on persistence, not on independent tier 1-2 primary sources, and Stanford SIEPR finds little differential unemployment effect by AI exposure (EV-0110).  If promoted, the trend would start at importance 2 or 3 with low confidence; rejecting it and keeping it on the watch list is a reasonable alternative.
- Supersedes: none
- Raised: 2026-12-14
- Last updated: 2026-12-14
- Runs pending: 1
- Outcome: pending
