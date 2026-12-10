# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-10` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 815 model-variants, 964.36 T
tokens and 46.85 B requests over the trailing 30 days.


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
| **agentic** | 108 | 785.95 T | 81.5% | 62.1 | 49,845 | large contexts, terse output, very large interactions |
| **conversational** | 323 | 153.92 T | 16.0% | 9.9 | 4,139 | moderate context per output token, human-sized interactions |
| **extractive** | 43 | 17.28 T | 1.8% | 50.1 | 4,471 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 203 | 6.93 T | 0.7% | — | 32 | insufficient data to classify |
| **output_heavy** | 138 | 281.54 B | 0.0% | 0.3 | 4,196 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **81.5% of all tokens**
while being 108 of 815 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
16.0%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 5,042.8 | 10,829 | 27.99 B | extractive |
| `upstage/solar-decide-20260928` | 1,522.3 | 3,926 | 5.65 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,102.8 | 4,434 | 153.57 B | extractive |
| `baseten/elephant-1-20261021` | 671.4 | 1,228 | 32.15 B | extractive |
| `scaledown/toolcall-20261201` | 642.8 | 107,428 | 603.95 B | agentic |
| `baseten/mammoth-1-20261021` | 496.9 | 1,253 | 31.36 B | extractive |
| `baseten/bison-1-20261120` | 478.6 | 1,399 | 15.65 B | extractive |
| `togethercomputer/tev1-4b-experimental-20260923` | 446.0 | 2,092 | 2.36 B | extractive |
| `baseten/joey-1-20261029` | 431.3 | 580 | 19.82 B | extractive |
| `baseten/groundhog-1-20261120` | 404.8 | 1,181 | 5.51 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
5,042.8 tokens of context per token written, but its interactions
average only 10,829 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 642.8 tokens of context per token
written, in interactions averaging 107,428 tokens, which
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
median of **0.89** with a p25–p75 range of 0.66–1.12.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 17 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.36×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `cohere/command-a-plus-05-2026` | 7.71× | 7.43 B | 79 | conversational |
| `google/gemini-3.5-flash-lite-20260721` | 6.69× | 8.23 B | 142 | conversational |
| `microsoft/phi-4` | 5.10× | 4.32 B | 699 | conversational |
| `deepseek/deepseek-v4.1-flash-20260910` | 3.11× | 25.62 B | 91 | output_heavy |
| `openai/gpt-6-sol-20260922` | 3.02× | 962.16 B | 79 | agentic |
| `upstage/solar-mini-4-5-20261125` | 2.97× | 1.62 T | 16 | agentic |
| `anthropic/claude-fable-5.2-20261109` | 2.95× | 4.46 T | 31 | agentic |
| `openai/gpt-oss-120b` | 2.65× | 1.79 T | 492 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `particle-ai/particle-1-20261027` | 0.04× | 2.08 T | 43 | agentic |
| `ricursiveai/ripple-65b-preview-20261104` | 0.05× | 25.21 B | 36 | conversational |
| `google/gemini-3.6-flash-20260721` | 0.08× | 1.04 B | 142 | conversational |
| `rekaai/reka-edge-2603` | 0.09× | 958.54 M | 265 | extractive |
| `anthropic/claude-opus-5.5-20260921` | 0.12× | 39.22 B | 79 | conversational |
| `z-ai/glm-5.3-flash-20260826` | 0.15× | 58.31 B | 106 | conversational |
| `google/gemini-3-flash-preview-20251217` | 0.16× | 950.53 M | 358 | conversational |
| `nvidia/nemotron-3.5-super-vl-20261015` | 0.18× | 1.39 T | 56 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$500.7 M per month** across
502 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.6% | 46.2% | 6.06x |
| `openai` | 8.1% | 16.9% | 2.09x |
| `google` | 4.6% | 16.6% | 3.62x |
| `deepseek` | 45.7% | 5.9% | 0.13x |
| `z-ai` | 8.4% | 2.5% | 0.30x |
| `tencent` | 7.1% | 2.0% | 0.28x |
| `moonshotai` | 2.7% | 1.9% | 0.70x |
| `nvidia` | 3.8% | 1.5% | 0.40x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,514**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **56.1%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.940** by value. Both are extreme; a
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
**5.98%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.69% |
| **extractive** | 1.82% |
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

Of 1,246 endpoints serving multi-provider models,
**880 are dominated** (70.6%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 35 tok/s | Sail Research | 51 |
| `~deepseek/deepseek-flash-latest` | Near AI | $1.20 | 35 tok/s | Sail Research | 51 |
| `~deepseek/deepseek-flash-latest` | Google | $1.20 | 82 tok/s | ModelRun | 40 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 18 tok/s | Relace | 38 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 18 tok/s | Relace | 38 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 85 tok/s | ModelRun | 38 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 21 tok/s | Relace | 37 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 22 tok/s | Relace | 36 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-09` and `2026-12-10`,
**1.31%** of 609 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.78 | -1.20 to -0.35 | 0.396 | 99 | yes |
| **all** | request weighted | -0.44 | -0.95 to +0.07 | 0.057 | 479 | no |
| **conversational** | request weighted | -0.27 | -0.54 to +0.01 | 0.029 | 297 | no |
| **extractive** | request weighted | +0.07 | -0.57 to +0.71 | 0.003 | 24 | no |
| **output_heavy** | request weighted | -0.25 | -0.56 to +0.05 | 0.078 | 59 | no |
| **agentic** | unweighted | -0.38 | -0.79 to +0.04 | 0.039 | 99 | no |
| **all** | unweighted | -0.48 | -0.70 to -0.27 | 0.039 | 479 | yes |
| **conversational** | unweighted | -0.59 | -0.83 to -0.36 | 0.073 | 297 | yes |
| **extractive** | unweighted | -0.40 | -1.43 to +0.64 | 0.030 | 24 | no |
| **output_heavy** | unweighted | -0.25 | -0.77 to +0.28 | 0.013 | 59 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.38, interval
-0.79 to +0.04, straddling zero). Weighting by requests, the
elasticity is **-0.78** (-1.20 to -0.35) and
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
| ≥2 days silent | 84 | 419 | 90.2% | 83.9% |
| ≥3 days silent | 80 | 423 | 90.7% | 85.4% |
| ≥7 days silent | 58 | 445 | 92.1% | 88.0% |
| ≥14 days silent | 33 | 470 | 95.3% | 92.2% |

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
