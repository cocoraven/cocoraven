<!-- Repo: cocoraven/cocoraven (GitHub profile README). Public copy. -->

# Nandita Tomar

**Your preference data is lying to you.**

I am a software engineer in Bengaluru building in public on preference
learning and evaluation: how production systems select which pairs get
compared, compress *why* the winner won into one bit, and shift what users
prefer next. Then the model trained on that feedback gets graded on labels
the same system produced.

Select. Compress. Drift. Most of my work is making those three distortions
visible, measurable, and runnable.

## Start here

### [Where Bradley-Terry miscalibrates](https://github.com/cocoraven/bradley-terry-preference-miscalibration)

Two reproducible simulations, standard library only, fixed seed, runs in
under a second.

- **Reason-compressed cycles.** A beats B on price, B beats C on speed,
  C beats A on trust, each at 75%. A Bradley-Terry model, one scalar score
  per item, must predict roughly 50% for every pair. Mean calibration error
  0.250. Strong, structured preferences read as indifference because the
  label kept *who* won and dropped *why*.
- **Self-selected exposure.** Five items with known true strengths. The
  serving policy gives the prominent slot to weaker items 85% of the time.
  A naive fit compresses the true ranking to about half its spread (mean
  absolute strength error 0.368). Logging what was shown, and fitting it,
  recovers the strengths (error 0.006).

Synthetic and illustrative by design. The point is the mechanism, made
checkable in a few hundred lines, not an effect size for any real product.

## What I work on

- **Preference learning evals.** Calibration, exposure bias, and why
  held-out accuracy on same-policy labels can certify a broken model.
- **Agentic recommender systems.** Decision-time instrumentation: log the
  candidate set, the slate, the presentation, and the reason, or the
  feedback cannot be debiased later.
- **Feedback-aware retrieval.** Retrieval agents that answer with
  citations, abstain when evidence is thin, and record corrections as
  structured preference signals: what was shown, what won, and why.
- **Forward deployed engineering.** Working systems first, model upgrades
  behind eval gates, interfaces that stay stable while stand-ins become
  real models.

## How I build

One thesis, then a loop: artefact, write-up, demo, distribution, feedback,
next artefact. Code here runs offline where possible, uses fixed seeds,
states its limitations in the README, and labels synthetic data as
synthetic. If a number appears in a README, you can reproduce it.

## Skills

- **Preference learning and evals.** Bradley-Terry and scalar reward
  models, calibration, exposure and selection bias, offline-to-online
  evaluation, and designing logging so feedback can be debiased later.
- **Recommender and ML systems.** Ranking and slate construction,
  candidate generation, feedback loops, experimentation, and shipping
  model changes behind eval gates.
- **Agentic systems.** Retrieval agents, tool use, citation-grounded
  answers with abstention, structured feedback capture, and APIs and MCP
  style interfaces for agents.
- **Product engineering.** iOS and mobile background, backend services,
  APIs, and end-to-end features from interface to instrumentation.

## Stack

- **Languages:** Python, Swift, TypeScript and JavaScript, SQL
- **ML and data:** PyTorch, Hugging Face, scikit-learn, pandas, NumPy,
  evaluation harnesses with fixed seeds and reproducible runs
- **Backend and APIs:** REST APIs, service design, experimentation and
  logging pipelines
- **Mobile:** iOS, SwiftUI and UIKit
- **Tools:** Git, GitHub, Gradio, LaTeX, Linux

## Projects

- **[Bradley-Terry preference miscalibration](https://github.com/cocoraven/bradley-terry-preference-miscalibration)**
  Reproducible simulations showing how reason-compressed cycles and
  self-selected exposure miscalibrate scalar preference models.
  Standard library Python, fixed seed, results and limitations in the
  README.
- **[Preference feedback, synthetic dataset](https://huggingface.co/datasets/nanditatomar/preference-feedback-synthetic)**
  Synthetic pairwise preference data with known ground truth, built to
  test exposure-aware and reason-aware evaluation. Full schema,
  provenance, and limitations on the dataset card.
- **[Bradley-Terry miscalibration Space](https://huggingface.co/spaces/nanditatomar/bradley-terry-miscalibration)**
  Interactive version of the simulation: move the cycle strength and
  exposure sliders and watch calibration break and recover.
- **Feedback-aware retrieval, work area.** Retrieval agents that cite,
  abstain on thin evidence, and log corrections as structured
  preference signals. Building in this area; public artefacts will be
  linked here as they ship.

## Elsewhere

- Hugging Face: [@nanditatomar](https://huggingface.co/nanditatomar) -
  datasets, Spaces, and interactive versions of the artefacts here
- LinkedIn: [nandita-tomar](https://www.linkedin.com/in/nandita-tomar/)
- X: [@vyomaa_verse](https://x.com/vyomaa_verse)
- ORCID: [0009-0006-8355-7411](https://orcid.org/0009-0006-8355-7411)

## Now

Building the public artefact ladder around one question: when a system
chooses its own exam, what would honest evaluation look like? Interactive
demos, synthetic datasets with full provenance, and write-ups that link
back to runnable code.

---

*Preference data is not found. It is produced. Log the production, or the
model will learn the producer.*
