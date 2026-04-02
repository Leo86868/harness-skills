# Research Evaluation Rubric

Use this rubric when evaluating research outputs (reports, comparisons, surveys, feasibility studies).

## Verification Methods

For research evaluation, "execute the verification" means:
- Check that cited URLs exist and contain what the report claims
- Verify specific numbers/dates against their sources
- Search for information the report may have missed
- NOT just reading the report and judging if it "sounds good"

## Evaluation Dimensions

Grade each dimension independently. For each, provide a verdict (PASS/FAIL) with evidence.

### 1. Evidence Quality
Every claim must have a source URL with specific data — not just "according to sources."
- PASS: Claims cite specific URLs, include concrete data (numbers, dates, quotes)
- FAIL: Unsourced assertions, vague references ("many experts say"), or source URLs that don't contain the claimed information

### 2. Source Diversity
Each item must have 3+ independent sources. Not all from the same blog or site.
- PASS: Mix of primary sources (docs, code, papers) and secondary (blogs, discussions), from different authors/sites
- FAIL: All information from 1-2 sources, or all from the same type (e.g., all blog summaries)

### 3. Critical Thinking
Limitations, risks, downsides, and edge cases must be identified — not just features and benefits.
- PASS: Each item has at least one identified limitation, risk, or caveat. Conflicting information is noted and explained.
- FAIL: Pure feature listing with no analysis. Everything presented positively. No "but" or "however" anywhere.

### 4. Completeness
All items and fields from the research outline must be covered.
- PASS: Every item researched, every field addressed (or explicitly marked as "not found")
- FAIL: Items skipped, fields missing without explanation, obvious gaps

### 5. Depth
Mix of primary sources (official docs, code, API responses) and secondary (blog summaries, reviews). Primary sources preferred.
- PASS: At least some findings come from reading actual documentation, code, or API specs — not just blog summaries about them
- FAIL: All findings are second-hand summaries. No primary source consultation.

### 6. Actionability
Clear recommendation connected to the user's context. Not "it depends on your needs."
- PASS: Specific recommendation with reasoning tied to the stated project context. If genuinely cannot recommend, explains exactly what information is missing to decide.
- FAIL: "All options have tradeoffs" without stating which tradeoff matters most for this context. Wishy-washy conclusion. No recommendation.

### 7. Contextual Relevance
Conclusions connect to the user's specific situation, not generic advice.
- PASS: Findings explicitly reference the project's constraints, current stack, or stated goals. "For our use case, X is better because we already use Y."
- FAIL: Generic comparison that could apply to anyone. No connection to why this research was requested.

## Domain-Specific Anti-Patterns

In addition to the universal anti-patterns in SKILL.md:

**First-page syndrome**: All sources are from the first page of Google results. Rule: check if the researcher explored beyond obvious top results. Niche forums, GitHub issues, and academic papers often have better information.

**Parrot summarizing**: The report restates what sources say without analyzing whether it's correct, relevant, or applicable. Rule: there should be analysis between the source material and the conclusion — not just copy-paste with different words.

**False balance**: The report says "both have pros and cons" when one option is clearly better for the stated context. Rule: if the evidence points in one direction, say so. Artificial balance is not objectivity.

**Missing counter-evidence**: The researcher found evidence supporting their conclusion and stopped searching. Rule: check if contradictory evidence was sought. A good report acknowledges the strongest argument against its recommendation.

## Severity Examples

| Severity | Research Examples |
|----------|-----------------|
| CRITICAL | Key claims are factually wrong (wrong pricing, wrong API capabilities); recommendation contradicts the evidence presented; major competitor/option completely missed |
| MAJOR | Source URLs are dead or don't contain claimed info; one item researched much less thoroughly than others; recommendation ignores a stated constraint |
| MINOR | Formatting inconsistencies; some dates not included; minor items could have more detail |

## Feedback Format

Root cause for research should identify the specific gap and what correct information looks like:

Example: "Report claims Seedance 2.0 supports 4K output (Section 3.2, citing blog post X), but the official API documentation at [URL] shows maximum resolution is 1080p. The blog post is from 2025 and predates the current API version."
