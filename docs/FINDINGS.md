# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-27` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 869 model-variants, 1129.25 T
tokens and 49.65 B requests over the trailing 30 days.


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
| **agentic** | 118 | 926.84 T | 82.1% | 59.3 | 48,302 | large contexts, terse output, very large interactions |
| **conversational** | 330 | 167.94 T | 14.9% | 9.8 | 4,115 | moderate context per output token, human-sized interactions |
| **extractive** | 56 | 26.50 T | 2.3% | 54.9 | 3,973 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 221 | 7.69 T | 0.7% | — | 26 | insufficient data to classify |
| **output_heavy** | 144 | 276.11 B | 0.0% | 0.3 | 3,741 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.1% of all tokens**
while being 118 of 869 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
14.9%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 2,430.6 | 5,446 | 5.55 B | extractive |
| `upstage/solar-decide-20260928` | 1,689.3 | 4,029 | 5.36 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,385.0 | 3,837 | 13.28 B | extractive |
| `baseten/elephant-1-20261021` | 1,307.6 | 2,792 | 38.28 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 998.8 | 3,735 | 89.48 B | extractive |
| `scaledown/toolcall-20261201` | 623.6 | 116,819 | 1.99 T | agentic |
| `baseten/mammoth-1-20261021` | 573.3 | 1,715 | 21.02 B | extractive |
| `baseten/bison-1-20261120` | 565.9 | 1,380 | 26.83 B | extractive |
| `baseten/joey-1-20261029` | 422.6 | 1,207 | 7.07 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 412.9 | 1,184 | 212.72 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
2,430.6 tokens of context per token written, but its interactions
average only 5,446 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 623.6 tokens of context per token
written, in interactions averaging 116,819 tokens, which
is 21× larger.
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


Across 263 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.61** with a p25–p75 range of 0.41–0.88.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 20 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.73×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `anthropic/claude-opus-5.5-20260921` | 8.27× | 28.57 B | 96 | conversational |
| `z-ai/glm-5.3-20260816` | 6.42× | 399.48 B | 131 | agentic |
| `inclusionai/lingsante-3.1-air-vl-20261126` | 2.84× | 10.10 B | 31 | conversational |
| `thinkingmachines/inkling-20260715` | 2.42× | 40.74 B | 163 | agentic |
| `deepseek/deepseek-v4.1-flash-20261214` | 2.41× | 176.30 B | 13 | agentic |
| `qwen/qwen3-30b-a3b-instruct-2507` | 2.23× | 96.03 B | 516 | conversational |
| `meta/muse-ember-1.1-20261208` | 2.00× | 9.31 T | 19 | agentic |
| `minimax/minimax-m3-20260531` | 1.99× | 1.71 T | 210 | agentic |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 0.00× | 13.76 T | 206 | agentic |
| `scaledown/extract-20260928` | 0.01× | 3.47 B | 75 | conversational |
| `google/gemini-3.5-flash-lite-20260721` | 0.03× | 32.94 B | 159 | conversational |
| `tencent/hy4-flash-20261116` | 0.05× | 35.92 T | 41 | agentic |
| `google/gemini-3.6-flash-20260721` | 0.05× | 1.63 B | 159 | conversational |
| `google/gemini-3-flash-preview-20251217` | 0.07× | 1.38 B | 375 | conversational |
| `google/gemini-3.1-flash-lite-20260507` | 0.07× | 24.20 B | 234 | conversational |
| `openai/gpt-6.2-astra-pro-20261117` | 0.09× | 84.49 B | 40 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$549.4 M per month** across
509 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 6.9% | 45.9% | 6.61x |
| `openai` | 7.0% | 18.8% | 2.68x |
| `google` | 4.1% | 15.5% | 3.78x |
| `deepseek` | 53.4% | 5.1% | 0.09x |
| `z-ai` | 6.5% | 4.4% | 0.67x |
| `moonshotai` | 2.6% | 2.2% | 0.84x |
| `amazon` | 0.7% | 1.3% | 2.00x |
| `minimax` | 2.1% | 1.3% | 0.60x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,246**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.7%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.940** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.33x** the headline output price, so the
sticker overstates unit cost by about **3.0x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**6.31%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.12% |
| **extractive** | 1.67% |
| **conversational** | 1.37% |
| **output_heavy** | 1.09% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,305 endpoints serving multi-provider models,
**923 are dominated** (70.7%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | Confidential AI | $1.10 | 62 tok/s | PrimaLabs | 55 |
| `~deepseek/deepseek-flash-latest` | Confidential AI | $1.10 | 62 tok/s | PrimaLabs | 55 |
| `deepseek/deepseek-v4.1-flash-20261214` | Fireworks | $0.60 | 81 tok/s | PrimaLabs | 48 |
| `~deepseek/deepseek-flash-latest` | Fireworks | $0.60 | 81 tok/s | PrimaLabs | 48 |
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 43 tok/s | Relace | 44 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 18 tok/s | Fireworks | 42 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 18 tok/s | Fireworks | 42 |
| `deepseek/deepseek-v4.1-flash-20261214` | Wafer | $0.50 | 83 tok/s | PrimaLabs | 42 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-26` and `2026-12-27`,
**1.71%** of 642 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.67 | -0.91 to -0.44 | 0.363 | 110 | yes |
| **all** | request weighted | -0.44 | -0.86 to -0.02 | 0.060 | 493 | yes |
| **conversational** | request weighted | -0.16 | -0.44 to +0.13 | 0.009 | 303 | no |
| **extractive** | request weighted | -0.39 | -0.72 to -0.06 | 0.175 | 26 | yes |
| **output_heavy** | request weighted | -0.15 | -0.46 to +0.15 | 0.020 | 54 | no |
| **agentic** | unweighted | -0.37 | -0.67 to -0.07 | 0.055 | 110 | yes |
| **all** | unweighted | -0.49 | -0.70 to -0.28 | 0.041 | 493 | yes |
| **conversational** | unweighted | -0.57 | -0.80 to -0.35 | 0.078 | 303 | yes |
| **extractive** | unweighted | -0.63 | -1.53 to +0.26 | 0.056 | 26 | no |
| **output_heavy** | unweighted | +0.22 | -0.68 to +1.11 | 0.007 | 54 | no |

**Agentic traffic, both ways.** Counting models equally, the elasticity is
-0.37 (-0.67 to -0.07); weighting by requests it is
**-0.67** (-0.91 to -0.44). The reversal this section
looks for, models indifferent to price while their volume is not, needs the first
interval to straddle zero and the second to clear it. In this capture
both clear zero.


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
| ≥2 days silent | 87 | 424 | 91.4% | 86.2% |
| ≥3 days silent | 81 | 430 | 91.7% | 87.7% |
| ≥7 days silent | 62 | 449 | 94.5% | 90.7% |
| ≥14 days silent | 46 | 465 | 95.3% | 94.1% |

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
