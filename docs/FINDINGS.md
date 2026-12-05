# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-05` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 784 model-variants, 929.56 T
tokens and 45.40 B requests over the trailing 30 days.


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
| **agentic** | 101 | 755.62 T | 81.3% | 60.0 | 52,083 | large contexts, terse output, very large interactions |
| **conversational** | 322 | 149.51 T | 16.1% | 10.1 | 4,290 | moderate context per output token, human-sized interactions |
| **extractive** | 44 | 17.91 T | 1.9% | 60.0 | 4,514 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 188 | 6.27 T | 0.7% | — | 34 | insufficient data to classify |
| **output_heavy** | 129 | 247.48 B | 0.0% | 0.3 | 4,361 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.3% of all tokens**
while being 101 of 784 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.1%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 4,766.0 | 10,356 | 27.79 B | extractive |
| `upstage/solar-decide-20260928` | 1,609.4 | 3,800 | 5.58 B | extractive |
| `upstage/solar-decide-flash-20261008` | 1,604.8 | 3,431 | 3.92 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,035.2 | 4,183 | 160.88 B | extractive |
| `scaledown/toolcall-20261201` | 839.2 | 124,168 | 314.85 B | agentic |
| `baseten/joey-1-20261029` | 505.7 | 609 | 28.18 B | extractive |
| `baseten/mammoth-1-20261021` | 504.2 | 1,184 | 36.11 B | extractive |
| `baseten/bison-1-20261120` | 444.7 | 1,334 | 11.02 B | extractive |
| `togethercomputer/tev1-4b-experimental-20260923` | 429.6 | 1,802 | 2.31 B | extractive |
| `baseten/groundhog-1-20261120` | 412.6 | 1,163 | 4.55 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
4,766.0 tokens of context per token written, but its interactions
average only 10,356 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 839.2 tokens of context per token
written, in interactions averaging 124,168 tokens, which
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


Across 253 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.81** with a p25–p75 range of 0.58–1.03.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 16 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.44×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `upstage/solar-mini-4-5-20261125` | 4.64× | 616.69 B | 11 | agentic |
| `thinkingmachines/inkling-2-small-20261107` | 3.46× | 2.28 T | 26 | agentic |
| `moonshotai/kimi-k2.6-20260420` | 3.28× | 438.79 B | 229 | conversational |
| `z-ai/glm-5.3-flash-20260826` | 2.89× | 45.43 B | 101 | conversational |
| `google/gemini-3.1-flash-lite-image-20260630` | 2.80× | 7.81 B | 158 | output_heavy |
| `upstage/solar-pro4-20260810` | 2.54× | 671.23 B | 117 | extractive |
| `thinkingmachines/inkling-20260715` | 2.37× | 63.80 B | 141 | agentic |
| `inclusionai/ling-3.0-flash-vl-20260910` | 2.01× | 16.58 B | 86 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `ricursiveai/ripple-65b-preview-20261104` | 0.01× | 33.95 B | 31 | conversational |
| `anthropic/claude-opus-5-20260723` | 0.02× | 188.67 M | 134 | conversational |
| `thinkingmachines/inkling-small-20260730` | 0.07× | 40.92 B | 128 | conversational |
| `openai/gpt-3.5-turbo-0613` | 0.07× | 715.87 M | 1,045 | conversational |
| `tencent/hy-mt2-7b-20260521` | 0.07× | 474.35 M | 108 | conversational |
| `google/gemini-3.6-flash-20260721` | 0.09× | 830.43 M | 137 | conversational |
| `openai/gpt-6-sol-20260922` | 0.10× | 3.39 B | 74 | conversational |
| `nvidia/nemotron-3.5-super-vl-20261015` | 0.11× | 1.98 T | 51 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$451.5 M per month** across
495 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.3% | 46.2% | 6.34x |
| `openai` | 8.4% | 18.4% | 2.19x |
| `google` | 4.4% | 16.6% | 3.77x |
| `deepseek` | 46.5% | 3.6% | 0.08x |
| `z-ai` | 8.2% | 2.7% | 0.33x |
| `nvidia` | 3.9% | 2.4% | 0.62x |
| `tencent` | 6.8% | 2.3% | 0.33x |
| `moonshotai` | 2.6% | 1.9% | 0.74x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,335**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.6%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.939** by value. Both are extreme; a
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
**5.99%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.90% |
| **extractive** | 1.86% |
| **conversational** | 1.55% |
| **output_heavy** | 1.53% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,151 endpoints serving multi-provider models,
**803 are dominated** (69.8%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `~deepseek/deepseek-flash-latest` | Near AI | $1.20 | 50 tok/s | DeepInfra | 44 |
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 51 tok/s | DeepInfra | 43 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 29 tok/s | Relace | 34 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 29 tok/s | Relace | 34 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 114 tok/s | DeepInfra | 32 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 114 tok/s | DeepInfra | 31 |
| `z-ai/glm-5.3-flash-20260826` | Z.AI | $0.50 | 48 tok/s | Relace | 30 |
| `~z-ai/glm-flash-latest` | Z.AI | $0.50 | 49 tok/s | Relace | 30 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-04` and `2026-12-05`,
**1.85%** of 593 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.82 | -1.21 to -0.43 | 0.504 | 91 | yes |
| **all** | request weighted | -0.56 | -1.16 to +0.04 | 0.090 | 472 | no |
| **conversational** | request weighted | -0.34 | -0.64 to -0.04 | 0.042 | 299 | yes |
| **extractive** | request weighted | +0.21 | -0.48 to +0.89 | 0.017 | 26 | no |
| **output_heavy** | request weighted | -0.01 | -0.39 to +0.37 | 0.000 | 56 | no |
| **agentic** | unweighted | -0.25 | -0.60 to +0.09 | 0.023 | 91 | no |
| **all** | unweighted | -0.47 | -0.70 to -0.24 | 0.036 | 472 | yes |
| **conversational** | unweighted | -0.62 | -0.84 to -0.39 | 0.081 | 299 | yes |
| **extractive** | unweighted | -0.27 | -1.25 to +0.72 | 0.014 | 26 | no |
| **output_heavy** | unweighted | -0.35 | -1.10 to +0.39 | 0.020 | 56 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.25, interval
-0.60 to +0.09, straddling zero). Weighting by requests, the
elasticity is **-0.82** (-1.21 to -0.43) and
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
| ≥2 days silent | 84 | 414 | 89.0% | 82.8% |
| ≥3 days silent | 77 | 421 | 90.0% | 83.8% |
| ≥7 days silent | 50 | 448 | 92.7% | 87.7% |
| ≥14 days silent | 36 | 462 | 94.8% | 90.4% |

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
