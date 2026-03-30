# R2 Case Study — Review & Feedback

*Generated from full file read. 1,318 lines, 3 sections, 13 question blocks.*

---

## What's Working

**Section 1 has the strongest narrative arc.** The diagnostic flows cleanly: low adoption → three hypotheses → reframing toward fraud → root cause analysis → two structural solutions → prioritization. The reader arrives at the conclusion without being told what to think.

**The MCA arbitrage table is the best single piece of content.** Concrete numbers, clear logic, no hedging. The example (merchant takes $5k, stops transacting, arbitrages cost of capital) makes the structural problem visceral.

**The "reframing" insight is a strong narrative beat.** Placing it between the hypothesis section and the fraud section — and using it to pivot the reader's frame — is well executed.

**The structural cap argument is the strongest original idea.** Loan below switching cost → default irrational → NPL approaches zero. The logic chain is tight and the conclusion is non-obvious. This should be the load-bearing argument across all three sections.

**Section 2's Market Reality opening works.** Starting with "why collection doesn't work" before getting into regulatory constraints sets the right expectations. It earns the reader's attention before making claims about the market.

**Section 3's moat structure has good variety.** Profitability, data advantage, cross-platform identity, product adjacency, market fragmentation — covers multiple time horizons and different types of lock-in.

---

## Content Gaps

### Section 2 — Regulatory argument is now thin

After removing Barrier 02 (CET incompatibility), the regulatory section only covers licensing. The reader doesn't understand *why* the MCA product structure breaks — only that R2 needs a license. The Product Adaptation section shows the fix (fixed-rate installment) but the diagnosis is missing. **Consider adding one sentence inside the licensing card explaining that the product structure also needs to change, not just the legal entity.**

### Section 2 — Unit Economics and Product Adaptation aren't connected

The Unit Economics section discusses rate equivalence and market positioning, then ends. The Product Adaptation section starts fresh. There's no bridge sentence that says "this is the rate environment — here's the product that fits it." The reader has to make the connection themselves.

### Section 2 — "20%/month under the current model"

The first insight in Unit Economics still references the current model's rate. Since we've intentionally avoided specific numbers elsewhere in this section, this line is inconsistent with the direction to recalibrate for Brazil. Either commit to the number with context or remove it.

### Section 3 — No closing

The presentation ends after the moat cards. There's no synthesis or final frame. A single closing statement — what R2's value proposition looks like when all three sections are read together — would give the reader a cleaner exit.

---

## Argument Flow Issues

### The transition from Section 1 to Section 2 is abrupt

Section 1 ends with prioritization (which feature to build first in Mexico). Section 2 opens with Brazil market reality. There's no bridge — no sentence that signals why we're moving to a new market or what the thread is. A one-line transition in the Section 2 header or description would help.

### Unit Economics section sits in an odd place

**Current order:** Market Reality → Regulatory Constraints → Unit Economics → Product Adaptation → Build Roadmap

The unit economics argument (rates, market comparison, structural cap) reads like it belongs *after* Product Adaptation — as a "here's why the adapted product is financially viable" close. Before Product Adaptation, the reader doesn't yet know what the product looks like, so the rate comparisons land without context. Consider moving Unit Economics to after Product Adaptation.

### The "structural cap" argument appears in three places

It shows up in Section 1 (fraud prevention feature), Section 2 (Unit Economics — what sets repayment window), and implicitly in Section 3 (moats). This is actually correct — it's the central thread. But each instance makes the argument from scratch. A brief back-reference ("the same structural cap from Section 1 applies here") would make the architecture visible to the reader.

---

## Spacing & Visual Issues

**Fixed in this session:**

- Insight margin inconsistency: `margin-top: 8px` → `24px` (Market Reality section)
- Insight margin inconsistency: `margin-bottom: 16px` → `28px` (Defensibility section)

**Remaining issues:**

- `<br/>` tags used for internal spacing inside cards — inconsistent with the gap-based spacing used in the grid. Should be handled with CSS padding or `margin-top` on `<p>` tags.

**Fixed in this session (continued):**

- `.insight` standardized to `margin: 28px 0` in stylesheet — all inline overrides removed
- Trailing summary sentences cut from Moat 02 and Moat 03
- Market Opportunity margin-top reduced from 56px to 32px
- Typo fixed: "it is can be" → "it can be"

---

## Writing Quality Flags (per CLAUDE.md)

**Passages that still use banned constructions or weak framing:**

1. *"2 features to address the structural fraud incentive"* — question-text should either be a question or a direct claim. This reads like a section title, not a question. Rewrite as: "Which two features address the structural fraud incentive?"
2. *"How would you quantify impact? What outcomes would you measure?"* — two questions in one question-text. Pick one.
3. Section 3, Moat 03 (Expand to adjacent financial products): *"R2 can bundle these into a financial services suite that becomes the infrastructure layer for merchant financial services."* — trailing summary sentence. Cut it.
4. Section 3, Moat 02 (Cross-platform identity): *"This is the network effect argument: R2 gets better with each partner added, which means the 2nd and 3rd partner make the 1st partner's product better too."* — this explains the implication of the paragraph above it. The previous paragraph already makes the point. Cut this line.
5. Unit Economics closing paragraph still contains *"it is can be the cheapest formal credit available"* — typo from a previous edit ("it is can be"). Fix to "it can be".

---

## Priority Order for Revisions

| Priority | Item                                                                             |
| -------- | -------------------------------------------------------------------------------- |
| P0       | Fix "it is can be" typo in Unit Economics closing                                |
| P0       | Add closing statement to end of Section 3                                        |
| P1       | Reconnect regulatory diagnosis to product redesign (Barrier 02 summary sentence) |
| P1       | Bridge sentence between Section 1 → Section 2                                    |
| P1       | Consider moving Unit Economics to after Product Adaptation                       |
| P2       | Standardize `.insight` margins in stylesheet                                     |
| P2       | Cut trailing summary sentences in Moat 02 and Moat 03                            |
| P2       | Consolidate the two questions in Impact Measurement question-text                |
| P3       | Add cross-section back-references to structural cap argument                     |
| P3       | Reduce Market Opportunity margin-top from 56px to 32px                           |
