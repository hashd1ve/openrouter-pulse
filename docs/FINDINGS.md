# Findings — OpenRouter workload fingerprint

*Generated from snapshot `2027-01-02` by `orpulse report`. Every figure on this
page is read from `data/marts/`; nothing is typed by hand.*

**Scope of this capture:** 846 model-variants, 1166.62 T
tokens and 50.73 B requests over the trailing 30 days.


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
| **agentic** | 116 | 964.23 T | 82.7% | 60.5 | 48,854 | large contexts, terse output, very large interactions |
| **conversational** | 328 | 172.63 T | 14.8% | 9.9 | 4,042 | moderate context per output token, human-sized interactions |
| **extractive** | 54 | 22.27 T | 1.9% | 64.2 | 4,394 | context-heavy but small interactions: classification, extraction, routing |
| **unclassified** | 218 | 7.19 T | 0.6% | — | 25 | insufficient data to classify |
| **output_heavy** | 130 | 295.80 B | 0.0% | 0.3 | 4,137 | emits one token per two consumed; in practice almost entirely image-output models |

Models classified as *agentic* account for **82.7% of all tokens**
while being 116 of 846 model-variants. Conversational
traffic, which is what most people picture when they think "LLM API", is
14.8%.

The gap between the count and the share is what the fingerprint is for. Agentic
workloads are rare per model and enormous per request.


## 2. The extremes of the context axis

Ranked by tokens of context consumed per token produced, among models above
1 M requests in the trailing 30 days.

| Model | P:C ratio | Tokens/request | Tokens (30d) | Archetype |
|---|---|---|---|---|
| `upstage/solar-decide-20260928` | 1,714.3 | 4,308 | 5.44 B | extractive |
| `nvidia/nemotron-3.5-decision-8b-20261208` | 1,277.0 | 3,622 | 20.68 B | extractive |
| `baseten/elephant-1-20261021` | 1,156.0 | 2,738 | 31.79 B | extractive |
| `microsoft/microsoft-decision-1-20261009` | 752.8 | 2,694 | 49.10 B | extractive |
| `scaledown/toolcall-20261201` | 594.8 | 114,507 | 2.06 T | agentic |
| `baseten/bison-1-20261120` | 592.1 | 1,481 | 26.65 B | extractive |
| `baseten/mammoth-1-20261021` | 483.1 | 1,797 | 22.76 B | extractive |
| `microsoft/microsoft-decision-1.1-20261117` | 406.7 | 1,187 | 234.80 B | extractive |
| `baseten/joey-1-20261029` | 396.1 | 1,297 | 7.61 B | extractive |
| `perplexity/pplx-decider-v1.2-20261016` | 370.0 | 1,926 | 2.06 T | extractive |

**Why both axes.** The top of this ranking is `upstage/solar-decide-20260928` at
1,714.3 tokens of context per token written, but its interactions
average only 4,308 tokens. A high P:C ratio alone
cannot tell a coding agent from a safety classifier; both read far more than they
write. Reading a lot per call and reading a lot per token produced are different
properties, and only their conjunction identifies agentic use.


Contrast `scaledown/toolcall-20261201`: 594.8 tokens of context per token
written, in interactions averaging 114,507 tokens, which
is 27× larger.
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


Across 262 ratable model-variants (at least
7 days old and above
1,000,000 monthly requests), momentum has a
median of **0.65** with a p25–p75 range of 0.47–0.94.
A median near 1.0 is the expected signature of a market that is neither
collapsing nor exploding in aggregate.


For the 20 model-variants younger than 30 days, the uncorrected
formula inflates momentum by a median **1.88×**. That is the size of the
artefact the correction removes.


**Accelerating** — highest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `qwen/qwen4-35b-a3b-20261203` | 8.32× | 4.13 B | 29 | conversational |
| `particle-ai/particle-1-20261027` | 5.11× | 1.02 T | 66 | agentic |
| `google/gemma-4-26b-a4b-it-20260403` | 3.53× | 8.24 B | 274 | conversational |
| `reflection/beam-1.0-501b-a23b-20261016` | 3.44× | 218.00 B | 78 | agentic |
| `openai/gpt-oss-20b` | 3.30× | 5.26 B | 515 | conversational |
| `minimax/minimax-m4-20261203` | 2.75× | 9.37 T | 30 | agentic |
| `openai/gpt-6.1-terra-20261026` | 2.51× | 12.63 B | 68 | conversational |
| `z-ai/glm-5.3-20260816` | 2.43× | 865.10 B | 137 | agentic |

**Fading** — lowest momentum among ratable models:

| Model | Momentum | Tokens (30d) | Age (days) | Archetype |
|---|---|---|---|---|
| `google/gemini-3-flash-preview-20251217` | 0.01× | 1.12 B | 381 | conversational |
| `deepseek/deepseek-v4-flash-20260731` | 0.01× | 100.07 B | 155 | agentic |
| `tencent/hy4-flash-20261116` | 0.05× | 21.40 T | 47 | agentic |
| `anthropic/claude-opus-5.5-20260921` | 0.08× | 31.51 B | 102 | conversational |
| `google/gemini-3.1-flash-lite-20260507` | 0.08× | 32.96 B | 240 | conversational |
| `qwen/qwen3.5-122b-a10b-20260224` | 0.09× | 30.19 B | 311 | conversational |
| `inclusionai/ling-3.1-flash-20261002` | 0.10× | 188.73 B | 92 | conversational |
| `amazon/ergo-1.0-20261201` | 0.10× | 7.02 T | 32 | agentic |

## 4. Attention and money are different markets

Multiplying each model's tokens by its list price gives the gross value its
traffic represents: **$577.8 M per month** across
493 priced model-variants.

This is an upper bound, not revenue: it ignores prompt-cache discounts, batch
pricing, BYOK traffic, negotiated rates and OpenRouter's own margin. The column
is called `implied_gross_value` and never `revenue` for that reason.

| Lab | Share of tokens | Share of implied value | Value per token of attention |
|---|---|---|---|
| `anthropic` | 6.5% | 41.6% | 6.39x |
| `openai` | 6.6% | 18.1% | 2.74x |
| `google` | 3.7% | 14.5% | 3.88x |
| `deepseek` | 54.6% | 12.2% | 0.22x |
| `z-ai` | 5.9% | 3.1% | 0.54x |
| `moonshotai` | 2.9% | 2.3% | 0.80x |
| `minimax` | 2.3% | 1.9% | 0.82x |
| `amazon` | 0.6% | 1.2% | 1.96x |

Concentration makes the same point without naming a winner. Measured by tokens,
the labs sit at an HHI of **1,061**. Measured by money they sit at
**3,301**, past the 2,500 mark competition authorities treat as
highly concentrated, and the largest lab takes **54.0%** of
the value against 17.2% of the tokens.

The Gini coefficient across models is **0.935** by tokens
and **0.941** by value. Both are extreme; a
national income distribution above 0.6 is considered severe.


### The sticker price is not the price

Traffic is overwhelmingly prompt-heavy, and prompt tokens cost less than
completions. Blended across each model's real token mix, the price actually paid
per token is a median **0.32x** the headline output price, so the
sticker overstates unit cost by about **3.1x**.

Anyone comparing models on `$/M output` is getting this wrong.


## 5. The context window arms race is mostly unused

Dividing mean tokens per request by the advertised context length asks how much
of the window the traffic actually touches. Token-weighted across the market:
**6.15%**.

| Archetype | Median share of the advertised window used |
|---|---|
| **agentic** | 5.66% |
| **extractive** | 1.69% |
| **output_heavy** | 1.65% |
| **conversational** | 1.36% |

The pattern holds even where it should not: models bought for their long context
still leave nine tenths of it idle.

Tokens per request is a mean, so a model that fills a million-token window
occasionally and stays small usually will read low here. The number bounds
typical usage; peak capability is a separate question this cannot answer.


## 6. The serving layer: Pareto-dominated endpoints

For models served by more than one provider, an endpoint is *dominated* when
another endpoint for the same model is both cheaper per completion token and
faster at the median. There is no rational reason to route traffic to it.

Of 1,327 endpoints serving multi-provider models,
**954 are dominated** (71.9%).

| Model | Dominated endpoint | $/M out | p50 throughput | Beaten by | # better |
|---|---|---|---|---|---|
| `deepseek/deepseek-v4.1-flash-20261214` | Confidential AI | $1.10 | 89 tok/s | Ionstream | 58 |
| `~deepseek/deepseek-flash-latest` | Confidential AI | $1.10 | 102 tok/s | Ionstream | 56 |
| `deepseek/deepseek-v4.1-flash-20261214` | DeepSeek | $0.60 | 109 tok/s | Ionstream | 45 |
| `~deepseek/deepseek-flash-latest` | DigitalOcean | $0.60 | 111 tok/s | Ionstream | 44 |
| `~deepseek/deepseek-flash-latest` | DeepSeek | $0.60 | 111 tok/s | Ionstream | 44 |
| `z-ai/glm-5.3-flash-20260826` | Sail Research | $0.62 | 18 tok/s | Ionstream | 43 |
| `~z-ai/glm-flash-latest` | Sail Research | $0.62 | 18 tok/s | Ionstream | 43 |
| `deepseek/deepseek-v4.1-flash-20261214` | DigitalOcean | $0.60 | 113 tok/s | Ionstream | 43 |

*Caveat that matters:* these percentiles come from a 30-minute rolling window,
so one capture samples half an hour. A single snapshot suggests where to look;
it does not settle the question. Repeated captures are what turn this into
evidence.


## 7. Is the classification stable?

Fixed thresholds only beat clustering if the labels hold still, which is
measurable, so it is measured: the share of models changing archetype between
consecutive captures.


Between `2027-01-01` and `2027-01-02`,
**0.96%** of 626 compared
models changed archetype (target: under 5%).


## 8. Price response, and where it hides

Regressing log tokens on log price with heteroskedasticity-robust (HC1) standard
errors. Token volume spans nine orders of magnitude, so classical errors would
claim confidence the data cannot support.

Two weightings, because they answer different questions. One model, one vote;
or one request, one vote.

| Segment | Weighting | Elasticity | 95% CI | R² | n | Clears zero |
|---|---|---|---|---|---|---|
| **agentic** | request weighted | -0.63 | -0.92 to -0.34 | 0.236 | 109 | yes |
| **all** | request weighted | -0.19 | -0.55 to +0.17 | 0.010 | 479 | no |
| **conversational** | request weighted | -0.11 | -0.39 to +0.17 | 0.005 | 300 | no |
| **extractive** | request weighted | -0.32 | -0.60 to -0.05 | 0.171 | 26 | yes |
| **output_heavy** | request weighted | -0.15 | -0.60 to +0.29 | 0.018 | 44 | no |
| **agentic** | unweighted | -0.29 | -0.61 to +0.03 | 0.029 | 109 | no |
| **all** | unweighted | -0.53 | -0.74 to -0.31 | 0.048 | 479 | yes |
| **conversational** | unweighted | -0.68 | -0.90 to -0.45 | 0.105 | 300 | yes |
| **extractive** | unweighted | -0.50 | -1.37 to +0.36 | 0.037 | 26 | no |
| **output_heavy** | unweighted | +0.32 | -0.83 to +1.47 | 0.013 | 44 | no |

**The reversal in agentic traffic is the result worth the space.** Counting
models equally, price explains nothing (-0.29, interval
-0.61 to +0.03, straddling zero). Weighting by requests, the
elasticity is **-0.63** (-0.92 to -0.34) and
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
| ≥2 days silent | 60 | 433 | 94.2% | 91.0% |
| ≥3 days silent | 49 | 444 | 96.0% | 92.7% |
| ≥7 days silent | 44 | 449 | 96.0% | 93.8% |
| ≥14 days silent | 36 | 457 | 97.2% | 95.0% |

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
