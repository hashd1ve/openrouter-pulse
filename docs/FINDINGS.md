# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2026-12-24` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 871 model-variants, 1122.01 T
tokens and 49.62 B requests over the trailing 30 days.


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
| **agentic** | 121 | 922.59 T | 82.2% | 58.5 | 46,233 | large contexts, terse output, very large interactions |
| **conversational** | 330 | 173.27 T | 15.4% | 10.0 | 4,189 | moderate context per output token, human-sized interactions |
| **extractive** | 49 | 18.00 T | 1.6% | 67.1 | 3,985 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 228 | 7.88 T | 0.7% | — | 27 | insufficient data to classify |
| **output_heavy** | 143 | 273.26 B | 0.0% | 0.3 | 4,027 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.2% of all tokens**
while being 121 of 871 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
15.4%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `scaledown/classify-1-20260928` | 4,716.6 | 10,151 | 19.22 B | extractive |
| `upstage/solar-decide-20260928` | 1,780.3 | 4,546 | 5.41 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,475.1 | 4,188 | 11.19 B | extractive |
| `baseten/elephant-1-20261021` | 1,257.7 | 2,759 | 37.94 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 1,176.9 | 4,306 | 113.49 B | extractive |
| `baseten/joey-1-20261029` | 695.1 | 1,333 | 16.10 B | extractive |
| `scaledown/toolcall-20261201` | 640.5 | 117,566 | 1.85 T | agentic |
| `baseten/mammoth-1-20261021` | 579.5 | 1,768 | 22.09 B | extractive |
| `baseten/bison-1-20261120` | 545.3 | 1,395 | 26.31 B | extractive |
| `perplexity/guardian-1-decider-20261216` | 506.6 | 2,108 | 10.42 B | extractive |

**Why both axes.** The top of this ranking is `scaledown/classify-1-20260928` at
4,716.6 tokens of context per token written, but its interactions
average only 10,151 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 640.5 tokens of context per token
written, in interactions averaging 117,566 tokens, which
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


Across 256 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.79** with a p25–p75 range of 0.55–1.03.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 15 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.50×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `openai/gpt-oss-120b` | 7.37× | 3.32 B | 506 | conversational |
| `z-ai/glm-5.3-20260816` | 5.11× | 166.22 B | 128 | conversational |
| `z-ai/glm-4.7-flash-20260119` | 4.05× | 53.42 B | 339 | conversational |
| `anthropic/claude-opus-5.5-20260921` | 3.15× | 22.32 B | 93 | conversational |
| `google/gemma-3-4b-it` | 2.71× | 8.93 B | 651 | conversational |
| `meta/muse-ember-1.1-20261208` | 2.37× | 6.55 T | 16 | agentic |
| `mistralai/mistral-small-24b-instruct-2501` | 2.11× | 14.93 B | 693 | conversational |
| `deepseek/deepseek-v4.1-flash-20261214` | 2.03× | 217.01 B | 10 | conversational |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `deepseek/deepseek-v4-flash-20260731` | 0.00× | 95.02 B | 146 | agentic |
| `google/gemini-3.5-flash-lite-20260721` | 0.04× | 33.04 B | 156 | conversational |
| `google/gemini-3-flash-preview-20251217` | 0.06× | 1.59 B | 372 | conversational |
| `scaledown/extract-20260928` | 0.08× | 16.29 B | 72 | conversational |
| `nvidia/nemotron-3-ultra-550b-a55b-20260604` | 0.10× | 15.61 T | 203 | agentic |
| `google/gemini-3.1-flash-lite-20260507` | 0.17× | 30.93 B | 231 | conversational |
| `z-ai/glm-5.3-prime-20260921` | 0.21× | 128.96 B | 92 | agentic |
| `bytedance-seed/seed-2.0-lite-20260309` | 0.21× | 45.28 B | 289 | conversational |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$577.3 M per month** across
508 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 7.2% | 45.0% | 6.24x |
| `openai` | 7.3% | 18.0% | 2.48x |
| `google` | 4.2% | 15.2% | 3.61x |
| `deepseek` | 52.1% | 8.6% | 0.16x |
| `z-ai` | 6.9% | 3.3% | 0.48x |
| `moonshotai` | 2.6% | 2.0% | 0.79x |
| `amazon` | 0.7% | 1.3% | 1.89x |
| `nvidia` | 3.0% | 1.2% | 0.41x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,254**, past the 2,500 mark competition authorities treat as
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
**6.41%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 6.23% |
| **extractive** | 1.61% |
| **conversational** | 1.46% |
| **output_heavy** | 1.19% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,346 endpoints serving multi-provider models,
**960 are dominated** (71.3%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | Fireworks | $0.60 | 86 tok/s | PrimaLabs | 48 |
| `~deepseek/deepseek-flash-latest` | Fireworks | $0.60 | 86 tok/s | PrimaLabs | 48 |
| `deepseek/deepseek-v4.1-flash-20261017` | Near AI | $1.20 | 37 tok/s | DeepInfra | 48 |
| `deepseek/deepseek-v4.1-flash-20261214` | StreamLake | $0.48 | 55 tok/s | PrimaLabs | 41 |
| `~deepseek/deepseek-flash-latest` | StreamLake | $0.48 | 53 tok/s | PrimaLabs | 41 |
| `deepseek/deepseek-v4.1-flash-20261017` | Google | $1.20 | 102 tok/s | Cohere | 41 |
| `deepseek/deepseek-v4.1-flash-20261214` | Modal | $0.50 | 92 tok/s | PrimaLabs | 41 |
| `~deepseek/deepseek-flash-latest` | Modal | $0.50 | 93 tok/s | PrimaLabs | 41 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2026-12-23` and `2026-12-24`,
**1.56%** of 643 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.68 | -0.99 to -0.37 | 0.340 | 113 | yes |
| **all** | request weighted | -0.42 | -0.86 to +0.03 | 0.052 | 490 | no |
| **conversational** | request weighted | -0.19 | -0.49 to +0.11 | 0.013 | 303 | no |
| **extractive** | request weighted | -0.50 | -0.88 to -0.12 | 0.165 | 22 | yes |
| **output_heavy** | request weighted | -0.20 | -0.48 to +0.07 | 0.038 | 52 | no |
| **agentic** | unweighted | -0.34 | -0.65 to -0.04 | 0.042 | 113 | yes |
| **all** | unweighted | -0.57 | -0.78 to -0.37 | 0.056 | 490 | yes |
| **conversational** | unweighted | -0.66 | -0.87 to -0.46 | 0.103 | 303 | yes |
| **extractive** | unweighted | -0.57 | -1.49 to +0.36 | 0.053 | 22 | no |
| **output_heavy** | unweighted | +0.12 | -0.89 to +1.14 | 0.002 | 52 | no |

**Agentic traffic, both ways.** Counting models equally, the elasticity is
-0.34 (-0.65 to -0.04); weighting by requests it is
**-0.68** (-0.99 to -0.37). The reversal this section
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
| ≥2 days silent | 79 | 431 | 92.7% | 88.6% |
| ≥3 days silent | 74 | 436 | 93.2% | 89.1% |
| ≥7 days silent | 61 | 449 | 93.2% | 91.6% |
| ≥14 days silent | 49 | 461 | 94.4% | 92.8% |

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
