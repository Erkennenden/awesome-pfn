[← Awesome PFN](../README.md)

# What does a PFN learn from its prior?

A PFN trained on synthetic tables can predict a missing outcome. Estimating what would happen under an intervention asks a different question. To see the difference, compare **what the simulator samples**, **what the network sees** and **which quantity it predicts**.

[Prediction](#prediction) · [Causal effects](#causal-effects) · [Structured outputs](#structured-outputs) · [Evaluation checklist](#evaluation-checklist)

## Prediction

| Model | What the prior samples | How the model uses context | What to check |
| --- | --- | --- | --- |
| [Original PFN](https://arxiv.org/abs/2112.10510) | Functions from a chosen family, including Gaussian processes and Bayesian neural networks. | A transformer reads observed input–target pairs to predict a held-out target. | In a tractable case, how closely does the whole predictive distribution match exact inference under the same prior? |
| [TabPFN v2](https://pmc.ncbi.nlm.nih.gov/articles/PMC11711098/) | Tables generated from random causal graphs, mechanisms and feature types. | Cell representations exchange information along both axes of the table. | How much does accuracy change when observations are split by time or group? |
| [XPFN](https://arxiv.org/abs/2612.34571) | A causal model generates features, and a separately sampled response function supplies targets for feature subsets. | A regression model combines a baseline with learned Shapley attributions to form its prediction. | Do the attributions agree with Shapley values computed for the fitted predictor itself on held-out data? |
| [BrainPFN](https://arxiv.org/html/2611.06934v2) | Real functional connectivity matrices paired with noisy scores from linear, radial basis or Laplacian kernels. | A transformer uses labeled subjects to predict scores for new subjects from compressed connectivity features. | The released model expects the Schaefer atlas with 400 parcels. Does calibration hold across sites with the same preprocessing? |
| [PFNs4BO](https://proceedings.mlr.press/v202/muller23a.html) | Objective functions from Gaussian process or neural network priors, optionally with hints about optima. | A transformer turns previous evaluations into predictions at candidate points for Bayesian optimization. | Do the hints help when they are accurate, and what happens when they are wrong? |

**A useful comparison.** [Mitra](https://arxiv.org/abs/2510.21204) mixes several generators. [TabICLv2](https://proceedings.mlr.press/v306/qu26a.html) changes the data generator, architecture and optimizer. To isolate the contribution of the prior, look for experiments that vary the generator while keeping the backbone, training budget and evaluation procedure fixed. A comparison of final checkpoints alone leaves those effects entangled.

**How do predictions vary together?** [TabMGP](https://proceedings.mlr.press/v306/ng26a.html) simulates future rows one at a time. [Looking One Row Ahead](https://arxiv.org/html/2612.26375v1) estimates covariance by copying one input, sampling a label for it and measuring the change in predictions across rows. The identity is exact for a coherent Bayesian predictor. Does the fitted model simply copy labels on repeated inputs?

## Causal effects

Imagine two studies with identical column names. In one, treatment assignment depends only on measured baseline variables. In the other, an unmeasured factor affects both treatment and outcome. The same prediction interface can hide very different identification assumptions.

| Model | What the prior samples | How the model uses context | What to check |
| --- | --- | --- | --- |
| [CausalPFN](https://arxiv.org/html/2506.07918v1) | Observational studies generated under ignorability given measured covariates. | A transformer encodes covariates, treatment and outcome, then queries potential outcomes at treatment levels of interest. | Are the measured covariates sufficient for adjustment? Do both treatment groups cover the relevant covariate range? |
| [CausalFM](https://arxiv.org/html/2506.10914v3) | Structural causal models tailored to back-door, front-door or instrumental-variable identification. | A transformer with a Gaussian mixture output head models outcomes for a specified causal setting. | Which adjustment setting is justified, and which variables have the required roles? |
| [IPFN](https://arxiv.org/abs/2612.22012) | Paired factual and intervened observations from structural causal models. | Extends TabPFN-3.5 with intervention indicators, experimental-row flags and column information. | Compare the same weights with and without the intervention query. Give baselines the same experimental information. |
| [iPFN for network interference](https://arxiv.org/html/2612.30997v1) | Simulated network experiments vary graph structure, neighbor effects and individual responses. | A learned neighborhood encoder and a Gaussian coefficient prior let observed outcomes update direct and spillover effect estimates. | Is interference confined to immediate neighbors? Does the assignment policy support each exposure being compared? |

**Two ways to handle network interference.** [iPFN](https://arxiv.org/html/2612.30997v1) fixes the encoder at deployment and updates the posterior over coefficients. [TANI](https://arxiv.org/html/2612.18119v1) trains a graph encoder on the target network through a frozen TabPFN decoder. Their reported spillover effects also answer different questions.

| Study | Focal unit | What changes for its neighbors? |
| --- | --- | --- |
| [iPFN, §3.1](https://arxiv.org/html/2612.30997v1) | Treated | The synthetic experiments compare a strict majority treated with at most half treated, averaging over assignments within each group. |
| [TANI, §4.1](https://arxiv.org/html/2612.18119v1) | Untreated | Experiments 2–4 change the treatment probability from 0.2 to 0.7. |

With four neighbors, iPFN puts two treated neighbors in the low group and three in the high group. Under TANI's two policies, either count can occur. For a matched comparison, fix the focal treatment, the neighbor assignment policy and the outcomes each model can observe.

**Why the distinction matters.** For a given covariate profile, predicting an outcome among people who received a treatment can differ from predicting the outcome if that treatment were assigned. A causal graph used to synthesize training tables does not by itself identify the effect of a treatment in a new study.

**A calibration check.** Even when the causal question is identified, interval coverage needs its own evaluation. [Melnychuk et al.](https://proceedings.mlr.press/v306/melnychuk26a.html) analyze how prior-induced bias can persist in average treatment effect estimation and study a one-step posterior correction. Compare bias and empirical interval coverage across sample sizes.

## Structured outputs

| Model | What the prior samples | How the model uses context | What to check |
| --- | --- | --- | --- |
| [Cluster-PFN](https://arxiv.org/abs/2510.24318) | Unlabeled datasets drawn from finite Gaussian mixtures. | A transformer infers both the number of clusters and assignments. | Can the model recover non-Gaussian clusters? Does the metric ignore arbitrary label numbering? |
| [CR-PFN](https://arxiv.org/html/2612.36398v1) | Competing causes share baseline patterns, covariate effects and a latent risk factor. | A transformer reads observed times and event types, including a code for censoring. One distribution covers all time–cause pairs and the possibility of no event by the last bin. | The simulator assumes independent censoring given observed covariates. Does that hold in the target cohort? |
| [GraphPFN](https://proceedings.mlr.press/v306/eremeev26a.html) | Graphs from multilevel block models and preferential attachment, with attributes from graph-aware causal models. | A tabular backbone aggregates neighborhood information to make node predictions. | Which edges and unlabeled nodes are visible during inference? Does the result transfer to new graphs? |
| [NeoGFM](https://arxiv.org/html/2612.25112v1) | A structural causal model links node features, targets and graph topology in static undirected graphs. | Neighborhood attention lets one transformer handle both node and link tasks. | The training prior excludes directed and temporal graphs. How does performance change when edge direction or timing matters? |
| [MosaicPFN](https://arxiv.org/html/2612.28765v2) | Interacting objects with discrete states, actions and observations. | A Bayesian filter handles known rules. A relational transformer fills missing probability tables from partial traces. | Can the same local rule describe the object after its neighbors change? The tables have bounded, discrete inputs. |
| [PDE-PFN](https://arxiv.org/abs/2610.13334) | Approximate solution fields produced by physics-informed neural networks. | A transformer uses self-attention and cross-attention to predict a solution field at query locations. | How sensitive is the model to systematic errors in its approximate training solutions? |

**How much does the joint output help?** [CR-PFN](https://arxiv.org/html/2612.36398v1) had a lower integrated Brier score than cause-specific Cox regression on 10 of 12 held-out datasets. The mean difference was not significant at the 5% level in a paired t-test. To isolate the output design, how would a separate model for each cause perform with the same prior, backbone and training budget?

**How noisy is the training signal?** CR-PFN reports lower gradient variance per task when it uses exact event probabilities as targets. In a different setting, [The Supervision Ladder](https://arxiv.org/html/2612.28081v1) finds that averaging over the final noise draw in nanoTabPFN reduces gradient variance per query but increases it for the table average. Check both quantities on the same tables at fixed weights.

## Evaluation checklist

The questions above are proposed checks. They do not imply that each paper ran every experiment.

1. **Define the target.** Specify the predicted quantity, uncertainty measure and unit of analysis before comparing methods.
2. **Inventory the inputs.** List labels, query features, related series, graph edges and experimental flags supplied to each method. [The separability gap](https://arxiv.org/abs/2610.14989) explains why even unlabeled features can change a PFN prediction.
3. **Separate kinds of shift.** Report new samples from familiar generators separately from new generators and real-world tasks. [BeyondArena](https://arxiv.org/abs/2606.30410) provides temporal and grouped splits.
4. **Match the budget.** Record model version, preprocessing, tuning, ensemble size and inference time. [TabArena](https://arxiv.org/abs/2506.16791) illustrates how validation and ensembling change comparisons.
5. **Check the failure mode.** Choose a test that can expose the assumption in question. Examples include changing treatment overlap, perturbing a prior hint or withholding entire graphs.

## Original research code

These repositories preserve paper implementations. Their maintenance status matters if you plan to build on them.

- [Transformers Can Do Bayesian Inference](https://github.com/automl/TransformersCanDoBayesianInference) - The authors direct new projects to the [PFNs library](https://github.com/SamuelGabriel/PFNs).
- [PFNs4BO](https://github.com/automl/PFNs4BO) - The original models and experiments remain available. The authors have stopped active maintenance.
- [ForecastPFN](https://github.com/abacusai/ForecastPFN) - Archived implementation of the forecasting paper.
