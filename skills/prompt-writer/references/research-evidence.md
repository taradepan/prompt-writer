# Research Evidence — Measured Improvements

## Technique Rankings by Evidence Strength

### Tier 1: Strong Evidence, High Impact

| Technique | Improvement | Source |
|-----------|------------|--------|
| Structured delimiters (XML/markdown) | 86-93% correctness | "Principled Instructions" (2024) |
| Few-shot examples (2-5) | Up to 90% accuracy | "The Prompt Report" (2024) |
| Audience framing ("explain to a senior dev") | 100% improvement | "Principled Instructions" (2024) |
| Positive framing ("do X" not "don't Y") | Measurable across all models | Anthropic + OpenAI docs |
| Query after long context | Up to 30% improvement | Anthropic docs |
| Persistence + tool-calling + planning | +20% on SWE-bench | OpenAI GPT-4.1 guide |
| Flow engineering (multi-step pipeline) | 19% → 44% on competitive programming | GPT-4 study |

### Tier 2: Moderate Evidence, Situational

| Technique | Finding | Source |
|-----------|---------|--------|
| Chain-of-Thought (non-reasoning models) | ~50% improvement on complex tasks | Wei et al. (2022) |
| Chain-of-Draft | 91% accuracy at 7.6% of CoT tokens | Zoom AI (2025) |
| Self-consistency (majority vote) | Improves complex reasoning | Wang et al. (2022) |
| Self-verification ("check your answer") | Reduces hallucinations | Anthropic + OpenAI docs |
| Explain the "why" behind rules | Better generalization | Anthropic docs |

### Tier 3: Diminishing/Mixed Returns

| Technique | Finding | Source |
|-----------|---------|--------|
| CoT on reasoning models | 35-600% more latency, marginal gains | Meincke et al. (2025) |
| Role/persona prompting | Mixed evidence, small effect sizes | Multiple studies |
| >5 few-shot examples | Diminishing returns; can hurt | "Few-Shot Dilemma" (2025) |
| ALL-CAPS/MUST/NEVER | Overtriggers on modern models | Anthropic + OpenAI docs |
| "Be thorough" prompts | Causes overengineering on GPT-5+/Claude 4.x | Both providers |

## Key Papers

### "Principled Instructions Are All You Need" (2024)
- arXiv:2312.16171
- 26 principles tested on LLaMA and GPT models
- Consistent 50% improvement in response quality
- Highest-impact: audience framing, structured formatting, delimiters

### "The Prompt Report" (2024)
- arXiv:2406.06608, 32 researchers, 1,500+ papers analyzed
- Cataloged 58 text-based prompting techniques
- Few-Shot CoT demonstrated superior consistent results
- Example selection factors: quantity, order, label distribution, quality, format, similarity

### "Chain of Draft" (2025)
- arXiv:2502.18600, Zoom AI Research
- 5-word-per-step reasoning matches CoT accuracy
- Token reduction: 67-92% depending on task
- Some tasks (commonsense) actually improve with CoD

### "The Few-Shot Dilemma" (2025)
- arXiv:2509.13196
- More examples can paradoxically degrade performance
- Gemma 7B: 77.9% → 39.9% with few-shot on some tasks
- TF-IDF-selected + stratified examples surpassed SOTA by 1%

### "Decreasing Value of Chain-of-Thought" (2025)
- arXiv:2506.07142, Wharton researchers
- Reasoning models gain marginal benefit from CoT
- Non-reasoning models: small average improvement but introduces variability
- CoT requests take 35-600% longer

### MASS Framework (2026)
- arXiv:2502.02533, published at ICLR 2026
- Multi-agent: prompts and topologies must be optimized together
- Three-stage optimization: block-level → topology → workflow-level

## Context Engineering Paradigm (2025-2026)

The industry shift from "prompt engineering" to "context engineering":

**Anthropic's framework:**
- Find the smallest set of high-signal tokens
- System prompts at the "right altitude" — not too rigid, not too vague
- Just-in-time retrieval over pre-loading
- Compaction: summarize near context limits
- Sub-agents with clean context windows returning 1,000-2,000 token summaries

**Context rot patterns:**
1. Context Poisoning — errors/hallucinations repeatedly referenced
2. Context Distraction — overly long contexts cause over-focus
3. Context Confusion — superfluous information degrades quality
4. Context Clash — new info conflicting with existing context

## Advanced Patterns

### CTCO Pattern (Output Contracts)
From OpenAI's GPT-5.4 guide — the most reliable anti-hallucination structure:
1. **C**ontext: Who is the model? Background state?
2. **T**ask: The single, atomic action required
3. **C**onstraints: Negative constraints and scope limits
4. **O**utput: Exact format specification

### Verification Loops
Pre-finalization checks every system prompt should include:
1. Correctness: satisfies every requirement?
2. Grounding: claims backed by context/tools?
3. Formatting: matches requested schema?
4. Safety: requires permission for irreversible actions?

### GPT-5.4 Phase Parameter
- `"commentary"` for intermediate updates
- `"final_answer"` for completed deliverables
- Prevents premature completion in multi-step workflows

### Adaptive Thinking (Claude 4.6)
- `thinking: {type: "adaptive"}` replaces manual budget_tokens
- Enables interleaved thinking between tool calls
- Control via `effort`: max > high > medium > low

### Think Tool
- Separate from extended thinking — a scratchpad during response generation
- +54% improvement on airline domain tasks (tau-Bench)
- Best for: policy-heavy environments, analyzing tool output

## Sources
All papers available on arXiv. Official documentation:
- docs.anthropic.com/en/docs/build-with-claude/prompt-engineering
- platform.openai.com/docs/guides/prompt-engineering
- developers.openai.com/api/docs/guides/prompt-guidance
- anthropic.com/engineering/effective-context-engineering-for-ai-agents
