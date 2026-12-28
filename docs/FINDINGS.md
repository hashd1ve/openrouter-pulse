# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-28` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 865 model-variants, 1135.78 T
tokens and 49.64 B requests over the trailing 30 days.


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
| **agentic** | 119 | 933.53 T | 82.2% | 58.6 | 48,446 | large contexts, terse output, very large interactions |
| **conversational** | 334 | 167.31 T | 14.7% | 9.7 | 3,916 | moderate context per output token, human-sized interactions |
| **extractive** | 55 | 27.07 T | 2.4% | 60.7 | 4,304 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 219 | 7.60 T | 0.7% | — | 27 | insufficient data to classify |
| **output_heavy** | 138 | 275.59 B | 0.0% | 0.3 | 3,827 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.2% of all tokens**
while being 119 of 865 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
14.7%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `upstage/solar-decide-20260928` | 1,701.5 | 4,095 | 5.36 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,345.5 | 3,813 | 15.14 B | extractive |
| `baseten/elephant-1-20261021` | 1,305.1 | 2,790 | 38.11 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 928.6 | 3,568 | 81.99 B | extractive |
| `scaledown/toolcall-20261201` | 623.6 | 116,819 | 1.99 T | agentic |
| `baseten/bison-1-20261120` | 577.5 | 1,381 | 27.07 B | extractive |
| `baseten/mammoth-1-20261021` | 576.4 | 1,700 | 20.97 B | extractive |
| `baseten/joey-1-20261029` | 419.6 | 1,203 | 6.99 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 413.4 | 1,186 | 216.92 B | extractive |
| `baseten/groundhog-1-20261120` | 353.7 | 1,300 | 8.10 B | extractive |

**Why both axes.** The top of this ranking is `upstage/solar-decide-20260928` at
1,701.5 tokens of context per token written, but its interactions
average only 4,095 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 623.6 tokens of context per token
written, in interactions averaging 116,819 tokens, which
is 29× larger.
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


Across 266 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.75** with a p25–p75 range of 0.52–0.97.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 23 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **2.14×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `z-ai/glm-5.3-20260816` | 5.21× | 483.82 B | 132 | agentic |
| `google/gemma-4-26b-a4b-it-20260403` | 5.09× | 3.39 B | 269 | conversational |
| `deepseek/deepseek-v4.1-flash-20261214` | 3.79× | 218.52 B | 14 | agentic |
| `inclusionai/lingsante-3.1-air-vl-20261126` | 3.21× | 9.66 B | 32 | conversational |
| `qwen/qwen4-35b-a3b-20261203` | 2.78× | 47.39 B | 24 | agentic |
| `minimax/minimax-m4-20261203` | 2.39× | 4.87 T | 25 | agentic |
| `particle-ai/particle-1-20261027` | 1.98× | 831.54 B | 61 | agentic |
| `deepseek/deepseek-v4.1-flash-20261214` | 1.82× | 357.54 B | 14 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 0.00× | 13.21 T | 207 | agentic |
| `openai/gpt-4o-mini` | 0.00× | 4.44 B | 893 | extractive |
| `scaledown/summarize-20260928` | 0.03× | 53.38 B | 76 | extractive |
| `scaledown/toolcall-20261201` | 0.03× | 1.99 T | 27 | agentic |
| `tencent/hy4-flash-20261116` | 0.07× | 32.50 T | 42 | agentic |
| `google/gemini-3.6-flash-20260721` | 0.08× | 1.62 B | 160 | conversational |
| `rekaai/reka-edge-2603` | 0.14× | 389.72 M | 283 | conversational |
| `z-ai/glm-5.3-prime-20260921` | 0.17× | 110.34 B | 96 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$544.5 M per month** across
509 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 6.8% | 45.9% | 6.70x |
| `openai` | 6.9% | 18.9% | 2.73x |
| `google` | 4.0% | 15.5% | 3.83x |
| `deepseek` | 53.8% | 5.1% | 0.09x |
| `z-ai` | 6.4% | 4.4% | 0.69x |
| `moonshotai` | 2.6% | 2.2% | 0.84x |
| `amazon` | 0.7% | 1.4% | 2.03x |
| `nvidia` | 2.8% | 1.2% | 0.43x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,245**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.6%** of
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
**6.29%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.03% |
| **extractive** | 1.69% |
| **conversational** | 1.34% |
| **output_heavy** | 1.28% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,370 endpoints serving multi-provider models,
**970 are dominated** (70.8%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | Confidential AI | $1.10 | 48 tok/s | PrimaLabs | 56 |
| `~deepseek/deepseek-flash-latest` | Confidential AI | $1.10 | 48 tok/s | PrimaLabs | 56 |
| `deepseek/deepseek-v4.1-flash-20261214` | Featherless | $0.60 | 84 tok/s | Ionstream | 46 |
| `~deepseek/deepseek-flash-latest` | Featherless | $0.60 | 84 tok/s | Ionstream | 46 |
| `deepseek/deepseek-v4.1-flash-20261214` | Fireworks | $0.60 | 87 tok/s | Ionstream | 45 |
| `~deepseek/deepseek-flash-latest` | Fireworks | $0.60 | 87 tok/s | Ionstream | 45 |
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 52 tok/s | Relace | 44 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 63 tok/s | Relace | 42 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-27` and `2026-12-28`,
**2.02%** of 644 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.68 | -0.91 to -0.45 | 0.368 | 111 | yes |
| **all** | request weighted | -0.46 | -0.90 to -0.03 | 0.066 | 493 | yes |
| **conversational** | request weighted | -0.16 | -0.45 to +0.14 | 0.009 | 307 | no |
| **extractive** | request weighted | -0.40 | -0.73 to -0.07 | 0.189 | 25 | yes |
| **output_heavy** | request weighted | -0.10 | -0.43 to +0.23 | 0.008 | 50 | no |
| **agentic** | unweighted | -0.30 | -0.62 to +0.02 | 0.033 | 111 | no |
| **all** | unweighted | -0.50 | -0.71 to -0.28 | 0.042 | 493 | yes |
| **conversational** | unweighted | -0.58 | -0.80 to -0.36 | 0.080 | 307 | yes |
| **extractive** | unweighted | -0.53 | -1.45 to +0.39 | 0.042 | 25 | no |
| **output_heavy** | unweighted | +0.05 | -0.86 to +0.95 | 0.000 | 50 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.30, interval
-0.62 to +0.02, straddling zero). Weighting by requests, the
elasticity is **-0.68** (-0.91 to -0.45) and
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
| ≥2 days silent | 79 | 430 | 91.4% | 88.1% |
| ≥3 days silent | 74 | 435 | 92.1% | 88.8% |
| ≥7 days silent | 58 | 451 | 94.7% | 92.6% |
| ≥14 days silent | 45 | 464 | 95.3% | 94.1% |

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
