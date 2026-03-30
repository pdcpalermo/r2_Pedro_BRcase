# R2 Product Case Study — Project Instructions

## Context
Single-page HTML presentation for a Principal PM job application at R2 (revenue-based financing for ride-hailing platforms). Candidate is Brazilian; all presentation content must be in English.

**File:** `presentation.html`
**Structure:** 3 sections
1. A Problematic Partner
2. New Market Strategy (Brazil expansion)
3. Becoming Stickier

---

## Writing Guidelines

These rules exist to prevent AI writing patterns. Apply them to every edit.

### Cut these constructions entirely
- "It's worth noting that" / "It should be mentioned" / "It is important to"
- "This creates a [adjective] dynamic where"
- "Particularly important in a market where"
- "Not just X, but Y" (replace with a direct claim)
- "before committing to a vendor" / "in a market where X is high"
- Trailing sentences that summarize the paragraph you just wrote

### Avoid these words
| Banned | Replace with |
|---|---|
| significant | specific number or cut it |
| critical | say why, or cut it |
| essential | say why, or cut it |
| transformative | cut it |
| innovative | cut it |
| compounding | be specific |
| perverse | be specific |
| robust | specific |
| seamless | cut it |
| leverage (as verb) | use |
| utilize | use |
| structurally | often filler — cut or replace |

### Rules
1. **Lead with the claim.** Don't set up context before the point. Make the point, then (if needed) explain why.
2. **Cut the last sentence of most paragraphs.** AI writes summaries after the paragraph. They're almost always redundant.
3. **Active over passive.** "R2 doesn't hold one" not "one is not held by R2". "Cap the offer" not "The offer should be capped."
4. **Numbers over adjectives.** "3x lower NPL" not "significantly lower NPL." "Deploy in days" not "rapid deployment."
5. **Don't explain the implication.** If you said "the debt survives platform dormancy," don't follow with "making abandonment irrelevant as an evasion strategy." Trust the reader.
6. **Asymmetric length is fine.** Cards and bullets don't need to be the same length. Padding to match is a tell.
7. **One rhetorical escalation per section max.** "The answer is not X. The answer is Y." works once. Don't repeat the pattern.
8. **No fake urgency labels.** "Critical for financial integrity" tells the reader how to feel. Show why it matters instead.

### Voice to aim for
Senior PM who has done the research. Confident, direct, no hedging. Writes like they're presenting to a board, not explaining to a student. Uses short sentences when the point is clear, longer ones only when the complexity requires it.

---

## Technical Notes
- All content in English regardless of user messages (user communicates in Portuguese)
- Dark theme HTML — accent color `#00c896`, background `#0d0d0d`
- Existing CSS classes: `.card`, `.card-accent`, `.cards-2`, `.cards-3`, `.question-block`, `.insight`, `.badge`, `.badge-green/yellow/red/blue`
- Badge priorities: P0 = badge-green, P1 = badge-blue (per latest linter edit), P2 = badge-yellow
- Market context data uses USD at R$5/USD conversion rate
