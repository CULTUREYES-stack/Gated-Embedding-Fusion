# Gated Embedding Fusion methodology

**How far can you get building a model with the hardware you have?**

## 1. Choose two donors

Choose donors that behave differently from each other and from the native model you want to build. Look for complementary strengths in your own probes. Vocabulary compatibility and behavior diversity answer different questions. Compatibility lets the embeddings enter your model, while diversity gives it different signals to learn from.

The two-channel architecture uses a single learned scalar gate. The research question is whether two distinct donors help the native model develop its own behavior. A one-donor run is a useful comparison for that question.

### Historical Hajeri 3B configuration

The two input channels were built from Qwen 2.5-3B and SmolLM2-1.7B embeddings mapped to Hajeri’s multilingual tokenizer. The historical configuration below gives builders a concrete reference. Choose donor models, vocabulary, and dimensions for your own run.

| Component | Recorded configuration |
| --- | --- |
| Native tokenizer | 100,000 text tokens |
| Donor embedding tables | Two tables, each `100,000 × 2,048` at the open-gate U485 checkpoint |
| Gate | One learned scalar logit, passed through a sigmoid to blend both channels at every text position |
| Native transformer | 32 decoder blocks with hidden width 2,048 |
| Attention | Grouped-query attention with 16 query heads and 2 key/value heads, plus query/key normalization |
| Feed-forward layers | Native SwiGLU blocks with intermediate width 11,008 |
| Position and normalization | 10,240 configured positions, RoPE base 10,000, and RMSNorm epsilon `1e-5` |
| Native LM head | Separate text projection from 2,048 hidden features to 100,000 vocabulary logits |

At U485 both donor tables already matched the native hidden width, so the embedding projections were identity operations. The implementation uses a learned linear projection when an input channel has a different width. The historical architecture also supported a vision input. The three-way comparison uses text.

## 2. Map the input embeddings

Start with your own tokenizer and output vocabulary. Map the rows of each donor’s input embedding table to your token IDs. Record the tokenizer revisions, the matching rule, and the fraction of native tokens that have a corresponding row in each donor. Keep track of how unmatched rows are initialized and how special tokens are handled so another builder can reproduce your run.

Both donor channels need to produce the native model’s hidden width. Apply a learned projection where a donor’s embedding width differs. The native transformer receives the blended representation.

```text
a = project_A(embedding_A[token_id])
b = project_B(embedding_B[token_id])
g = sigmoid(gate_logit)
input_embedding = g * a + (1 - g) * b
logits = native_lm_head(native_transformer(input_embedding))
```

In the Hajeri 3B implementation, one scalar applies to every token. The gate weights the two input channels. The native LM head computes the logits over the native vocabulary, which the decoder uses to select a token.

### Vocabulary overlap and semantic or phonetic leakage

Measure overlap for each donor using your native vocabulary as the denominator. Inspect token strings and special-token meanings instead of matching numeric IDs across tokenizers. Also check how the tokenizers split frequent words, names, inflections, and whitespace. A token can overlap on paper while its neighboring tokens divide the same word differently. Record exact matches and any rows you initialize or reconstruct. [Research on remapping unseen token embeddings](https://arxiv.org/abs/2506.06607)

I call one failure mode **semantic or phonetic leakage**. In plain words, something gets *lost in translation*. The output can stay in the requested language and be easy to follow while a spelling drifts, a similar-sounding word appears, or a name comes out wrong. It feels like the model heard a word without reading it. The native decoder still emits tokens from the native vocabulary. My hypothesis is that an imperfect embedding map or weak calibration can leave the native model with an input signal that is easier to recognize broadly than to spell precisely. The observed outputs give us examples to test. They cannot tell us on their own which cause produced the error. [Negative results and examples](RESULTS.md#negative-results-and-tokenizer-overlap)

## 3. Calibrate, then fine-tune

Calibrate the assembled model with both input channels available so the native transformer and head can learn to work with the fused representations. Then fine-tune on data suited to the model you want to build. Log the gate, donor-embedding cosine readings, loss, and output probes at known checkpoints. Use the same prompts and decoding settings when comparing checkpoints.

For calibration, start with clean ordinary text before asking the model to handle specialized instructions. A small, representative FineWeb sample is one option for English. Include comparable clean text in the other languages the model should write. Keep a held-out spelling and tokenization probe, and revisit the same examples before and after calibration. The archived Hajeri calibration script includes short multilingual passages. FineWeb is an option for a new run. [FineWeb dataset](https://huggingface.co/datasets/HuggingFaceFW/fineweb)

### The trainer and identity

The recorded 3B text SFT run used cross-entropy, per-example mastery skips, adaptive learning rates, and an identity injection schedule. This is the training stage that used the ideas documented in [Hajeri Trainer](https://github.com/CULTUREYES-stack/Hajeri-Trainer). The donor gate blends input embeddings. The trainer decides which data still needs work and how large the updates should be.

The identity instruction asked Hajeri to **“respond to humans not messages.”** I wanted it to address a person in plain words. The gate-override probes kept the same training-style chat formatting and identity prompt in every condition. Read the outputs on separate dimensions: how naturally Hajeri speaks, how it spells or chooses words, and whether its claims are factually correct. [Compare the recorded outputs](RESULTS.md#three-conditions-one-native-model)

For an inference build with a fixed gate and fixed projections, precompute the fused embedding for every token into one table. Compare logits against the two-channel version before switching deployment. Keep the separate channels in a research checkpoint so you can still vary the gate and measure its effect.

## 4. Run the three-way comparison

Use one checkpoint with the donor channels still separate. Hold the native transformer, LM head, prompt formatting, decoding settings, and token limit fixed. Generate once with donor A dominant, once with donor B dominant, and once at the learned gate value.

To test whether using two donors helped the model learn, compare separately trained one-donor and two-donor models under a matched budget. An override at inference answers a different question. It shows how a model already trained with both inputs responds when one channel is isolated. A native-only baseline and held-out examples can help test whether any new knowledge is attributable to the donors.

Report training time and serving speed separately. For the under-five-day build challenge, give hardware, wall-clock time, and the steps you included. To measure whether folding the embeddings speeds up inference, run the open and folded versions with matched prompts, precision, and workload.

[Historical results](RESULTS.md) · [Discuss your run](https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/discussions)
