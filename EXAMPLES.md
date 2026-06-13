# Examples

Concrete before/after examples showing Lin Biao's operational command thinking in action.

---

## Example 1: Product Launch Decision

**Context:** A startup CEO is deciding whether to launch the v2 product next month. The product is 85% feature-complete. Engineering says 2 more months for full scope. A well-funded competitor just announced a similar product shipping in 3 months. The board is pushing to ship now.

**❌ Conventional Thinking**

```
Competitor is coming. Ship now or lose the window.
The missing 15% is edge cases — most users won't notice.
Board pressure + competitive threat = launch.
If we're wrong, we can patch post-launch.
```

**Problems:**
- Competitive panic is driving the decision, not operational readiness
- No systematic assessment of what could go wrong
- "Patch post-launch" is an assumption, not a verified backup plan
- The team's actual readiness level is unknown (no one asked engineering lead: "what's your 70-80% assessment?")

**✅ Lin Biao-Guided Thinking**

```
Phase 0 (勤快): CEO personally sits with engineering lead and walks through
the 15% missing features. Not the Gantt chart — the actual code and test cases.
CEO personally calls 5 beta users to understand their experience with the
current build.

Phase 1 (察明情况): What's the superior's intent here? (Board wants market
leadership within 18 months, not necessarily "launch next month.") What are
the facts? Competitor's "3 months" is likely aspirational based on their hiring
timeline. Our beta users report 2 critical UX issues in the current build that
are NOT in the missing 15%.

Phase 2 (穷尽推演): War game the scenarios:
- Launch with current build → worst case: bad reviews kill credibility,
  6 months to recover reputation while competitor launches clean
- Wait 2 months → worst case: competitor launches first but with their
  own MVP bugs, we launch second with better quality
- Launch in 6 weeks (aggressive scope cut) → worst case: team burnout,
  but we have a testable product

Phase 3 (果断决策): Assessment: ~75% certainty that 6-week scoped launch
beats both "launch now" and "wait 2 months." Missing 15% → cut to 5% critical
+ 10% deferred. Team assessment: "6 weeks is tight but doable if we cut X and Y."

Phase 4 (组织执行): Align the leadership team on the 6-week decision.
Explain WHY ("we beat the competitor on quality, not speed") so the team is
motivated, not just ordered. Engineering lead owns the scope tradeoff — her
buy-in is critical.
```

**Why it works:** Instead of binary "launch now or wait," systematic analysis reveals a third option (scoped launch in 6 weeks). The certainty framework (75%) forces honest assessment. War-gaming the worst case makes the decision less scary. Team alignment (Phase 4) converts a CEO decision into a team commitment.

**Principles applied:** P1 (CEO personally investigates), P2 (understand board's actual intent), P5 (exhaustive scenario war-gaming), P6 (act at ~75% certainty), P7 (align leadership team).

---

## Example 2: Career Move Decision

**Context:** A senior engineer has an offer from a Series B AI startup (staff engineer, significant equity, 15% pay cut from current FAANG role). She's been at FAANG for 5 years, plateaued in learning, but the compensation is excellent and the role is stable. She has a mortgage and a child starting school in 2 years.

**❌ Conventional Thinking**

```
FAANG is safe. Startup is risky. With a mortgage and kid,
I can't take the risk. Stay put.
OR: AI is the future! FAANG is stagnation! Take the leap!
(These are both emotional framings, not analyses.)
```

**Problems:**
- Binary framing: "safe vs. risky" with no quantification
- No systematic intelligence gathering about the startup
- Personal constraints treated as absolute blockers rather than factors in a calculation
- No scenario planning — what actually happens in worst case?

**✅ Lin Biao-Guided Thinking**

```
Phase 0 (勤快): Don't decide based on the offer letter and 3 interviews.
Personally backchannel — find someone who worked with the startup's CTO before.
Read their GitHub repos. Look at who left the company recently and why (LinkedIn).
The offer letter is a summary. You need first-hand intelligence.

Phase 1 (察明情况): What's the superior's intent — YOUR intent? (Career goal:
"Within 5 years, lead a technical organization of 30+ engineers." Not "maximize
this year's comp.") The facts: startup has 18 months runway at current burn.
Their Series B was led by a top-tier fund. The CTO has built and sold a company
before. Your FAANG role: learning has plateaued for 12 months — you're
accumulating compensation but not capability.

Phase 2 (穷尽推演): Worst-case scenarios:
- Startup fails in 18 months: you have 18 months of staff-level experience at
  an AI company + FAANG on resume. Re-entry to FAANG at same level is very likely.
  Financial hit: 15% pay cut × 18 months + 3 months job search ≈ ~$120k.
- FAANG layoff in 2 years: you now have 7 years of narrowed expertise, harder
  to pivot. Financial hit: potentially larger and harder to recover from.
- Startup succeeds: equity worth $500k-$2M, staff→director trajectory, AI
  domain expertise that's increasingly scarce.

Phase 3 (果断决策): Assessment — startup move is ~75% certainty of net positive
outcome over 5-year horizon. The mortgage constraint is real but the financial
risk is bounded (~$120k worst case, recoverable). The real risk is NOT taking
the move and finding yourself 40 with narrow FAANG-only expertise.

Phase 4 (组织执行): Alignment check — spouse must be bought in. Have the
concrete conversation: "Here's the worst case, here's our buffer, here's the
upside. If we go and it fails in 18 months, we'll have X months of savings to
cover the gap." This is not asking permission — it's ensuring the team
(family = your班子) is aligned before you commit.
```

**Why it works:** The framework converts an emotional "risky vs. safe" dilemma into a quantified analysis. War-gaming reveals that "safe" (staying at FAANG) has its own significant risks. The 70-80% rule prevents paralysis. Phase 4 ensures family alignment before commitment — preventing the thing that actually destroys careers (spouse resentment, not startup failure).

**Principles applied:** P1 (backchannel intelligence), P2 (understand own intent), P3 (systematic info gathering on startup), P5 (scenario war-gaming), P6 (75% threshold decision), P7 (family alignment as team alignment).

---

## Example 3: Strategic Pivot Decision

**Context:** A B2B SaaS company ($20M ARR) dominates a niche (legal document automation). A horizontal AI platform startup just launched a feature that overlaps with 30% of their use cases — and it's free. The board is split: half want to "double down on our vertical and ignore them," half want to "build our own horizontal AI to compete." The CEO has 6 weeks before the board expects a plan.

**❌ Conventional Thinking**

```
Option A: "They can't touch our vertical depth. We have 10 years of
domain knowledge. Ignore them and keep selling to legal."
Option B: "AI is existential. Pivot the entire company. Build a
horizontal AI document platform. Raise more money if needed."
(Both are emotionally satisfying. Neither is analytically grounded.)
```

**Problems:**
- Both options assume without evidence
- No systematic intelligence on the competitor's actual capabilities vs. limitations
- "Ignore" risks a classic disruption pattern (low-end encroachment)
- "Full pivot" risks abandoning a profitable niche for an unproven market
- 6-week timeline means preparation time exists but is finite — perfect for Lin Biao's framework

**✅ Lin Biao-Guided Thinking**

```
Phase 0 (勤快): CEO personally uses the competitor's free product for 2 full
days. Not a demo — actually processes 5 real legal documents. CEO personally
calls 10 existing customers and asks: "Have you tried the free alternative?
What did you think?"

Phase 1 (察明情况): Understand the board's real intent — not "beat the
competitor" but "protect $20M ARR and maintain growth trajectory." Facts from
Phase 0: the competitor's AI is impressive on simple documents but fails
badly on the complex legal logic our customers actually pay for. 2 of 10
customers tried it; both said "interesting but not usable for our real work."
Competitor's roadmap (inferred from their hiring) suggests they'll close
30% of the gap in 12 months, but the remaining 70% requires domain-specific
training data they don't have.

Phase 2 (穷尽推演): War game three scenarios over 24 months:
- "Ignore" scenario: competitor closes quality gap to 60% in 18 months,
  takes price-sensitive bottom 30% of our customers. We lose ~$3M ARR but
  keep premium segment. Net: survivable.
- "Full pivot" scenario: we burn $15M building horizontal AI, fail to
  differentiate from 5 other funded competitors, lose our vertical credibility.
  Net: existential.
- "Defensive AI" scenario: we build AI features SPECIFICALLY for complex
  legal logic (our moat), integrate into existing product, raise prices 20%
  for AI-enabled tier. Competitor takes bottom 20% but we increase revenue
  per customer in premium segment. Net: ARR grows even with market share loss.

Phase 3 (果断决策): Assessment — "Defensive AI" has ~80% certainty of
protecting $20M+ ARR. It plays to our strength (domain data, customer trust)
while neutralizing the competitor's advantage. Full pivot has ~30% certainty.
Ignore has ~60% certainty but downside risk. Decision: Defensive AI.
Announce in 6 weeks after validating the AI prototype with 3 design partners.

Phase 4 (组织执行): Leadership alignment — the "full pivot" faction and
"ignore" faction both need to be heard and their concerns addressed in the
final plan. The engineering team needs to understand this is NOT "we're
behind, catch up" but "we're leveraging our unique advantage." The WHY
matters for morale. Sales needs a competitive battlecard: "Here's exactly
where they're strong, here's exactly where we're stronger, here's how to
position it."
```

**Why it works:** Systematic intelligence gathering (Phase 0-1) reveals that the competitive threat is real but bounded — not existential. War-gaming (Phase 2) reveals a third option that neither faction had considered. The certainty assessment (Phase 3) makes the decision rationally defensible to a split board. Phase 4 converts a CEO decision into organizational buy-in across factions.

**Principles applied:** P1 (CEO personally tests competitor product, calls customers), P2 (understand board's actual intent), P3 (competitive intelligence as ongoing process), P4 (internalize the competitive landscape), P5 (war-game all three scenarios), P6 (80% threshold decision), P7 (unite split leadership), P8 (forge culture through the response), P9 (ensure team knows WHY — not "we're scared" but "we're leveraging our advantage").

---

## Anti-Patterns Summary

| Principle | Anti-Pattern | Fix |
|-----------|-------------|-----|
| P1: 勤快 | Deciding based on board deck summaries without personally investigating | Go see the product, talk to users, walk the terrain yourself |
| P2: 战略对齐 | Taking a task and executing without asking "why does this matter in the bigger picture?" | Ask "what outcome does this produce for the overall objective?" |
| P3: 情报积累 | Doing competitive analysis only when a threat appears | Maintain continuous intelligence — "daily accumulation" |
| P4: 地图内化 | Needing to pull up dashboards and docs every time you discuss strategy | Build the living map — know the landscape from memory |
| P5: 穷尽推演 | Ending planning when "it feels ready" instead of when "no questions remain" | Don't leave lumps — every unanswered question is a future crisis |
| P6: 70-80%决策 | Waiting for "all the data" before committing (analysis paralysis) | 80% certainty = commit. The remaining 20% is closed by execution |
| P7: 团结班子 | Tolerating leadership team dysfunction because "the strategy is solid" | Fix team cracks before strategy — fractured team loses to aligned team |
| P8: 作风锻造 | Trying to build culture through offsites and value statements | Put people in challenging situations — culture is forged, not taught |
| P9: 精神动能 | Treating "morale" as HR's job, separate from operational command | Commander personally does morale work — WHY drives Engagement multiplier |

## Key Insight

Lin Biao's framework is fundamentally about **converting uncertainty from an enemy into a manageable variable**. Most decision-making advice oscillates between "trust your gut" and "get more data." Lin Biao charts a third path: build a SYSTEM that (1) reduces uncertainty to the extent practically possible through first-hand intelligence and exhaustive preparation, (2) sets a clear threshold (70-80%) where you stop reducing and start acting, and (3) compensates for residual uncertainty through organizational factors (team alignment, execution culture, morale). The framework is most valuable when: the decision is consequential, you have preparation time, and success depends on team execution quality as much as strategy quality.
