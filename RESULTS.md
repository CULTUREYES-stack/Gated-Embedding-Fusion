# Historical results from Hajeri 3B

These are readings and output excerpts from my runs. The run identifiers distinguish the training observations from the later gate-override test.

## Training readings

| Checkpoint | Median cosine between donor embedding tables | Gate, donor A / donor B | `lm_native` |
| --- | ---: | ---: | ---: |
| Start of the tracked 3B SFT run | about 0.010 | 53.5% / 46.5% | about 0.97–0.98 in the historical notes |
| R3/U600, U1400 from SFT start | 0.035979 | 52.585% / 47.415% | 0.979278 |
| R3/U700 | 0.036630 | 52.533% / 47.467% | 0.979187 |

Median donor cosine measures similarity between the two embedding tables, row by row for the shared vocabulary. The gate reports how the two input channels are weighted. The `lm_native` diagnostic is **1 − mean absolute per-token cosine similarity** between the native head rows and the fused embedding rows. A value around 0.98 means that particular cosine similarity is low. The gate readings in the table describe the contribution of each input channel.

## Donor awakening

At R3/U600, a response to “Write 3 sentences about Abu Dhabi” mentioned Louvre Abu Dhabi alongside other details. It also put the Dubai Mall among the attractions, which is an error. The Louvre reference caught my attention because I had not deliberately taught that fact in the fine-tuning examples. I call the broader observation **donor awakening**. After training, the native network appeared to draw on what the donor embeddings brought while developing a voice of its own. The specific source of any one fact is hard to establish from a generated response. A matched native-only run on the same training data would make that question easier to answer.

## Three conditions, one native model

A later gate-override probe used the dual-donor, pre-fusion U485 checkpoint. The prompt formatting, greedy decoding, native transformer, and native LM head stayed fixed. I tested the two channels in isolation and the learned blend across five topics. Here are verbatim excerpts from the black-hole prompt:

| Condition | Generated excerpt |
| --- | --- |
| Donor A only | “A black hole is a region in space where gravity is thought to become infinite, and current physics breaks down, not even informs the observer.” |
| Donor B only | “A black hole is a region in space where gravity is thought to become infinite, and current physics break down, not even close to close.” |
| Learned blend | “A black hole is a region in space where gravity is so strong that nothing, not even light, can escape from it.” |

These are three outputs from Hajeri. I heard a consistent voice across the probes even when the content shifted. The full outputs also contained factual errors, including in the blended condition. The test shows that the donor input can change the response while the native transformer and head stay fixed.

## Time and compute

The training log for the final Stage 2 run recorded **1.72 hours**, **0.92 hours**, and **0.39 hours** for passes 3, 4, and 5. The passes did different amounts of work. Pass 5 recorded a **93.3% example skip rate**. These timings describe a skip-heavy training run. A matched benchmark would be needed to isolate the speed effect of gated fusion or folding the embedding tables.

If you run your own version, share your donors, vocabulary coverage, hardware, training time, and outputs from all three gate conditions. [Share results](https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/discussions)
