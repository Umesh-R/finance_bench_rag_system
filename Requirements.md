# Phase 0 – Requirements

**Scope:** An assistant that answers analyst questions using only the filings in the corpus (10-K, 10-Q, 8-K, earnings releases).

## Head of Research — trust
- **R1. Cited numbers.** Every number in an answer is followed by a citation (document name + page number), and the cited page contains that number (allowing for formatting, e.g. `1,577` vs `$1.577 billion`).
- **R2. Quoted evidence.** Every answer shows the source text (quoted line or table row) it relied on, without the analyst having to ask, so a claim can be checked in ≤10 seconds.
- **R3. Correct filing.** TODO: the "right number, wrong filing" requirement (what → against what → pass/fail).
- **R4. Non-numeric claims supported.** TODO: requirement for claims that aren't numbers (which metric in the assignment's table checks these?).
- **R5. Abstention.** If the corpus does not contain the information needed, the answer says "data not available" instead of an answer. TODO: how will you test both halves: refusing when it should, and *not* refusing when it shouldn't?

## Senior Analyst — usefulness
- **R6. Traceable calculations.** When an answer requires a calculation, it shows the formula, each input value with its own citation (per R1), and the result.
- **R7. Terse queries.** TODO: you've described the input (≤5 words). What must be true of the *output* compared with full-length questions?
- **R8. Period-correct document.** TODO: merge with R3 or keep separate? (Both are about "the right filing"; decide whether they are one requirement.)

## IT Lead — operations
- **R9. Cost per query.** Mean cost per query ≤ $TODO. Ceiling: $14 (analyst at $85k/yr ≈ $41/hr × 20 min per manual lookup). TODO: pick a realistic target well below the ceiling, from your token estimate.
- **R10. Incremental indexing.** Adding a new filing does not require re-processing existing filings. TODO: state the property that makes indexing cost scale (with what?).
- **R11. Latency.** TODO: "every query ≤ 10 s" vs the statistic the assignment uses (which one, and why?).

## Conflicts and trade-offs
1. **No guessing vs terse queries.** The Head of Research forbids guessing; the Senior Analyst types 2–5 word queries that force the system to interpret intent (company, period, metric).
   - Trade-off: TODO (the three things the system could do with "3M capex 2018", and which fits the 10 s budget).
2. **Accuracy vs speed and cost.** Verifying answers (more retrieval, checking, careful reasoning) costs time and money; the IT Lead caps response at 10 s on a sensible budget.
   - Trade-off: TODO (which one wins when they collide? Quote the phrase from the brief that ranks them).
