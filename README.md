<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/gated-embedding-fusion-lockup-dark.svg" />
    <img src="docs/assets/gated-embedding-fusion-lockup-light.svg" alt="Gated Embedding Fusion" width="560" height="46" />
  </picture>
</p>
<h3 align="center">Build your own language model in under five days on a shoestring compute budget.</h3>

<p align="center"><img src="docs/assets/gated-embedding-fusion-hero.png" alt="Gated Embedding Fusion — the two-channel gate: donor A and donor B embeddings blended by one learned gate into a native transformer and head" width="960" /></p>

<p align="center"><strong>Two donors, one decision maker.</strong> Take input embeddings from two donor models, blend them through one learned scalar gate, and train your own transformer and head on your own data.</p>

<p align="center">
  <a href="#show-what-matters"><strong>Show what matters</strong></a> &nbsp;·&nbsp;
  <a href="METHODOLOGY.md"><strong>Read the method</strong></a> &nbsp;·&nbsp;
  <a href="RESULTS.md"><strong>See the Hajeri 3B results</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/discussions"><strong>Share your run</strong></a> &nbsp;·&nbsp;
  <a href="CITATION.cff"><strong>Cite the work</strong></a>
</p>

<p align="center">
  <a href="https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/stargazers"><img src="https://img.shields.io/github/stars/CULTUREYES-stack/Gated-Embedding-Fusion?style=flat-square&logo=github&label=Stars" alt="GitHub stars" /></a>
  <a href="https://github.com/CULTUREYES-stack/Gated-Embedding-Fusion/releases"><img src="https://img.shields.io/github/v/release/CULTUREYES-stack/Gated-Embedding-Fusion?style=flat-square&label=Release" alt="Latest release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License" /></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/citation-CFF-4B5563?style=flat-square" alt="Citation metadata" /></a>
</p>

<a id="show-what-matters"></a>
## Show what matters

| Where the donor information enters | What moved in the historical Hajeri 3B run |
|---|---|
| ![The five lines of the architecture: project donor A and donor B into the native hidden width, a sigmoid gate blends them, native transformer and LM head; beside them the recorded 3B configuration table](docs/assets/gated-embedding-fusion-gate.png) | ![Training readings: donor-table median cosine rose from about 0.010 to 0.035979 at R3/U600, the gate blended 52.585% / 47.415%, and a response mentioned Louvre Abu Dhabi](docs/assets/gated-embedding-fusion-readings.png) |
| **Input embeddings, not weights or logits.** Model merging uses checkpoint weights; distillation uses teacher predictions; gated embedding fusion uses one scalar gate on the input channels. | **Donor similarity 0.010 → 0.036.** The gate blended the two channels about 52.6% / 47.4% at R3/U600. A response mentioned Louvre Abu Dhabi — a fact the author had not deliberately taught. |

| Change only the gate, and the outputs move | Lost in translation: the negative results |
|---|---|
| ![Three conditions on one native model: donor A only at gate logit +10, donor B only at −10, and the learned blend at about 0.0833, with verbatim black-hole excerpts](docs/assets/gated-embedding-fusion-conditions.png) | ![Four negative-result cards: “estuaryous”, “Primal numbers”, a Silk Road answer placing the route in South America, and Louvre Abu Dhabi beside a factual error](docs/assets/gated-embedding-fusion-leakage.png) |
| **Three conditions, one native model.** Prompt formatting, greedy decoding, native transformer and head stayed fixed. In the author’s reading, the responses still sounded like Hajeri. | **Semantic or phonetic leakage.** Readable output can still drift in spelling or swap a similar-sounding word. The earlier MLP projection study is shared too: 13.53 nats against 5.30 for the unmodified host. |

| Time and compute | Try it with your own donors |
|---|---|
| ![Pass time bars: pass 3 1.72 h, pass 4 0.92 h, pass 5 0.39 h; pass 5 recorded a 93.3% example skip rate; the under-five-day build challenge](docs/assets/gated-embedding-fusion-compute.png) | ![The four build steps: choose two donors, map their input embeddings, calibrate and fine-tune, run the three-way comparison](docs/assets/gated-embedding-fusion-try.png) |
| **93.3% example skip in pass 5.** The recorded 3B text SFT run used the ideas documented in Hajeri Trainer. | **Four steps and a three-way comparison.** Get a working model in under five days and track what it costs. |

<details>
<summary><strong>About the screens on this page</strong></summary>

Every number and quote on these cards is copied from this repository’s own `METHODOLOGY.md`, `RESULTS.md`, and the README: the gate formula, the recorded Hajeri 3B configuration table, the training readings table, the three gate-override excerpts, the pass times, and the size of the earlier MLP projection study. Nothing is measured or generated by the doc pages themselves; the refresh is not produced at run time.

</details>

## Why I built it

I lost a large checkpoint and had already paid for the compute that went into it. I wanted another way to build a model I controlled while learning from work that already existed. My first approach was to project donor MLP weights into a calibrated host. I published what happened across 17 iterations. The host performed worse on the probes I used. That led me to change where the donor information enters the model. [Capability Is Not in the Weights](https://zenodo.org/records/20446689)

## Model merging, distillation, and gated embedding fusion

Say you want to build a small model that explains science in clear English and Arabic. You know one model that handles science well and another that writes natural Arabic. What would you take from each one?

- **Model merging uses checkpoint weights.** If your science and Arabic models are compatible fine-tunes of the same base, you could combine their weights or fine-tuning updates into one checkpoint. [Model Soups](https://proceedings.mlr.press/v162/wortsman22a.html) · [TIES-Merging](https://arxiv.org/abs/2306.01708)
- **Knowledge distillation uses teacher predictions.** You could ask the teachers to explain concepts such as eclipses or gravity, then train a student using their predictions as targets. [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531)
- **Gated Embedding Fusion uses input embeddings.** You could map the science and Arabic donors’ embedding tables to your own vocabulary, blend the tables through a learned gate, and train your own transformer and output head on your data. Then ask the same question with each donor channel emphasized and with the learned blend to see how the answers change. [Build steps and configuration](METHODOLOGY.md)

## Try it with your own donors

Start with an architecture and tokenizer you design.

**Two donors, one decision maker.** I think of the donors as teachers or advisors. I chose two because a model trained around a single donor may find it easier to pick up that donor’s habits, good and bad. My hypothesis was that two different donors give the native model room to learn a way of responding that is its own. They need enough vocabulary overlap to work with your tokenizer and enough differences to make the combination worth trying.

1. Choose two donors with different behaviors and strengths. Check how much of your vocabulary you can map to each donor.
2. Bring their input embeddings into your model’s hidden space. Blend the two channels with a trainable gate and keep your own transformer and output head.
3. Calibrate the assembled model, then fine-tune it. Record what the gate and embeddings do across checkpoints.
4. Run the same prompts with donor A alone, donor B alone, and the learned blend. What did your model learn from the donors? What did it make its own?

The challenge is to get a working model in under five days and track what it costs. The timeline and compute spend depend on data preparation, donor and tokenizer alignment, calibration, fine-tuning, and hardware. Share your elapsed time, hardware, and which steps you included so others can compare their runs.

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

## License

This repository is licensed under the [MIT License](LICENSE). Keep the copyright and license notice in copies or substantial portions.
