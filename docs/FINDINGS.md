# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-25` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 864 model-variants, 1122.44 T
tokens and 49.70 B requests over the trailing 30 days.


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
| **agentic** | 116 | 923.50 T | 82.3% | 60.1 | 48,800 | large contexts, terse output, very large interactions |
| **conversational** | 335 | 172.24 T | 15.3% | 10.3 | 4,275 | moderate context per output token, human-sized interactions |
| **extractive** | 49 | 18.57 T | 1.7% | 76.5 | 3,918 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 220 | 7.84 T | 0.7% | — | 26 | insufficient data to classify |
| **output_heavy** | 144 | 277.00 B | 0.0% | 0.3 | 3,763 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.3% of all tokens**
while being 116 of 864 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
15.3%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 4,404.8 | 9,409 | 16.77 B | extractive |
| `upstage/solar-decide-20260928` | 1,792.6 | 4,554 | 5.42 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,424.5 | 3,910 | 11.83 B | extractive |
| `baseten/elephant-1-20261021` | 1,264.4 | 2,760 | 38.59 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,101.8 | 4,139 | 107.09 B | extractive |
| `baseten/joey-1-20261029` | 695.5 | 1,333 | 16.08 B | extractive |
| `scaledown/toolcall-20261201` | 628.8 | 117,012 | 1.89 T | agentic |
| `baseten/mammoth-1-20261021` | 576.9 | 1,744 | 21.56 B | extractive |
| `baseten/bison-1-20261120` | 555.6 | 1,380 | 26.56 B | extractive |
| `perplexity/guardian-1-decider-20261216` | 460.3 | 1,886 | 11.88 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
4,404.8 tokens of context per token written, but its interactions
average only 9,409 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 628.8 tokens of context per token
written, in interactions averaging 117,012 tokens, which
is 12× larger.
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


Across 259 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.63** with a p25–p75 range of 0.46–0.83.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 17 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.76×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `z-ai/glm-5.3-20260816` | 12.30× | 223.34 B | 129 | conversational |
| `openai/gpt-oss-120b` | 11.45× | 4.67 B | 507 | conversational |
| `anthropic/claude-opus-5.5-20260921` | 7.60× | 24.26 B | 94 | conversational |
| `minimax/minimax-m4-20261203` | 2.26× | 3.62 T | 22 | agentic |
| `deepseek/deepseek-v4.1-flash-20261214` | 2.14× | 267.29 B | 11 | conversational |
| `meta/muse-ember-1.1-20261208` | 2.07× | 7.50 T | 17 | agentic |
| `minimax/minimax-m3-20260531` | 2.04× | 1.57 T | 208 | agentic |
| `x-ai/grok-4.7-20260916` | 2.04× | 879.47 B | 95 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 0.00× | 14.95 T | 204 | agentic |
| `openai/gpt-4o-mini` | 0.00× | 4.44 B | 890 | extractive |
| `thinkingmachines/inkling-small-20260730` | 0.00× | 11.43 B | 148 | conversational |
| `deepseek/deepseek-v4-flash-20260731` | 0.01× | 95.05 B | 147 | agentic |
| `scaledown/extract-20260928` | 0.03× | 14.10 B | 73 | conversational |
| `google/gemini-3.6-flash-20260721` | 0.04× | 1.64 B | 157 | conversational |
| `tencent/hy4-flash-20261116` | 0.05× | 43.17 T | 39 | agentic |
| `thinkingmachines/inkling-20260715` | 0.05× | 39.71 B | 161 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$581.0 M per month** across
505 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.2% | 44.5% | 6.21x |
| `openai` | 7.2% | 17.9% | 2.49x |
| `google` | 4.2% | 15.0% | 3.58x |
| `deepseek` | 52.6% | 8.6% | 0.16x |
| `z-ai` | 6.8% | 4.2% | 0.62x |
| `moonshotai` | 2.6% | 2.0% | 0.79x |
| `amazon` | 0.7% | 1.3% | 1.88x |
| `nvidia` | 2.9% | 1.2% | 0.40x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,259**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **53.8%** of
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
**6.34%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 5.83% |
| **extractive** | 1.68% |
| **conversational** | 1.47% |
| **output_heavy** | 1.13% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,304 endpoints serving multi-provider models,
**917 are dominated** (70.3%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | Fireworks | $0.60 | 89 tok/s | PrimaLabs | 50 |
| `~deepseek/deepseek-flash-latest` | Fireworks | $0.60 | 88 tok/s | PrimaLabs | 50 |
| `deepseek/deepseek-v4.1-flash-20261214` | StreamLake | $0.48 | 66 tok/s | PrimaLabs | 44 |
| `~deepseek/deepseek-flash-latest` | StreamLake | $0.48 | 67 tok/s | PrimaLabs | 44 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 19 tok/s | Fireworks | 42 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 19 tok/s | Fireworks | 42 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 19 tok/s | Fireworks | 42 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 19 tok/s | Fireworks | 42 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-24` and `2026-12-25`,
**0.94%** of 639 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.71 | -1.07 to -0.35 | 0.338 | 109 | yes |
| **all** | request weighted | -0.36 | -0.79 to +0.08 | 0.037 | 489 | no |
| **conversational** | request weighted | -0.18 | -0.47 to +0.11 | 0.012 | 305 | no |
| **extractive** | request weighted | -0.53 | -0.90 to -0.15 | 0.191 | 22 | yes |
| **output_heavy** | request weighted | -0.15 | -0.44 to +0.13 | 0.021 | 53 | no |
| **agentic** | unweighted | -0.34 | -0.63 to -0.04 | 0.045 | 109 | yes |
| **all** | unweighted | -0.57 | -0.77 to -0.36 | 0.055 | 489 | yes |
| **conversational** | unweighted | -0.67 | -0.88 to -0.46 | 0.106 | 305 | yes |
| **extractive** | unweighted | -0.65 | -1.53 to +0.23 | 0.071 | 22 | no |
| **output_heavy** | unweighted | +0.07 | -0.82 to +0.95 | 0.001 | 53 | no |

**Agentic traffic, both ways.** Counting models equally, the elasticity is
-0.34 (-0.63 to -0.04); weighting by requests it is
**-0.71** (-1.07 to -0.35). The reversal this section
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
| ≥2 days silent | 82 | 424 | 91.2% | 87.5% |
| ≥3 days silent | 73 | 433 | 93.2% | 89.4% |
| ≥7 days silent | 56 | 450 | 93.7% | 92.5% |
| ≥14 days silent | 50 | 456 | 94.6% | 93.3% |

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
