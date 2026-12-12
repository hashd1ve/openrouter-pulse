# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-12` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 816 model-variants, 986.78 T
tokens and 47.47 B requests over the trailing 30 days.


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
| **agentic** | 112 | 813.54 T | 82.4% | 59.9 | 47,135 | large contexts, terse output, very large interactions |
| **conversational** | 313 | 149.22 T | 15.1% | 9.8 | 4,001 | moderate context per output token, human-sized interactions |
| **extractive** | 42 | 16.40 T | 1.7% | 55.7 | 4,499 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 199 | 7.32 T | 0.7% | — | 31 | insufficient data to classify |
| **output_heavy** | 150 | 300.60 B | 0.0% | 0.3 | 3,850 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.4% of all tokens**
while being 112 of 816 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
15.1%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,089.2 | 11,076 | 27.84 B | extractive |
| `upstage/solar-decide-20260928` | 1,506.7 | 3,982 | 5.48 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,223.6 | 4,564 | 149.10 B | extractive |
| `baseten/elephant-1-20261021` | 848.1 | 1,540 | 33.42 B | extractive |
| `scaledown/toolcall-20261201` | 640.2 | 109,776 | 748.26 B | agentic |
| `baseten/mammoth-1-20261021` | 522.7 | 1,471 | 30.60 B | extractive |
| `baseten/bison-1-20261120` | 492.4 | 1,402 | 17.41 B | extractive |
| `baseten/joey-1-20261029` | 478.4 | 670 | 19.27 B | extractive |
| `togethercomputer/tev1-4b-experimental-20260923` | 433.7 | 1,979 | 2.03 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 403.9 | 1,088 | 137.96 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,089.2 tokens of context per token written, but its interactions
average only 11,076 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 640.2 tokens of context per token
written, in interactions averaging 109,776 tokens, which
is 10× larger.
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


Across 253 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.71** with a p25–p75 range of 0.45–0.94.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 17 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.43×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `google/gemini-3.6-flash-20260721` | 5.10× | 970.55 M | 144 | conversational |
| `google/gemini-3.5-flash-lite-20260721` | 4.41× | 13.11 B | 144 | conversational |
| `openai/gpt-5.4-mini-20260317` | 4.03× | 310.66 B | 270 | conversational |
| `nvidia/nemotron-3-super-120b-a12b-20230311` | 3.14× | 45.86 B | 276 | conversational |
| `openai/gpt-4.1-nano-2025-04-14` | 2.52× | 69.31 B | 607 | conversational |
| `moonshotai/kimi-k3.1-pro-20261023` | 2.13× | 21.67 T | 50 | agentic |
| `anthropic/claude-fable-5.2-20261109` | 2.13× | 4.91 T | 33 | agentic |
| `z-ai/glm-5.3-prime-20260921` | 2.04× | 128.71 B | 80 | agentic |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `google/gemini-3-flash-preview-20251217` | 0.01× | 954.49 M | 360 | conversational |
| `ricursiveai/ripple-65b-preview-20261104` | 0.03× | 16.09 B | 38 | conversational |
| `scaledown/extract-20260928` | 0.09× | 22.46 B | 60 | conversational |
| `google/gemini-4-argon-20261013` | 0.09× | 9.22 B | 60 | conversational |
| `thinkingmachines/inkling-20260715` | 0.10× | 50.58 B | 148 | agentic |
| `rekaai/reka-edge-2603` | 0.10× | 909.87 M | 267 | extractive |
| `thinkingmachines/inkling-small-20260730` | 0.11× | 26.27 B | 135 | conversational |
| `anthropic/claude-opus-5.5-20260921` | 0.12× | 39.01 B | 81 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$557.6 M per month** across
499 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.7% | 43.2% | 5.62x |
| `google` | 4.6% | 15.6% | 3.37x |
| `openai` | 8.0% | 15.3% | 1.92x |
| `deepseek` | 45.4% | 12.4% | 0.27x |
| `moonshotai` | 2.7% | 2.5% | 0.92x |
| `z-ai` | 8.1% | 2.0% | 0.25x |
| `nvidia` | 3.7% | 1.4% | 0.38x |
| `tencent` | 7.1% | 1.3% | 0.18x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,359**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.7%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.940** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.34x** the headline output price, so the
sticker overstates unit cost by about **2.9x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**6.01%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.50% |
| **extractive** | 1.88% |
| **conversational** | 1.52% |
| **output_heavy** | 1.35% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,186 endpoints serving multi-provider models,
**838 are dominated** (70.7%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 52 tok/s | Relace | 50 |
| `~deepseek/deepseek-flash-latest` | Near AI | $1.20 | 52 tok/s | Relace | 50 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 85 tok/s | Relace | 45 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 85 tok/s | Relace | 45 |
| `deepseek/deepseek-v4.1-flash-20261017` | Featherless | $0.90 | 62 tok/s | Relace | 40 |
| `~deepseek/deepseek-flash-latest` | Featherless | $0.90 | 62 tok/s | Relace | 40 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 17 tok/s | Relace | 37 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 17 tok/s | Relace | 37 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-11` and `2026-12-12`,
**1.47%** of 613 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.50 | -0.71 to -0.28 | 0.158 | 103 | yes |
| **all** | request weighted | -0.27 | -0.58 to +0.04 | 0.020 | 478 | no |
| **conversational** | request weighted | -0.27 | -0.57 to +0.02 | 0.029 | 287 | no |
| **extractive** | request weighted | +0.33 | -0.71 to +1.37 | 0.025 | 24 | no |
| **output_heavy** | request weighted | -0.31 | -0.57 to -0.05 | 0.151 | 64 | yes |
| **agentic** | unweighted | -0.33 | -0.68 to +0.03 | 0.035 | 103 | no |
| **all** | unweighted | -0.47 | -0.69 to -0.25 | 0.036 | 478 | yes |
| **conversational** | unweighted | -0.63 | -0.86 to -0.40 | 0.085 | 287 | yes |
| **extractive** | unweighted | -0.65 | -1.79 to +0.48 | 0.070 | 24 | no |
| **output_heavy** | unweighted | -0.05 | -0.73 to +0.63 | 0.000 | 64 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.33, interval
-0.68 to +0.03, straddling zero). Weighting by requests, the
elasticity is **-0.50** (-0.71 to -0.28) and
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
| ≥2 days silent | 84 | 416 | 90.0% | 84.3% |
| ≥3 days silent | 82 | 418 | 90.2% | 85.0% |
| ≥7 days silent | 66 | 434 | 92.8% | 88.6% |
| ≥14 days silent | 30 | 470 | 95.8% | 93.2% |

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
