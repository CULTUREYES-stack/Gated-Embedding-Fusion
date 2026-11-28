# Gated Embedding Fusion methodology

## 1. Choose two donors

Choose donors that behave differently from each other and from the native model you want to build. Look for complementary strengths in your own probes. Vocabulary compatibility and behavior diversity answer different questions. Compatibility lets the embeddings enter your model, while diversity gives it different signals to learn from.

The two-channel architecture uses a single learned scalar gate. The research question is whether two distinct donors help the native model develop its own behavior. A one-donor run is a useful comparison for that question.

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

## 3. Calibrate, then fine-tune

Calibrate the assembled model with both input channels available so the native transformer and head can learn to work with the fused representations. Then fine-tune on data suited to the model you want to build. Log the gate, donor-embedding cosine readings, loss, and output probes at known checkpoints. Use the same prompts and decoding settings when comparing checkpoints.

For an inference build with a fixed gate and fixed projections, precompute the fused embedding for every token into one table. Compare logits against the two-channel version before switching deployment. Keep the separate channels in a research checkpoint so you can still vary the gate and measure its effect.

## 4. Run the three-way comparison

Use one checkpoint with the donor channels still separate. Hold the native transformer, LM head, prompt formatting, decoding settings, and token limit fixed. Generate once with donor A dominant, once with donor B dominant, and once at the learned gate value.

To test whether using two donors helped the model learn, compare separately trained one-donor and two-donor models under a matched budget. An override at inference answers a different question. It shows how a model already trained with both inputs responds when one channel is isolated. A native-only baseline and held-out examples can help test whether any new knowledge is attributable to the donors.

Report training time and serving speed separately. For the five-day challenge, give hardware, wall-clock time, and the steps you included. To measure whether folding the embeddings speeds up inference, run the open and folded versions with matched prompts, precision, and workload.

[Historical results](RESULTS.md) · [Discuss your run](https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/discussions)
