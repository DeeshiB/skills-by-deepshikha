---
name: evidence-first-narrative
description: >
  A content structuring framework for communicating dense research findings through interactive dashboards and visual narratives.
  TRIGGER when: writing, reviewing, or enriching sections of a research dashboard/blog that contain charts, graphs, tables, or statistical claims.
  TRIGGER when: user asks to "enrich", "add depth", "add context", or "explain the graph".
  DO NOT TRIGGER for: pure visual/CSS design, layout changes, or non-research content.
argument-hint: "[section or chapter to enrich]"
---

# Evidence-First Narrative Framework

A five-layer content structure for communicating research findings. The principle: **no graph appears without the reader knowing who produced it, what it measures, and what it means.** The visualisation corroborates the narrative; the narrative does not merely caption the visualisation.

## The Five Layers

Every section that presents quantitative evidence or research findings MUST follow this layered structure:

### Layer 1: Study Context

Establish provenance before showing any data. The reader should know:

- **Which paper or study** produced this data (full citation with authors, venue, year)
- **Which models were tested** (list them: e.g., "GPT-4o, Gemini-1.5-Pro, Llama-3.1-70B, Airavata")
- **What methodology** was used (benchmark design, sample size, evaluation approach)
- **What was the scope** (how many languages, how many data points, what time period)

**Example:**
> "MILU (Verma et al., 2024) is an India-centric knowledge benchmark sourced from 1,500+ Indian competitive exams: 79K questions across 11 Indic languages, 41 subjects, and 8 domains. Unlike translated benchmarks, 75% of questions remain in their original source language. The study evaluated 42+ models..."

**Anti-pattern — never do this:**
> [Heading] → [Chart] → [Next heading]

A chart without study context is an unsourced claim.

### Layer 2: The Visualisation

The chart, table, stat card grid, or flow diagram that presents the data. This layer is visual and should:

- Include a descriptive title with citation
- Use consistent colour coding from the dashboard's design system
- Show the data as reported in the source paper — do not round, interpolate, or editoralise numbers
- Include units, direction indicators (higher/lower = better), and comparison baselines where relevant

### Layer 3: Metric Grounding

Immediately after the visualisation, define the evaluation metric in plain language:

- **What the metric is** (full name, abbreviation)
- **How to interpret it** (higher is better / lower is better)
- **Range** (0–100, 0–1, -1 to 1, etc.)
- **Why this metric was chosen** for this task (one sentence)
- **Any nuances** the reader should know (e.g., "ChrF does not penalise morphological variation — important for agglutinative Indic languages")

**Format:** Use a small, muted-style paragraph below the chart:
```html
<p style="font-family:var(--font-ui);font-size:12px;color:var(--ink-muted);line-height:1.6;margin-top:12px">
  <strong>Metric definition:</strong> [definition here]. <cite>Source</cite>
</p>
```

**Anti-pattern — never do this:**
> "F1 score: 83.7%" with no explanation of what F1 is.

Assume the reader is a smart non-expert. They should not need to look up what the metric means.

### Layer 4: Analytical Reading

The interpretive layer. This is where the content earns its depth. After the reader has seen the data and understands the metric, explain:

- **What the data reveals** — the key finding, stated precisely
- **Why it matters** — the implication for the field, for users, for policy
- **How it connects** — link to findings in other sections or other studies that corroborate or complicate the finding
- **What the pattern is** — if multiple data points tell a story, narrate the story

**Tone:** Analytical, measured, academic. Avoid:
- Sensationalist language ("catastrophic", "dramatically worse", "shocking")
- Casual language ("quirk", "fun fact", "interestingly")
- Hedged vagueness ("somewhat", "arguably", "in some cases")

**Prefer:**
- "Measurable performance gap" over "dramatically worse"
- "Significant decline" over "catastrophic drop"
- "This observation is consistent across all 13 models tested" over "this always happens"

### Layer 5: Tension or Implication

The intellectual honesty layer. Every finding has limits, counter-evidence, or unresolved questions. This layer surfaces them:

- **Limitations of the study** — sample size, scope, benchmark contamination
- **Counter-evidence** — findings from other studies that complicate the narrative
- **Unresolved questions** — what we still don't know, and why it matters
- **Practical consequences** — what this means for builders, users, or policymakers

**Format:** Use callout boxes with typed labels:
- `Tension Point` — when two findings or goals are in genuine conflict
- `Scope Note` — when the finding is narrower than it might appear
- `Key Finding` — when the evidence is strong and the implication is clear
- `Structural Gap` — when the absence of something (data, benchmarks, infrastructure) is itself the finding

## Application Rules

1. **Every chart, table, or stat grid** must be preceded by Layer 1 (Study Context) and followed by Layer 3 (Metric Grounding).

2. **Every section** must have at least Layer 4 (Analytical Reading). A section with only a chart and a heading is incomplete.

3. **Layer 5 is required** for any section that makes a comparative claim (Model A > Model B), a causal claim (X causes Y), or a generalisation (this pattern holds across...).

4. **Citations are mandatory** throughout all five layers. Use inline `<cite>` tags that reference the source paper. Every claim must be traceable to a specific study.

5. **Cross-references between sections** strengthen the narrative. If a finding in Chapter 6 corroborates a pattern introduced in Chapter 3, say so explicitly.

6. **Metric definitions accumulate.** Once a metric is defined (e.g., F1 in the Romanisation section), later sections can reference the earlier definition rather than repeating it: "F1 score (see definition in Romanisation section above)."

## Checklist

Before considering a section complete, verify:

- [ ] Study context paragraph identifies paper, authors, year, models tested, scope
- [ ] Visualisation has a descriptive title with citation
- [ ] Metric definition appears immediately after the visualisation
- [ ] Analytical paragraph explains what the data reveals and why it matters
- [ ] At least one tension point, scope note, or limitation is acknowledged
- [ ] All claims have inline citations
- [ ] Language is analytical and measured (no sensationalism, no casualness)
- [ ] Connection to at least one other section is made explicit
