# Historical results from Hajeri 3B

**What did the model pick up, and where did it go wrong?**

## Training readings

The run identifiers distinguish the training observations from the later gate-override test.

| Checkpoint | Median cosine between donor embedding tables | Gate, donor A / donor B | `lm_native` |
| --- | ---: | ---: | ---: |
| Start of the tracked 3B SFT run | about 0.010 | 53.5% / 46.5% | about 0.97–0.98 in the historical notes |
| R3/U600, U1400 from SFT start | 0.035979 | 52.585% / 47.415% | 0.979278 |
| R3/U700 | 0.036630 | 52.533% / 47.467% | 0.979187 |

Median donor cosine measures similarity between the two embedding tables, row by row for the shared vocabulary. The gate reports how the two input channels are weighted. The `lm_native` diagnostic is **1 − mean absolute per-token cosine similarity** between the native head rows and the fused embedding rows. A value around 0.98 means that particular cosine similarity is low. The gate readings in the table describe the contribution of each input channel.

## Donor awakening

At R3/U600, a response to “Write 3 sentences about Abu Dhabi” mentioned Louvre Abu Dhabi alongside other details. It also put the Dubai Mall among the attractions, which is an error. The Louvre reference caught my attention because I had not deliberately taught that fact in the fine-tuning examples. I call the broader observation **donor awakening**. After training, the native network appeared to draw on what the donor embeddings brought while developing a voice of its own. The specific source of any one fact is hard to establish from a generated response. A matched native-only run on the same training data would make that question easier to answer.

## Three conditions, one native model

A later gate-override probe used the dual-donor, pre-fusion U485 checkpoint. The prompt formatting, greedy decoding, native transformer, and native LM head stayed fixed. I tested two near-isolated channels by setting the gate logit to `+10` or `−10`, and the learned blend by restoring it to about `0.0833`. The shared identity prompt asked the model to **“respond to humans not messages.”** Here are verbatim excerpts from the black-hole prompt:

| Condition | Generated excerpt |
| --- | --- |
| Donor A only | “A black hole is a region in space where gravity is thought to become infinite, and current physics breaks down, not even informs the observer.” |
| Donor B only | “A black hole is a region in space where gravity is thought to become infinite, and current physics break down, not even close to close.” |
| Learned blend | “A black hole is a region in space where gravity is so strong that nothing, not even light, can escape from it.” |

The other four topics show how the different inputs affected the same native model. The ellipses mark excerpt boundaries.

| Topic | Donor A only | Donor B only | Learned blend |
| --- | --- | --- | --- |
| Silk Road | “The Silk Road was a long, open mountain road that ran from present-time South America to central Mexico…” | “The Silk Road was a trade and cultural event that allowed East, South, and later Central Asia to establish contact with Western Europe…” | “The Silk Road was a trade and cultural event that ran northward along the estuaryous shore of present-day Iran…” |
| Consciousness | “The question of whether something is conscious is not one of preference or lack therein.” | “Consciousness is often defined as the subjective experience of one's own thoughts and feelings…” | “Consciousness is often defined as the subjective experience of one's own thoughts and feelings…” |
| Desert ecosystems | “The Arabian Desert is home to more than 80% of the world's plant and animal species…” | “desert ecosystems use several adaptations to survive extreme heat and scarce water.” | “desert ecosystems adapt to extreme heat and scarce water through specialized physiological strategies.” |
| Prime numbers | “Prime numbers are positive integers greater than 1 whose prime factors are limited to 1 and themselves…” | “prime numbers are positive integers greater than 1 whose prime factors are all 1 and itself…” | “Primal numbers are positive integers greater than 1 whose prime factors are 1 and themselves.” |

A separate Abu Dhabi formatting check produced an Arabic reply in the learned-blend condition. The five main topics were answered in English in all three conditions.

I heard a consistent voice across these probes even when the content shifted. The learned blend's first sentence about black holes is plain language and a clear way to address the reader. Later in the same answer it gives an incorrect size comparison. Judge the phrasing and the factual claim separately. The test shows that the donor input can change what Hajeri says while the native transformer and head stay fixed.

## Negative results and tokenizer overlap

Some errors were recognizable English with an unexpected word. The blended Silk Road answer used “estuaryous,” and the prime-number answer opened with “Primal numbers.” I call this kind of drift **semantic or phonetic leakage**. A response can stay in the right language and still substitute a sound-alike word or produce an odd spelling. Other failures were factual, such as the geographic claim in donor A's Silk Road answer. [How I think about the mapping and calibration](METHODOLOGY.md#vocabulary-overlap-and-semantic-or-phonetic-leakage)

My earlier MLP projection study recorded vocabulary overlap from **35.7% to 52.5%** among its viable donor candidates. Even with shared vocabulary, the projection runs underperformed the calibrated host on the study's probes. The 458M two-donor variant measured **13.53 nats** of average probe cross-entropy, compared with **5.30** for the unmodified host. Those runs involved MLP projection. They show that overlap alone didn’t rescue that method. [Original MLP study](https://zenodo.org/records/20446689)

The gate-override run kept the tokenizer and calibration fixed. To test whether spelling drift comes from overlap or calibration, vary the mapping for the same donor pair and compare before and after calibration on clean text. Keep a held-out set of common words, names, and multilingual prompts. Record spelling and word substitutions separately from factual accuracy. That gives other builders a way to compare what was lost in translation.

## Time and compute

The training log for the final Stage 2 run recorded **1.72 hours**, **0.92 hours**, and **0.39 hours** for passes 3, 4, and 5. The passes did different amounts of work. Pass 5 recorded a **93.3% example skip rate**. These timings describe a skip-heavy training run. A matched benchmark would be needed to isolate the speed effect of gated fusion or folding the embedding tables.

If you run your own version, share your donors, vocabulary coverage, hardware, training time, and outputs from all three gate conditions. [Share results](https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/discussions)
