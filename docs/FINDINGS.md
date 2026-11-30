# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-11-30` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 766 model-variants, 877.55 T
tokens and 43.67 B requests over the trailing 30 days.


## 1. The market splits into four workloads, and share of tokens hides it

Two ratios, both derived from data OpenRouter already publishes:

```
pc_ratio           = prompt tokens / completion tokens   -- context consumed per token produced
tokens_per_request = total tokens / requests             -- size of one interaction
```

Together they separate regimes of use that a leaderboard flattens. Two models
with identical token volume can be doing entirely different jobs.

| Archetype | Model-variants | Tokens (30d) | Share | Median P:C | Median tok/req | What it means |
|---|---|---|---|---|---|---|
| **agentic** | 102 | 706.27 T | 80.5% | 59.0 | 50,962 | large contexts, terse output, very large interactions |
| **conversational** | 311 | 114.29 T | 13.0% | 10.0 | 3,909 | moderate context per output token, human-sized interactions |
| **extractive** | 49 | 51.20 T | 5.8% | 49.3 | 5,644 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 181 | 5.56 T | 0.6% | — | 33 | insufficient data to classify |
| **output_heavy** | 123 | 233.02 B | 0.0% | 0.3 | 4,428 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **80.5% of all tokens**
while being 102 of 766 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
13.0%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 4,672.9 | 10,647 | 31.85 B | extractive |
| `upstage/solar-decide-20260928` | 1,595.2 | 3,863 | 6.31 B | extractive |
| `upstage/solar-decide-flash-20261008` | 1,433.5 | 2,963 | 4.12 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,045.8 | 3,640 | 151.18 B | extractive |
| `perplexity/pplx-decider-v1.2-20261016` | 451.6 | 1,957 | 1.89 T | extractive |
| `baseten/mammoth-1-20261021` | 448.1 | 866 | 34.50 B | extractive |
| `baseten/joey-1-20261029` | 445.5 | 507 | 30.05 B | extractive |
| `baseten/groundhog-1-20261120` | 433.7 | 1,427 | 2.63 B | extractive |
| `cloudflare/clairic-20261029` | 426.4 | 2,224 | 4.26 B | extractive |
| `baseten/bison-1-20261120` | 406.4 | 1,547 | 6.01 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
4,672.9 tokens of context per token written, but its interactions
average only 10,647 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `thinkingmachines/inkling-small-20260730`: 184.0 tokens of context per token
written, in interactions averaging 67,243 tokens, which
is 6× larger.
That shape belongs to a model sitting inside a loop, re-reading a large
accumulated state every turn, not to a classifier answering a short question.


## 3. Momentum, and why the age correction is not optional

There is no public time series: the rankings feed returns one aggregate row per
model over a trailing window, not a daily history. But because the 1-, 7- and
30-day windows are nested, a trend can be derived from a single capture:

```
effective_days = min(30, days since the model launched)
momentum       = tokens in the last day / (tokens in the last 30 days / effective_days)
```

Dividing by 30 for a model four days old inflates every recent launch by
arithmetic alone, and the analysis then "discovers" that new models grow.


Across 260 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.91** with a p25–p75 range of 0.67–1.10.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 17 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.50×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `openai/gpt-6.1-sol-20260929` | 3.41× | 9.78 B | 62 | conversational |
| `qwen/qwen3-coder-30b-a3b-instruct` | 3.28× | 37.64 B | 487 | conversational |
| `google/gemini-3-flash-preview-20251217` | 3.00× | 535.56 M | 348 | conversational |
| `anthropic/claude-opus-5.5-20260921` | 2.87× | 32.11 B | 69 | conversational |
| `openai/gpt-6.1-terra-20261026` | 2.86× | 8.43 B | 35 | conversational |
| `qwen/qwen3.5-122b-a10b-20260224` | 2.84× | 27.52 B | 278 | conversational |
| `google/gemini-3.5-flash-lite-20260721` | 2.80× | 3.14 B | 132 | conversational |
| `qwen/qwen3.5-397b-a17b-20260216` | 2.53× | 119.24 B | 287 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `stepfun/step-5-preview-20261008` | 0.03× | 408.84 B | 53 | extractive |
| `tencent/hy4-preview-20260827` | 0.11× | 2.49 T | 94 | agentic |
| `stepfun/step-3.7-flash-20260528` | 0.12× | 403.01 B | 186 | agentic |
| `upstage/solar-mini4-20260922` | 0.13× | 1.19 T | 68 | agentic |
| `nvidia/nemotron-3.5-super-vl-20261015` | 0.13× | 2.16 T | 46 | conversational |
| `scaledown/extract-20260928` | 0.14× | 22.97 B | 48 | conversational |
| `google/gemini-3.6-flash-20260721` | 0.14× | 963.31 M | 132 | conversational |
| `ricursiveai/ripple-65b-preview-20261104` | 0.14× | 33.23 B | 26 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$424.5 M per month** across
489 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.1% | 44.9% | 6.29x |
| `openai` | 8.8% | 18.0% | 2.05x |
| `deepseek` | 46.0% | 12.9% | 0.28x |
| `google` | 4.2% | 10.9% | 2.61x |
| `nvidia` | 4.1% | 2.5% | 0.60x |
| `moonshotai` | 2.8% | 2.0% | 0.74x |
| `tencent` | 6.3% | 1.8% | 0.29x |
| `qwen` | 1.8% | 1.5% | 0.80x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,454**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **55.8%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.939** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.34x** the headline output price, so the
sticker overstates unit cost by about **3.0x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**5.73%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 5.98% |
| **extractive** | 1.65% |
| **output_heavy** | 1.58% |
| **conversational** | 1.53% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,274 endpoints serving multi-provider models,
**907 are dominated** (71.2%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 52 tok/s | Sail Research | 48 |
| `~deepseek/deepseek-flash-latest` | Near AI | $1.20 | 57 tok/s | Sail Research | 48 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 101 tok/s | Sail Research | 39 |
| `deepseek/deepseek-v4.1-flash-20261017` | Mistral | $1.20 | 102 tok/s | Sail Research | 38 |
| `~deepseek/deepseek-flash-latest` | Mistral | $1.20 | 105 tok/s | Sail Research | 38 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 102 tok/s | Sail Research | 38 |
| `z-ai/glm-5.3-flash-20260826` | Parasail | $0.62 | 23 tok/s | Relace | 36 |
| `~z-ai/glm-flash-latest` | Parasail | $0.62 | 26 tok/s | Relace | 36 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-11-05` and `2026-11-30`,
**100.00%** of 1 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.45 | -0.73 to -0.16 | 0.153 | 95 | yes |
| **all** | request weighted | -0.29 | -0.58 to +0.00 | 0.027 | 470 | no |
| **conversational** | request weighted | -0.26 | -0.55 to +0.03 | 0.038 | 291 | no |
| **extractive** | request weighted | -1.10 | -1.57 to -0.64 | 0.374 | 30 | yes |
| **output_heavy** | request weighted | -0.06 | -0.36 to +0.24 | 0.005 | 54 | no |
| **agentic** | unweighted | -0.21 | -0.55 to +0.12 | 0.017 | 95 | no |
| **all** | unweighted | -0.46 | -0.67 to -0.24 | 0.035 | 470 | yes |
| **conversational** | unweighted | -0.60 | -0.83 to -0.37 | 0.080 | 291 | yes |
| **extractive** | unweighted | -0.27 | -1.20 to +0.66 | 0.009 | 30 | no |
| **output_heavy** | unweighted | -0.28 | -0.83 to +0.27 | 0.016 | 54 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.21, interval
-0.55 to +0.12, straddling zero). Weighting by requests, the
elasticity is **-0.45** (-0.73 to -0.16) and
clears zero comfortably.

Agentic *models* are not price-sensitive. Agentic *volume* is. That is what a
small number of very large consumers optimising unit cost looks like, and it is
invisible to any analysis treating each model as one data point.


**Read this as association, not cause.** Nothing here observes one model at two
prices; it compares models that differ in price and in everything else, quality
included. Either story fits a steep slope: buyers hunting cheap tokens, or cheap
models being the ones built for bulk work. What survives that ambiguity is the
*contrast* between archetypes, which is why the table reports segments rather
than one number.


## 9. How long does a model live? (preliminary)

Kaplan-Meier with right-censoring. Most models are still running, so their
lifetime is known only to be *at least* their current age. Dropping them biases
the curve towards short lives; counting their age as a lifetime biases it the
other way. The implementation reproduces the published curve for the Freireich
leukemia trial, which is what `tests/test_analytics.py` asserts.

| Death defined as | Events | Censored | Alive at 180d | Alive at 365d |
|---|---|---|---|---|
| ≥2 days silent | 71 | 421 | 90.0% | 83.9% |
| ≥3 days silent | 62 | 430 | 91.7% | 85.9% |
| ≥7 days silent | 50 | 442 | 93.1% | 87.6% |
| ≥14 days silent | 38 | 454 | 95.0% | 90.5% |

**Why this is preliminary.** Death is inferred from the last day with traffic,
and two biases pull against each other. A model silent for more than about 30
days leaves the monthly window entirely, so long-dead models are absent and
survival is biased *up*. The tell is in the table: a 14-day threshold finds
almost no events, which is a property of the feed rather than the market.
Meanwhile a 2-day threshold books a model that had a quiet Tuesday as dead,
biasing *down*. Their relative magnitudes are unknown.

The fix costs only time. Once the archive holds several weeks of captures, death
is *observed*, present on day N and absent on day N+k, instead of inferred from a
truncated field. The estimator does not change; its input stops being biased.


## 10. What this cannot tell you

The limits are part of the result.

- **No daily history exists publicly.** The rankings feed returns trailing
  aggregates, and its `date` field is the model's last day with traffic, not a
  time index. Every time series in this repository begins the day the first
  snapshot was taken.
- **Four schema fields are dormant.** `total_native_tokens_cached`,
  `total_native_tokens_reasoning`, `total_tool_calls` and
  `requests_with_tool_call_errors` are present but zero for every model. They
  are ingested in case that changes; no conclusion rests on them.
- **Endpoint performance is a 30-minute sample**, not a daily aggregate.
- **Archetype cuts are declared, not discovered.** P:C at
  26.6 and 2.0, tokens per
  request at 18,607. They are chosen from the observed
  distribution and held fixed so labels stay comparable over time. Models near a
  boundary will flip; that is what section 5 measures.
- **Traffic is not users.** One agentic application can generate more tokens
  than a million chat sessions. Nothing here measures adoption.

---

*Pipeline: `orpulse ingest` → `orpulse build` → `orpulse report`.
Sources and methodology in [METHODOLOGY.md](METHODOLOGY.md).*

<!-- This file is a pure function of the marts: same data in, byte-identical
     file out. No wall-clock timestamp: CI asserts that the committed report
     matches what the committed data produces, and a clock would break that
     check. -->
