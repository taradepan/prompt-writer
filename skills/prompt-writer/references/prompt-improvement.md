# Prompt Improvement Guide

How to diagnose, fix, and optimize existing prompts systematically.

## When to Use This Guide

- A user provides an existing prompt that isn't working well
- A prompt produces inconsistent, wrong, or off-target results
- A prompt needs to be optimized for a different model
- A prompt needs to be more efficient (fewer tokens, lower cost)

---

## Step 1: Diagnose — The 6-Dimension Defect Taxonomy

Every prompt failure maps to one of six dimensions (arXiv:2509.14404):

### 1. Specification & Intent
The prompt doesn't clearly express what you want.
- Ambiguous instructions with multiple valid interpretations
- Missing success criteria or conflicting constraints
- Underspecified goals (model guesses at implicit requirements — happens 41% of the time, fragile across updates)

**Ask:** "Could two reasonable people interpret this prompt differently?"

### 2. Input & Content
The data or context provided is wrong or insufficient.
- Missing examples or reference material
- Irrelevant context distracting the model
- No role/persona assignment when one would help

**Ask:** "Does the prompt contain everything the model needs to succeed?"

### 3. Structure & Formatting
How the prompt is laid out causes issues.
- No output format specification
- Critical info buried in the middle (lost-in-the-middle effect)
- Missing delimiters between sections

**Ask:** "Is the prompt easy to parse? Are sections clearly separated?"

### 4. Context & Memory
Prior context is mishandled.
- Lost context in long conversations
- Stale information contaminating responses
- Conflicting instructions from different sources

**Ask:** "Is the model working with the right context?"

### 5. Performance & Efficiency
The prompt works but wastes resources.
- Unnecessarily verbose instructions
- Redundant sections, too many examples
- CoT requested when not needed

**Ask:** "Could this achieve the same result with fewer tokens?"

### 6. Maintainability
The prompt is hard to iterate on.
- No version tracking, magic strings
- Untestable instructions ("be good")
- No separation between stable and dynamic parts

**Ask:** "Could someone else understand and modify this prompt?"

---

## Step 2: Quick Fix Checklist

High-impact fixes from "Principled Instructions" research (up to 57% improvement):

- [ ] Remove politeness markers ("please", "if you don't mind")
- [ ] Add structural delimiters (XML tags, markdown headers)
- [ ] Specify the audience ("explain to a senior developer")
- [ ] Specify exact output format (JSON schema, bullet count, length)
- [ ] Reframe negatives as positives ("write in plain language" not "don't use jargon")
- [ ] Add 2-3 few-shot examples if none exist
- [ ] Move critical constraints to beginning or end (not the middle)
- [ ] Add "think step by step" ONLY for non-reasoning models on complex tasks
- [ ] Remove "think step by step" from reasoning models
- [ ] Check for contradictions — resolve with explicit priority

---

## Step 3: Common Failure Patterns

### The Vague Prompt
**Symptoms:** Generic outputs, off-topic responses, different result every time
**Before:** "Write a marketing email"
**After:** "Write a 150-word marketing email for B2B SaaS buyers. Emphasize ROI. Include subject line. Tone: professional but approachable. End with single CTA."

### The Overloaded Prompt
**Symptoms:** Shallow outputs, model addresses some requirements and ignores others
**Fix:** Decompose into 2-3 sequential prompts. One goal per prompt.

### The Role/Task Mismatch
**Symptoms:** Tone conflicts with output
**Fix:** Make role and task consistent, or remove the role.

### The Format Hallucination
**Symptoms:** Model invents a format you didn't specify
**Fix:** Provide explicit format with complete example. For JSON, show exact schema.

### The Context Contamination
**Symptoms:** Earlier conversation bleeds into later responses
**Fix:** Use delimiters. Add: "Focus only on the following, regardless of prior context."

### The Instruction Overload
**Symptoms:** Model follows some rules, ignores others
**Fix:** Prioritize rules. Remove non-essentials. If the model can only follow 5 rules, which 5 matter most?

### The Underspecification Trap
**Symptoms:** Model makes assumptions that happen to be wrong
**Fix:** List implicit assumptions. Make critical ones explicit. (Research: 2x regression risk from underspecified prompts)

---

## Step 4: Rewriting Patterns

### Pattern 1 — Add Specificity
"Make it better" → "Reduce to 200 words. Use active voice. Include 3 data points."

### Pattern 2 — Add Role + Audience
"Summarize this" → "You are a senior analyst. Summarize for an executive with no technical background, in 3 bullet points covering key decisions and risks."
Note: "You are a [role]" outperforms "Imagine you are a [role]"

### Pattern 3 — Add Output Schema
"Return JSON" → `Return: {"field1": string, "field2": number}. No other keys. No explanation.`

### Pattern 4 — Positive Reframing
"Don't use jargon" → "Use plain language accessible to a non-technical reader."

### Pattern 5 — Failure Immunization
After observing the most common failure, pre-empt it:
"Important: Do not infer missing information. Output 'NOT FOUND' rather than guessing."

### Pattern 6 — Contrastive Examples
Show wrong AND right approaches. Research: GSM8K 35.9% → 88.8% with GPT-4.
"Here is an INCORRECT approach: [wrong]. This fails because [reason]. Here is the CORRECT approach: [right]."

### Pattern 7 — Scope Bounding
"Focus only on [X]. Do not address [Y] or [Z], even if they seem relevant."

### Pattern 8 — Decompose
If the prompt asks for 3+ different things, split into sequential sub-prompts. Cost is latency; benefit is reliability.

---

## Step 5: Meta-Prompting

Using an LLM to improve its own prompts. Takes 5 minutes, often gets 30-50% of the way to optimal.

### Basic Pattern
"Here is my prompt: [prompt]. It produces these failures: [examples]. Identify the root cause and rewrite to fix them."

### OPRO Pattern (Google DeepMind — up to 50% improvement)
Maintain prompt history with scores:
"Here are previous prompts and their accuracy scores: [list]. Generate a new prompt that scores higher."

### TextGrad Pattern
After each failure: "This produced [wrong output] instead of [expected]. What specific phrases caused this? Propose minimal edits."

### When meta-prompting doesn't work
- Failure is in context, not instructions (need RAG)
- Task requires capabilities the model doesn't have
- Prompt is near-optimal and needs structural changes (decomposition)

---

## Step 6: Evaluate Improvements

### Quick Evaluation
1. Run on 10-20 test cases
2. Did the specific failures get fixed?
3. Any regressions?
4. Run 5x on same input for consistency

### LLM-as-Judge (80-90% human agreement)
```
Evaluate this response on:
1. Relevance (0-10): Does it address the user's intent?
2. Accuracy (0-10): Is information factually correct?
3. Format compliance (0-10): Does it match requested format?
First explain reasoning, then score.
```

Asking the judge to explain BEFORE scoring significantly improves reliability.

**Known biases:** position bias (prefers first answer), verbosity bias (prefers longer), self-enhancement (prefers same model family).

---

## Step 7: Domain-Specific Strategies

### Coding Prompts
Common failure: "Make it efficient" (vague). Fix: "O(n log n) time, O(n) memory. Handle empty input."
Include: language, libraries, error handling, example I/O.

### Writing/Creative Prompts
Common failure: over-constraining kills creativity. Balance structure with freedom.
Include: 1-2 reference pieces in desired style, specific anti-patterns.

### Analysis Prompts
Common failure: "Analyze this" (no framework). Fix: "Analyze using [framework]. Evaluate [criteria]. Cite sources."
Include: expert role, structured output, confidence levels.

### Data Extraction Prompts
Common failure: model invents plausible but wrong data.
Include: JSON schema, explicit null handling, edge case example.

---

## ETGPO: Error-Taxonomy-Guided Optimization

Most actionable automated technique, directly usable manually (arXiv:2602.00997):

1. Run prompt on 20+ test cases, collect ALL failures
2. Group by type: wrong format, wrong scope, missing step, wrong assumption, context ignored
3. Find top 1-2 failure categories by frequency
4. Add ONE targeted sentence to the prompt for each top category
5. Re-test. Repeat if new failure category emerges.

Achieves results competitive with automated optimization at a fraction of the cost.

---

## Summary Workflow

1. **Diagnose** (5 min) — 6-dimension checklist, identify top failure category
2. **Quick fixes** (10 min) — Principled instructions checklist
3. **Meta-prompt** (5 min) — Give LLM the prompt + failures
4. **Rewrite** (10 min) — Apply 1-2 patterns from catalog
5. **Contrastive examples** (10 min) — For reasoning tasks, add wrong+right pairs
6. **Evaluate** (ongoing) — Before/after on test cases, check regressions
7. **Decompose** (if needed) — Break into sequential sub-prompts

---

## Sources
- A Taxonomy of Prompt Defects (arXiv:2509.14404)
- Principled Instructions Are All You Need (arXiv:2312.16171)
- OPRO: LLMs as Optimizers (arXiv:2309.03409)
- TextGrad (Nature, 2024)
- ETGPO (arXiv:2602.00997)
- Prompt Underspecification (arXiv:2505.13360)
- Few-Shot Dilemma (arXiv:2509.13196)
- Contrastive Chain-of-Thought Prompting
- OpenAI Cookbook: Meta Prompting
- LLM-as-a-Judge Survey (arXiv:2411.15594)
