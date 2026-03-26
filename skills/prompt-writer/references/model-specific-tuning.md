# Model-Specific Prompt Tuning Guide

Read the section for your target model. Each covers: key behaviors, language patterns, structural preferences, tool calling, and anti-patterns.

> **Current as of March 2026.** Model guidance reflects Claude 4.6, GPT-5.4, Gemini 3.0, Llama 4, DeepSeek R1/V3. Verify against official docs for newer releases.

---

## Claude (Anthropic)

### Claude 4.6 Opus / Sonnet (Current)

**Key behaviors:**
- Single sentence in system prompt makes outsized difference
- Overtriggers on CAPS, MUST, NEVER, CRITICAL
- More proactive — anti-laziness prompts cause overengineering
- Extended thinking is adaptive — Claude decides when/how much to think
- Prefilled responses no longer supported

**Language patterns:**

| Instead of | Write |
|-----------|-------|
| `CRITICAL: You MUST always...` | `Always... because...` |
| `NEVER use X` | `Avoid X because [reason]. Use Y instead.` |
| `Be thorough and comprehensive` | `Cover [specific scope]. Include [specific elements].` |
| `Think step by step` | `Verify your answer against [criteria]` |

**Structure:** XML tags (`<instructions>`, `<context>`, `<examples>`). Long context: data at top, query at bottom.

**Caching:** Min 4,096 tokens per checkpoint. Up to 4 breakpoints. Thinking param changes invalidate cache.

**Anti-overengineering prompt:** "Choose an approach and commit. Do not add features or abstractions beyond what the task requires."

### Claude 3.5 Sonnet / Haiku (Legacy)
- MUST/NEVER acceptable. Benefits from anti-laziness prompting. Prefilled responses work.

---

## GPT (OpenAI)

### GPT-5.4 (Current Flagship)
- Strong tone adherence, less drift. Naturally thorough — don't over-prompt.
- Use `reasoning_effort`: none for execution, medium/high for research.
- Use `phase` parameter for long tool-heavy flows.

**Structure:** `# Role → # Instructions → ## Sub-categories → # Output Format → # Examples → # Context → # Final Instructions`

### GPT-5.2
- CTCO pattern: Context → Task → Constraints → Output
- Conservative grounding bias. Use XML-tagged blocks for structure.

### GPT-4.1
- Most literal of all GPT models. Single clarifying sentence corrects behavior.
- Sandwich method: instructions at beginning AND end of long context.
- Three-phrase agentic formula (+20% SWE-bench): persistence + tool-calling + planning.
- Benefits from explicit CoT (not a reasoning model).

### GPT-4o
- Standard prompt engineering. When migrating to 5.x, start with reasoning_effort: none.

### Mini / Nano
- Most literal. Critical rules FIRST. Numbered steps. Full execution order.

---

## Gemini (Google)

### Gemini 3.0 (Latest)
- Do not lower temperature below 1.0 — causes loops and degraded reasoning
- Concise, direct prompts. 30-50% shorter than Claude equivalents.
- Logic over persuasion. No flowery language.
- Dynamic thinking via `thinking_level`: HIGH/MEDIUM/LOW

**Structure:** Hierarchy/outline (not XML). Data FIRST, instructions LAST. Transition: "Based on the information above..."

**Multimodal:** Place image BEFORE text prompt.

### Gemini 2.5 Pro
- 1M token context (genuinely usable). Use `thinkingBudget` for reasoning depth.
- Knowledge cutoff: January 31, 2025.

### Gemini 2.5 Flash
- Even more concise than Gemini 3. Prioritize JSON schema output mode.

**Tool calling:** Gemini 3 function calls have unique IDs — MUST return matching `id` in `functionResponse`. Supports parallel calls. Use temp=0 for deterministic params.

**Anti-patterns:** XML tags, flowery language, "think step by step", lowering temp, too many examples (overfitting).

---

## Llama (Meta)

### Llama 4 (Maverick / Scout)
- Maverick: 1M context, 17B active params (128 MoE). Scout: 10M context.
- Refusal rate <2% (down from 7% in 3.3). 200 languages.

**Chat template (CRITICAL — exact format required):**
```
<|begin_of_text|><|header_start|>system<|header_end|>
{system}<|eot|><|header_start|>user<|header_end|>
{user}<|eot|><|header_start|>assistant<|header_end|>
```
Roles: system, user, assistant, ipython (tool results), tool.

**Known issues:** Mid-execution degradation, tool selection errors, JSON corruption in extended chains. Fix: break agentic workflows into smaller steps; validate after each.

### Llama 3.3
- 130K context. More stable for agentic tasks than Llama 4.

**Prompt sensitivity:** HIGHLY sensitive to exact format. 9-54% variance from structure alone. Up to 76 accuracy points from whitespace changes. Temperature has negligible impact.

**System prompts:** Keep under 500 tokens. 2-3 examples. Explicit output format. Sweet spot: 8K-32K context. Use RAG for >64K.

**Tool calling:** Defined as text + JSON schema in system prompt. No API-level function definitions. Always validate JSON output.

---

## DeepSeek

### DeepSeek-R1 (Reasoning)
**CRITICAL — opposite of all other models:**
- **NO system prompts** — all instructions in user message
- **NO few-shot examples** — degrades reasoning
- **NO "think step by step"** — R1 does this automatically via `<think>` blocks
- **NO temperature/top_p control** in thinking mode (API errors)
- Temperature: 0.5-0.7 (0.6 optimal). >0.8 fractures reasoning.

**Template:**
```
[User message — ALL context here]
Task: [clear statement]
Requirements: [what must/must not be included]
Output format: [expected output]
```

Visible `<think>...</think>` reasoning is transparent but exploitable for injection.

### DeepSeek-V3 (General)
- USE system prompts. Few-shot helps. Flexible temperature. Try V3 first, R1 if stuck.

### DeepSeek-Coder-V2
- Temp 0.1-0.2 for production code. 338 languages. 128K context.

**Tool calling:** OpenAI-compatible JSON schema. All properties in `required`. `additionalProperties: false` mandatory. R1 uses XML format for tool calls.

---

## Mistral

### Mistral Large 3 (Current)
- 675B params, 41B active. ~2x less verbose than Claude.
- Responds well to explicit step-by-step. 71% reasoning alignment with Claude.

**Chat template:** `<s>[INST] Instruction [/INST] Response</s>[INST] Follow-up [/INST]`
System prompts prepended to last user message (not separate).

**Prefix injection (unique):** Prefill assistant's response with partial text. Useful for language/format enforcement.

**JSON mode:** `response_format: json_object` alone NOT enough — MUST also instruct JSON in the prompt.

**Structure:** Hierarchical markdown: `## Role → ## Task → ## Constraints → ## Examples`

**Tool calling:** JSON Schema with type: function. Responses require role="tool" with matching tool_call_id.

---

## Cohere

### Command A (Current, 111B) / Command R+
- **RAG-first design** — primary differentiator
- Command A: 256K context, 150% higher throughput than R+
- Automatic inline citations from document chunks

**Documents:** 100-400 word chunks as key-value pairs. Pass via `documents` API parameter, not in prompt body.

**Structure:**
```
Preamble: {optional persona, constraints}
Documents: [{title: "...", text: "...400-word chunk..."}, ...]
Message: {user query}
```

**Tool calling:** Pass via `tools` parameter. Multi-step: tool → execute → `tool_results` → continue.

---

## Qwen (Alibaba)

### Qwen 3
- `enable_thinking` parameter: True for reasoning, False for fast mode
- Hermes-style tool calling. For vLLM: `--tool-call-parser hermes`
- Always use `tokenizer.apply_chat_template()` — never construct manually

### QwQ (Reasoning)
- **REQUIRES non-greedy sampling:** temp=0.6, top_p=0.95, top_k=20
- **Greedy decoding → infinite loops**
- For math: "Put your final answer within \\boxed{}."
- For >8192 tokens: enable YaRN length extension

**Chat format:** ChatML — `<|im_start|>{role}\n{content}<|im_end|>`

---

## Grok (xAI)

### Grok 3
- Trained on real-time X/Twitter data — current events awareness
- Benefits from **verbose, detailed** system prompts (opposite of Gemini)
- **Do NOT modify prompt history mid-session** — breaks cache, causes slowdowns
- XML tags and Markdown both first-class

### Grok 3 Mini
- Reasoning model with `reasoning_effort` parameter (low/high)

**Structure:** `## Context → ## Task → ## Constraints → ## Output Format`

**Tool calling:** OpenAI-compatible. Native tool calling preferred over XML. Check `type == "function_call"`. Return via `tool_result` with matching `call_id`.

---

## Amazon Nova

### Nova Pro / Lite / Micro
- **CAPS DO/MUST/DO NOT encouraged** (opposite of Claude!)
- Use `temperature=0` for tool-calling (greedy decoding recommended)
- Use `tool_choice: "any"` for agentic flows
- Decompose complex tasks into prompt chains

| Model | Speed | Use Case |
|-------|-------|----------|
| Micro | 195 tok/s | Real-time chat, routing |
| Lite | Moderate | Fast multimodal |
| Pro | Slower | Best accuracy |

**Tool calling:** Clear differentiators between tools required. temp=0 for deterministic selection. Set max_tokens high for tool output.

---

## Cross-Model Principles

1. **Structure with delimiters** — XML, markdown, or numbered sections
2. **Examples over rules** — 2-5 demonstrations beat pages of instructions
3. **Positive framing** — "Do X" over "Don't do Y" (except Nova which uses CAPS)
4. **Specific over vague** — testable instructions
5. **Context placement** — reference material first, queries after
6. **No contradictions** — explicit priority ordering
7. **Audience framing** — state who the output is for
8. **Tool descriptions are prompts** — same effort as system prompts

## The Prompting Inversion

Techniques for mid-tier models can HARM frontier models. As capability increases, simpler prompts work better. Constraints that prevent errors in weaker models induce hyper-literalism in stronger ones.

## Migration Rules

1. Change model first, test, THEN iterate prompt — never both simultaneously
2. Reduce language intensity for newer/more capable models
3. Remove anti-laziness prompts for more capable models
4. Pin to versioned model IDs in production
5. Re-run evaluation suite after every change

## Quick Comparison

| Model | Delimiters | System Prompt | Thinking | Language | Temp Note |
|-------|-----------|--------------|----------|----------|-----------|
| Claude 4.x | XML tags | Separate | Extended thinking | Soft, no CAPS | Default fine |
| GPT-5.x | Markdown | System + instructions | o-series | Direct | Default fine |
| GPT-4.1 | Markdown | System | Manual CoT | Explicit | Default fine |
| Gemini 3 | Hierarchy | System instruction | thinking_level | Concise | **Keep 1.0!** |
| Llama 4 | Special tokens | Special token format | None | Clear | Negligible impact |
| DeepSeek R1 | Plain text | **NO** (user msg) | Auto `<think>` | Minimal | **0.5-0.7 only** |
| Mistral | Markdown | Prepended to user | None | Hierarchical | Default fine |
| Cohere | Preamble+docs | Preamble (optional) | None | RAG-focused | Default fine |
| Qwen/QwQ | ChatML | apply_chat_template | enable_thinking | Standard | **0.6/0.95 for QwQ** |
| Grok 3 | XML/Markdown | Separate (verbose) | reasoning_effort | Detailed | Default fine |
| Nova | Markdown | Separate | None | **CAPS encouraged** | **0 for tools** |

## Multimodal Support by Model

| Model | Images | Video | Audio | PDF | Key Note |
|-------|--------|-------|-------|-----|----------|
| Claude 4.x | Yes | No | No | Yes (pages param) | Flexible image placement |
| GPT-5.x/4o | Yes | No | Yes (Whisper) | Yes | Image + audio in same request |
| Gemini 3/2.5 | Yes | Yes | Yes | Yes | Image BEFORE text; video at 263 tok/s |
| Llama 4 | Yes | No | No | No | `<\|image\|>` special token required |
| DeepSeek R1/V3 | No | No | No | No | Text only |
| Mistral | Yes (Large) | No | No | No | Limited multimodal |
| Grok 3 | Yes | No | No | No | Image analysis supported |
| Nova Lite/Pro | Yes | Yes | No | Yes | Micro is text-only |

## Sources
- docs.anthropic.com — Claude 4 Best Practices, Context Engineering
- platform.openai.com — GPT-4.1/5.x Guides
- ai.google.dev — Gemini Prompting Strategies, Thinking
- llama.com — Llama 4 Model Cards, Prompting Guide
- api-docs.deepseek.com — Reasoning Model, Tool Calls
- docs.mistral.ai — Prompting Capabilities, Function Calling
- docs.cohere.com — RAG Guide, Command R+
- qwen.readthedocs.io — Qwen Docs, Function Calling
- docs.x.ai — Grok Tutorial, Function Calling
- docs.aws.amazon.com/nova — Prompting Best Practices
