# Gated Embedding Fusion

**Build your own language model in 3–5 days. Start with an architecture you design.**

Start with your own tokenizer, transformer, and language-model head. Choose two pretrained donors with different strengths and bring their input embeddings into your architecture through a learned gate. Calibrate and train the model you designed. Your transformer learns how to use the donor inputs, and your own head scores the next token in your vocabulary.

**Two donors, one decision maker.** I think of the donors as teachers or advisors. I chose two because a model trained around a single donor may find it easier to pick up that donor’s habits, good and bad. My hypothesis was that two different donors give the native model room to learn a way of responding that is its own. They need enough vocabulary overlap to work with your tokenizer and enough differences to make the combination worth trying.

[Read the method](METHODOLOGY.md) · [See the Hajeri 3B results](RESULTS.md) · [Share your run](https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/discussions) · [Star the project](#star-the-project) · [Cite the work](CITATION.cff)

## Why I built it

I lost a large checkpoint and had already paid for the compute that went into it. I wanted another way to build a model I controlled while learning from work that already existed. My first approach was to project donor MLP weights into a calibrated host. I published what happened across 17 iterations. The host performed worse on the probes I used. That led me to change where the donor information enters the model. [Capability Is Not in the Weights](https://zenodo.org/records/20446689)

## Model merging, distillation, and gated embedding fusion

Say you want to build a small model that explains science in clear English and Arabic. You know one model that handles science well and another that writes natural Arabic. What would you take from each one?

- **Model merging uses checkpoint weights.** If your science and Arabic models are compatible fine-tunes of the same base, you could combine their weights or fine-tuning updates into one checkpoint. [Model Soups](https://proceedings.mlr.press/v162/wortsman22a.html) · [TIES-Merging](https://arxiv.org/abs/2306.01708)
- **Knowledge distillation uses teacher predictions.** You could ask the teachers to explain concepts such as eclipses or gravity, then train a student using their predictions as targets. [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531)
- **Gated Embedding Fusion uses input embeddings.** You could map the science and Arabic donors’ embedding tables to your own vocabulary, blend the tables through a learned gate, and train your own transformer and output head on your data. Then ask the same question with each donor channel emphasized and with the learned blend to see how the answers change. [Build steps and configuration](METHODOLOGY.md)

## Try it with your own donors

1. Choose two donors with different behaviors and strengths. Check how much of your vocabulary you can map to each donor.
2. Bring their input embeddings into your model’s hidden space. Blend the two channels with a trainable gate and keep your own transformer and output head.
3. Calibrate the assembled model, then fine-tune it. Record what the gate and embeddings do across checkpoints.
4. Run the same prompts with donor A alone, donor B alone, and the learned blend. What did your model learn from the donors? What did it make its own?

Treat **3–5 days** as a build challenge. Your timeline depends on data preparation, donor and tokenizer alignment, calibration, fine-tuning, and the hardware available. Share your elapsed time, hardware, and which steps you included so others can compare their runs.

The historical build gives you a concrete starting point, including the native architecture, vocabulary, donor dimensions, calibration order, and the identity instruction to **“respond to humans not messages.”** [Hajeri 3B configuration](METHODOLOGY.md#historical-hajeri-3b-configuration) · [Hajeri Trainer](https://github.com/CULTUREYES-stack/Hajeri-Trainer)

## What I observed

In the historical Hajeri 3B run, median cosine similarity between the two donor embedding tables rose from about **0.010** at initialization to **0.036** at R3/U600. At that checkpoint the gate blended the input channels about **52.6% / 47.4%**. In a later test across five topics, changing only the gate changed the outputs. In my reading, the responses still sounded like Hajeri. [Training readings and output excerpts](RESULTS.md)

Some outputs stayed readable while spelling or word choice drifted. I describe that failure as *lost in translation* and share the negative results alongside the useful outputs. [Vocabulary overlap and negative results](RESULTS.md#negative-results-and-tokenizer-overlap)

## Contribute and cite

Bring your own architecture, donors, or prompts. Share all three outputs and any surprises or failed runs. If you found a better way to map the vocabulary or measure what a donor contributes, open a pull request. [Join the discussion](https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/discussions) · [Citation metadata](CITATION.cff)

## Star the project

If you want to follow the research or try the build challenge, use the **Star** button at the top of the repository.

## Acknowledgments

Thanks to [NVIDIA Inception](https://www.nvidia.com/en-us/startups/) for supporting this work and to AWS for the cloud infrastructure I used to train Hajeri 3B. [@NVIDIA](https://github.com/NVIDIA) · [@aws](https://github.com/aws)
