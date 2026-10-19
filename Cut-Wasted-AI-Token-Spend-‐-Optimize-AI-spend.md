Token spend is not currently a bill, it is a capacity question. This page records the general practices for reducing token consumption, and what Saayam actually does against each one, so that the load testing work has a baseline to aim at.

Audited against the `ai` repository at `dev` commit `271a402`, 18 October 2026.

## Start here: the constraint is capacity, not cost

Model spend today is zero, because the Groq account is on the free tier. Token
consumption is therefore not currently a bill. It is a rate limit, and that
changes what the load testing exercise is actually measuring.

**Tokens bind before request counts do.** The free tier caps tokens per minute
and per day as well as requests, and the token caps are reached first. The
practical ceiling is low enough that it is reachable well before the user
numbers being discussed. Current measured volume is far below it:
`predict_category` recorded 278 invocations over three months, about three a
day, with zero throttles.

Two things follow for load testing at 100, 1,000 and 10,000 users:

1. **Past a certain point the test stops measuring token efficiency and starts
   measuring behaviour at a provider limit.** The useful output is how the
   system degrades, not what it costs. The GenAI services are designed to be
   non-blocking, so a help request can still be filed when they fail, and the
   test should confirm that this holds under load.
2. **A paid tier changes the question** from whether the service works to what
   it costs. At that point everything below determines the size of the bill.

The exact limits, and what they translate to in help requests per minute and
per day, are recorded in the GenAI Integration Reference rather than repeated
here. Two caveats on them: they were read from the Groq console on 22
September and should be re-checked before anyone plans against them, and our
measured per-request token figure was an upper bound because of a
double-counting defect in the LangChain usage extractor. That was fixed in PR
#212 and merged on 14 October, so **the baseline needs regenerating before it
is used for any projection**.

## 1. Context and data preparation

**Eliminate structural redundancy.** Prefer compact representations over deeply nested JSON when passing data into a prompt.

> **Saayam: partly done already.** The classification taxonomy goes to the model as plain text lists rather than nested JSON.

**Trim system prompts and static context.** Keep persistent instructions under a strict budget and remove filler and repeated instructions.

> **Saayam: not measured.** The repository holds about 104 KB of prompt and taxonomy source: `utils/prompts.py` 24 KB, `utils/categories.py` 32 KB, `utils/prompts_no_hallucination_reviewed.py` 43 KB, `utils/predict_category_list.py` 5 KB. Only a fraction reaches the wire on any one request, but nobody has measured which fraction. We have the tooling to answer this.

**Pre-process and narrow before sending.** Filter and aggregate raw data before it enters the context window.

> **Saayam: done, by design.** Classification walks the taxonomy one level at a time, sending only that level's candidates rather than all 80 categories at once.

## 2. Prompt and output engineering

**Enforce strict schemas.** Use native structured output so the model cannot ramble.

> **Saayam: classification only.** `services/classification_service.py` sets `response_format={"type": "json_object"}`. Subject generation, answer generation and organisation search do not, and organisation search returns a fixed 13 field contract that would benefit from it.

**Control output length.** Set `max_tokens` per request, keep temperature low, and ask for concise answers.

> **Saayam: the one clear gap.** There is **no `max_tokens` anywhere** in `utils/client.py`, `utils/__init__.py`, `utils/subject_generator.py`, `utils/search_orgs.py` or `services/classification_service.py`. Temperature is low (0.3 on the shared Groq client) and `reasoning_effort` is pinned to `low` since PR #212, both of which help. But nothing caps output length, and Generate Answer is our longest-output service. This is the cheapest available improvement.

**Count tokens programmatically.** Do not estimate from character counts. Use the provider's own counting.

> **Saayam: done, and done well.** `utils/token_usage.py` extracts prompt, completion and total per call, tagged by provider and model, and writes a structured log. `docs/metrics/TOKEN_BASELINE.md` and `token_baseline.json` hold the measured baseline. This is the practice that is hardest to retrofit and we already have it.

## 3. Caching and request management

**Provider prompt caching.** Put static context at the front of the request so the provider can serve a cached prefix.

> **Saayam: not attempted, and likely the best return available.** Secondary sources indicate Groq caches automatically and bills cached input at half rate, which would make this a matter of prompt ordering rather than new infrastructure. **This needs confirming against the GroqCloud documentation before we rely on it.** Our prompts put the taxonomy and instructions before the user's description already, which is the right shape.

**Semantic caching.** An intermediate cache that serves repeated or near-identical queries without calling the model.

> **Saayam: none.** Worth considering for `predict_category`, where many help requests are short and similar.

**Batch APIs.** Route non-urgent work through a provider batch endpoint for a discount.

> **Saayam: not applicable today.** All four services are synchronous and user-facing. Batch windows run from hours to days.

## 4. Model cascading and routing

**Match the model to the task.** Do not use a frontier model for classification or formatting.

> **Saayam: done.** The primary model is `openai/gpt-oss-20b`, a small model, with `gpt-oss-120b` only as a fallback. The chain is defined in `config/model_routing.json`. Reasoning effort is pinned low on every Groq entry.

**Track granular metrics per request.** Log input and output tokens tagged by feature so spend can be attributed.

> **Saayam: done.** Covered by `utils/token_usage.py` above. What is missing is a dashboard over it rather than the data itself.

## What to do next

In the order I would take them:

1. **Set `max_tokens` on every call.** The only outright gap, and the smallest change. Generate Answer first.
2. **Regenerate the token baseline** now that PR #212 is merged, so projections rest on a corrected figure.
3. **Confirm Groq's caching and batch behaviour** against the official documentation rather than secondary sources, and order prompts to suit.
4. **Make rate-limit responses distinguishable from other failures.** Tracked as R9 in the GenAI Integration Reference. Worth doing before load testing so the results are readable.
5. **Extend JSON mode** to organisation search, which has a fixed output contract.
6. **Decide on the Groq tier.** Everything above is capacity management. If projected volume exceeds the free tier, the answer is a paid tier, and these practices then determine the size of the bill rather than whether the service works.

## Sources

General practice:

- [A guide to token-efficient data prep for LLM workloads](https://thenewstack.io/a-guide-to-token-efficient-data-prep-for-llm-workloads/)
- [AI token optimization guide](https://neuraltrust.ai/blog/ai-token-optimization-guide)
- [LLM token optimization](https://www.firecrawl.dev/blog/llm-token-optimization)

Provider documentation should be the authority for any pricing or caching claim, since third-party figures go stale quickly. For token counting, the relevant endpoints are Anthropic's `/v1/messages/count_tokens` and Gemini's `countTokens`.

Saayam specifics on this page come from the `ai` repository at `271a402`, the Groq console reading of 22 September 2026, and the GenAI Integration Reference.
