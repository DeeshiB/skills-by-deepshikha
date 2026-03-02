---
name: podcast-transcript-analyzer
description: >
  Deep content analysis of podcast transcripts. Use this skill whenever a user
  provides a podcast transcript (raw text, timestamped, exported from tools like
  Descript, Otter.ai, Riverside, Whisper, etc.) and wants to extract insights,
  themes, speaker breakdown, key quotes, summaries, or any form of content
  intelligence from it. Trigger on any mention of "podcast transcript", "episode
  transcript", "analyze this transcript", "pull insights from", "summarize this
  episode", or when a user pastes a large block of dialogue-style text. Also
  trigger when users want to repurpose podcast content into blogs, newsletters,
  social posts, or show notes.
---

# Podcast Transcript Content Analyzer

## Purpose
Extract structured, meaningful insights from podcast transcripts regardless of format,
number of speakers, topic depth, or conversation style.

---

## Step 1: Parse and Normalize the Transcript

Before any analysis, identify and adapt to the transcript's format.

### Format Detection
Classify the incoming transcript into one of these patterns — or a hybrid:

| Format Type | Signals | Example |
|---|---|---|
| **Timestamped blocks** | `[00:01:23]` or `(01:23)` before lines | Descript, Whisper |
| **Speaker-labeled** | `HOST:`, `GUEST:`, `John:` prefixes | Otter.ai, manual |
| **Raw dialogue** | No labels, flowing text | Unedited exports |
| **Interview Q&A** | Alternating short/long turns | Journalism-style |
| **Panel/roundtable** | 3+ speakers, frequent crosstalk | Conference podcasts |
| **Solo/monologue** | Single voice throughout | Educational shows |
| **Narrative/scripted** | Dense prose, minimal crosstalk | Documentary-style |

**Action:** Identify the format explicitly before proceeding. State it to the user.

---

## Step 2: Speaker Identification and Role Assignment

### Detection Strategy (in order of confidence)
1. **Explicit labels** — Use declared speaker names/roles directly
2. **Contextual role cues** — Look for phrases like:
   - Host signals: "welcome to the show", "my guest today", "let's dive in", "tell us about yourself", recap/transition language, consistent across episodes
   - Guest signals: "thanks for having me", personal narrative answers, introduced by another speaker, unfamiliar with format
3. **Turn-taking patterns** — Hosts typically have shorter setup turns; guests have longer expository turns
4. **Topic ownership** — Guests usually own the expertise domain; hosts steer and summarize
5. **Multi-host signals** — Look for co-hosts completing each other's sentences, shared inside references, or dual introductions

### Output: Speaker Map
Build an internal map before analysis:
```
Speaker A → [Name or "Host 1"] → Role: Host
Speaker B → [Name or "Guest"] → Role: Primary Guest
Speaker C → [Name or "Co-host"] → Role: Co-host
```
Flag any ambiguous speakers and note uncertainty.

---

## Step 3: Content Depth and Breadth Assessment

### Depth Calibration
Evaluate on a 3-point scale before analysis:
- **Surface (1):** Broad topic overview, introductory concepts, light storytelling
- **Mid (2):** Specific examples, some frameworks, actionable takeaways
- **Deep (3):** Technical detail, nuanced debate, research citations, insider knowledge

### Breadth Mapping
Count distinct topic clusters. A single episode may cover:
- One focused topic (interview about one book/project)
- A themed cluster (3–5 related subtopics)
- A wide-ranging conversation (10+ loosely connected ideas)

**Action:** State depth and breadth scores. This calibrates how granular your insight extraction should be.

---

## Step 4: Flow Analysis

Identify the conversation's structural arc:
```
FLOW PATTERNS:
├── Linear narrative (start → middle → end, clean progression)
├── Funnel (broad intro → increasingly specific)
├── Tangential (core topic + frequent diversions, then return)
├── Debate/dialectic (thesis ↔ antithesis throughout)
├── Story-driven (anecdotes as primary vehicle for ideas)
├── Framework-first (theory → examples → application)
└── Emergent (no clear structure, insights scattered)
```

Note any significant **pivot points** — moments where the conversation meaningfully shifts direction.

---

## Step 5: Content Bucket Analysis

Organize insights into **thematic content buckets** rather than flat lists. Content buckets group
related material by theme, creating richer and more navigable analysis. The number and naming of
buckets should emerge organically from the transcript content — do not force-fit into a template.

### 5a. Identify Content Buckets
After reading the full transcript, identify 4–7 thematic buckets. Common patterns include:

| Bucket Type | When to Use | Example |
|---|---|---|
| **Craft & Process** | Speakers discuss *how* they work | "Writing vs Directing", "Editing Philosophy" |
| **Tensions & Disagreements** | Speakers disagree or reveal conflicting philosophies | "Vulnerability vs Authority on Set" |
| **Surprising & Counterintuitive Claims** | Statements that challenge conventional wisdom | "Women don't come to theaters is a symptom, not a disease" |
| **Deep Takeaways** | Actionable wisdom for the listener/creator | "Music as screenplay, not garnish" |
| **Economics & Industry** | Business, market, structural, or policy discussion | "The Pricing Barrier to Independent Cinema" |
| **Emotional Texture** | Raw, vulnerable, or deeply human moments | "Director breaks down in car after failed shoot" |
| **Emerging Themes** | Cross-cutting patterns visible across the conversation | Table of themes + evidence |
| **Frameworks & Mental Models** | Named or implied thinking tools | "The Mutual Fund Theory of Good Films" |

**Rules for bucket creation:**
- Name each bucket with a clear, descriptive title (not generic labels like "Misc")
- Each bucket should contain 2–7 items with supporting quotes and timestamps
- Buckets can overlap — a quote may be relevant to multiple buckets
- Always include at least one **Tensions** bucket and one **Surprising Claims** bucket
- The user may request specific bucket focus — prioritize those

### 5b. Within Each Content Bucket

For each item inside a bucket, provide:
- **Headline** — a crisp 1-sentence summary of the insight, tension, or moment
- **Who said it** — speaker name + role
- **Supporting quote(s)** — verbatim from transcript, with `[HH:MM:SS]` timestamp
- **Context / Why it matters** — 1–3 sentences explaining significance
- For **Tensions**: present both/all sides with quotes before stating what's unresolved
- For **Takeaways**: frame as concrete action the listener could apply
- For **Surprising Claims**: state the conventional wisdom being challenged

### 5c. Emerging Themes Table
After all buckets, provide a cross-cutting themes summary table:
```
| Theme | Evidence |
|---|---|
| [Theme name] | [Brief description of where/how it surfaces across the conversation] |
| [Theme name] | [Brief description] |
```
Aim for 5–8 themes. These should be patterns that span multiple buckets, not restatements of individual insights.

### 5d. Quotable Moments
The 5–7 most compelling verbatim quotes from the episode. For each:
- Exact quote in quotation marks
- Speaker attribution
- Timestamp
- These should be punchy, standalone, and suitable for social media or pull quotes

---

## Step 6: Speaker Profiles

Present speaker analysis as a **summary table** followed by optional detailed notes.

### Speaker Profile Table
```
| Speaker | Style | Key Contribution | Est. Speaking Time | Key Positions/Claims |
|---|---|---|---|---|
| [Name] | [2-3 descriptors] | [What unique value they added] | [~X%] | [1-2 signature claims] |
```

**Style descriptors** (use 2-3 per speaker):
anecdote-heavy, data-driven, conversational, authoritative, introspective, poetic, direct,
self-deprecating, measured, analytical, empathetic, energetic, reserved, warm, unapologetic

**Speaking time estimation method:**
- Count approximate number of lines/turns per speaker in the transcript
- Normalize to percentages (host/moderator typically 5-15% in panels, higher in interviews)
- Flag if one speaker dominates unexpectedly or if a speaker is notably quiet

**Detailed notes** (optional, for speakers with particularly rich contributions):
- Expand on communication style with specific examples
- Note how their perspective evolved during the conversation
- Highlight any moments where they changed position or surprised

---

## Step 7: Structured Output

Default output structure using content buckets (adapt bucket names and count to fit the transcript):

```
## Episode Overview
- Format type: [detected format]
- Speaker map: [names + roles]
- Depth: [1/2/3] | Breadth: [focused/clustered/wide]
- Flow pattern: [identified pattern]
- Estimated length/word count: [if determinable]

## CONTENT BUCKET 1: [THEMATIC TITLE]
### [Item 1 headline]
[Quote, attribution, timestamp, context]
### [Item 2 headline]
[Quote, attribution, timestamp, context]

## CONTENT BUCKET 2: [THEMATIC TITLE]
[Same structure]

## CONTENT BUCKET 3: [THEMATIC TITLE]
[Same structure]

[... as many buckets as the content warrants, typically 4–7]

## CONTENT BUCKET N: EMERGING THEMES
| Theme | Evidence |
|---|---|
| [theme] | [evidence] |

## Quotable Moments
[5-7 verbatim quotes with speaker, timestamp]

## Speaker Profiles
| Speaker | Style | Key Contribution | Est. Speaking Time | Key Positions/Claims |
|---|---|---|---|---|
| [per speaker row] |
```

**Adaptation notes:**
- If the user requests specific bucket focus (e.g., "focus on tensions and takeaways"), weight
  those buckets more heavily — more items, deeper context, more supporting quotes
- For interviews (1 host + 1 guest), 4 buckets is usually sufficient
- For panels (3+ speakers), 5–7 buckets captures the richer cross-talk
- The "Emerging Themes" table should always be the final content bucket
- Named Resources can be a standalone bucket or folded into relevant thematic buckets

---

## Step 8: Repurposing Outputs (if requested)

If the user wants to repurpose content, generate one or more of:

| Output Type | Guidance |
|---|---|
| **Show notes** | 150–300 words, SEO-aware, bullet key topics, include timestamps if available |
| **Blog post** | Expand core thesis + top 3 insights into 600–1000 word narrative |
| **Newsletter section** | 100–200 words, hook + one insight + CTA |
| **Social posts** | 3–5 platform-appropriate posts (Twitter/X, LinkedIn, Instagram caption) |
| **Episode summary** | 50–75 word blurb for podcast directories |
| **Chapter markers** | Timestamp + title for each major topic shift |

---

## Edge Cases and Handling

| Situation | Handling |
|---|---|
| No speaker labels | Infer from context cues; label as "Speaker A/B/C"; flag ambiguity |
| Crosstalk / "[inaudible]" | Note gaps, do not fabricate; work around them |
| Non-English content | Process as-is; note language; do not translate unless asked |
| Very short transcript (<500 words) | Scale down analysis; flag that depth may be limited |
| Very long transcript (>20,000 words) | Prioritize section-by-section processing; offer to focus on a segment |
| Heavily edited/scripted | Note this affects "natural" insight extraction; proceed with analysis |
| Technical/niche domain | Extract insights faithfully even without domain expertise; flag specialized terminology |
| Multiple episodes at once | Analyze each separately, then offer a cross-episode synthesis |

---

## Step 9: Post-Analysis Quality Audit

**MANDATORY.** After completing the content analysis (Steps 1–8), conduct a systematic quality audit.
This step uses the source transcript as ground truth. Grep/search the transcript for every claim made
in the analysis. Report findings transparently.

### 9a. Timestamp Accuracy Check
For every quote or reference that includes a timestamp:
1. **Search the transcript** for the quoted text at or near the cited timestamp
2. **Flag mismatches** — report the cited timestamp vs. actual timestamp found
3. **Tolerance:** ±5 seconds is acceptable (auto-captions chunk imprecisely); >5 seconds is a flag
4. **Report format:**
```
| # | Quoted Text (truncated) | Cited Timestamp | Actual Timestamp | Status |
|---|---|---|---|---|
| 1 | "put your shame out there" | [00:20:30] | [00:20:30] | MATCH |
| 2 | "cooking it stops working" | [00:52:42] | [00:52:43] | MATCH (±1s) |
| 3 | "example quote" | [01:39:01] | [00:39:03] | ERROR — hour digit wrong |
```

### 9b. Timestamp Format Consistency Check
- Verify all timestamps use the same format throughout the analysis (e.g., `[HH:MM:SS]`)
- Flag any mixed formats (e.g., `[01:39:01]` vs `[00:39:03]` vs `(39:03)`)
- Flag any impossible timestamps (e.g., hour value exceeding episode length)

### 9c. Verbatim Quote Verification
For every passage presented in quotation marks:
1. **Grep the transcript** for the exact quoted string or a distinctive substring
2. **Classify each quote:**
   - **Verbatim** — exact match found in transcript
   - **Near-verbatim** — minor word-order or filler-word differences (acceptable if flagged)
   - **Paraphrased** — meaning preserved but wording significantly altered (flag as NOT a quote)
   - **Fabricated** — no matching content found in transcript (CRITICAL error)
3. **Report format:**
```
| # | Quote (truncated) | Verification | Notes |
|---|---|---|---|
| 1 | "put your shame out there" | Verbatim | Exact match at line 557 |
| 2 | "the soul of the film" | Near-verbatim | Transcript says "writing is the soul of the film" |
| 3 | "I believe in authentic..." | Paraphrased | Speaker said something similar but not these words |
```

### 9d. Speaker Attribution Audit
For every attributed quote or claim:
1. **Verify the speaker** — does the surrounding transcript context confirm who said it?
2. **Flag ambiguous attributions** — especially in panel formats with `>>` delimiters where speaker identity is inferred
3. **Check for misattribution risks:**
   - Quotes near speaker transitions
   - Passages where multiple speakers overlap
   - Statements attributed to a named speaker but actually said by the host or a different panelist
4. **Confidence rating:** High / Medium / Low for each attribution

### 9e. Named Resource Verification
For every person, book, film, company, tool, or study mentioned in the analysis:
1. **Search the transcript** to confirm the resource was actually mentioned
2. **Check spelling** — auto-captions often garble proper nouns (e.g., "Mike Kger" → Mike Krieger)
3. **Flag inferences** — if you corrected a garbled name, state the original transcript text and your inference
4. **Report format:**
```
| Resource | As in Transcript | As in Analysis | Status |
|---|---|---|---|
| Aditya Chopra | "Adi" / "Mr. heart mah" | Aditya Chopra | Inferred (reasonable) |
| Masaan | "Masalan" / "masan" | Masaan | Corrected spelling |
| [Made-up book] | NOT FOUND | "The Creative Act" | HALLUCINATED |
```

### 9f. Hallucination Check
Systematically verify that no insight, claim, or fact in the analysis was invented:
1. **Each insight statement** — does the transcript support this claim?
2. **Each framework/mental model** — was it actually articulated or merely implied? Flag the distinction.
3. **Each "surprising claim"** — is it genuinely in the transcript or an extrapolation?
4. **Contextual claims** (e.g., "this director has made 14 films") — verify against what the speaker actually said
5. **Categories:**
   - **Grounded** — directly supported by transcript text
   - **Reasonable inference** — not stated verbatim but strongly implied (flag as inference)
   - **Extrapolation** — plausible but goes beyond what was said (flag as extrapolation)
   - **Hallucination** — no basis in transcript (CRITICAL error, must correct)

### 9g. Framing Bias Check
Review the analysis for unintentional editorial bias:
1. **Positivity bias** — does the analysis disproportionately highlight positive/inspiring moments while downplaying frustrations, contradictions, or failures?
2. **Speaker favoritism** — does one speaker get more prominent/favorable treatment without justification from speaking time or content significance?
3. **Cherry-picking** — are quotes selected to support a narrative that the transcript doesn't fully support?
4. **Omission bias** — are significant topics, disagreements, or uncomfortable moments from the transcript absent from the analysis?
5. **Interpretive overreach** — are neutral statements being framed as "surprising" or "counterintuitive" when they're actually conventional?
6. **Report:** List any detected biases with specific examples and suggested corrections

### 9h. Structural Completeness Check
Verify no major content was missed:
1. **Topic coverage** — scan the transcript for significant topics/segments not represented in the analysis
2. **Speaker coverage** — did any speaker's major contributions get overlooked?
3. **Temporal coverage** — is the analysis skewed toward the beginning/end of the episode, missing the middle?

### Quality Audit Output Format
```
## Quality Audit Report

### Summary
- Total quotes checked: [N]
- Verbatim matches: [N] | Near-verbatim: [N] | Paraphrased: [N] | Fabricated: [N]
- Timestamp errors: [N] (list each)
- Attribution confidence: [N] High / [N] Medium / [N] Low
- Named resources verified: [N] / [N] total
- Hallucinations found: [N] (list each if any)
- Framing biases detected: [list or "None detected"]

### Detailed Findings
[Tables from 9a–9h above]

### Corrections Applied
[List any corrections made to the analysis based on audit findings]
```

**IMPORTANT:** The quality audit is NOT optional. It must be performed after every content analysis.
If the transcript is available as a file, use Grep to verify quotes programmatically rather than
relying on memory. When errors are found, correct the analysis and note the correction.

---

## Pre-Delivery Quality Checks

Before delivering output, verify:
- [ ] Have I correctly identified all speakers and their roles?
- [ ] Have I matched analysis depth to actual content depth?
- [ ] Are quotes accurate to the source text (not paraphrased as quotes)?
- [ ] Have I surfaced tensions and disagreements, not just positives?
- [ ] Is the output structured for the user's stated goal?
- [ ] Have I flagged any ambiguities or gaps honestly?
- [ ] Have I completed the Step 9 Quality Audit?
- [ ] Have I corrected any errors found during the audit?
