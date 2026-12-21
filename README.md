# Awesome PFN [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Prior-Data Fitted Networks (PFNs) learn from tasks sampled from a prior. At prediction time, a trained network uses examples in context to approximate a posterior predictive distribution.

**[Compare PFN priors](docs/priors.md)** — What does each simulator generate, what can the network observe, and which assumptions should you check? The guide covers prediction, [causal effects](docs/priors.md#causal-effects) and structured outputs.

[Read the foundational papers](#start-here) · [Find an implementation](#software) · [Suggest a resource](CONTRIBUTING.md)

## Contents

- [Start here](#start-here)
- [Prior design](#prior-design)
- [Statistical inference](#statistical-inference)
- [Tabular models](#tabular-models)
- [Architecture and efficiency](#architecture-and-efficiency)
- [Causal inference](#causal-inference)
- [Time series](#time-series)
- [Bayesian optimization](#bayesian-optimization)
- [Clustering and graphs](#clustering-and-graphs)
- [Scientific modeling](#scientific-modeling)
- [Benchmarks and evaluation](#benchmarks-and-evaluation)
- [Software](#software)

## Start here

For a short introduction, read the [PFN chapter of Tabular Foundation Models](https://tabularfoundationmodels.com/prior-data-fitted-networks). The papers below take you from the training objective to a working implementation.

Each paper appears once in the index. An arXiv label identifies the linked version and its first posting year.

- [Transformers Can Do Bayesian Inference](https://arxiv.org/abs/2112.10510) (ICLR 2022) - Introduces the PFN objective by masking targets in simulated datasets and predicting them from the remaining observations.
- [Statistical Foundations of Prior-Data Fitted Networks](https://proceedings.mlr.press/v202/nagler23a.html) (ICML 2023) - Gives a frequentist account of how a fixed network can improve as its input dataset grows.
- [TabPFN](https://arxiv.org/abs/2207.01848) (ICLR 2023) - Uses a prior that favors simple causal structures to train a classifier for small tables.
- [TabPFN v2](https://pmc.ncbi.nlm.nih.gov/articles/PMC11711098/) (Nature 2025) - Alternates attention across features and samples to handle classification and regression. [Classifier weights](https://huggingface.co/Prior-Labs/TabPFN-v2-clf) · [Regressor weights](https://huggingface.co/Prior-Labs/TabPFN-v2-reg)
- [nanoTabPFN](https://arxiv.org/abs/2511.03634) (arXiv 2025) - Pairs a compact implementation of the v2 architecture with a training loop over pregenerated tasks. [Code](https://github.com/automl/nanoTabPFN)

## Prior design

- [The Future of Bayesian Prediction Is Prior-Fitted](https://proceedings.mlr.press/v267/muller25d.html) (ICML 2025, position paper) - Examines when the ability to simulate tasks makes prior fitting a useful way to spend pretraining compute.
- [Mitra](https://proceedings.neurips.cc/paper_files/paper/2025/hash/177d68f4adef163b7b123b5c5adb3c60-Abstract-Conference.html) (NeurIPS 2025) - Studies how to select complementary synthetic generators for a mixture prior. [Classifier weights](https://huggingface.co/autogluon/mitra-classifier) · [Regressor weights](https://huggingface.co/autogluon/mitra-regressor)
- [Structured Priors](https://arxiv.org/abs/2611.04056) (arXiv 2026) - Formalizes how operations such as mixing and projection combine component priors.
- [Characterizing the Separability Gap in Prior-Data Fitted Networks](https://arxiv.org/abs/2610.14989) (arXiv 2026) - Shows when unlabeled query features carry information about the label mechanism, changing the target of Bayesian prediction.
- [PriorTune](https://arxiv.org/abs/2611.05141) (arXiv 2026) - Uses tasks sampled from PFN priors to select hyperparameter configurations for conventional tabular models.

## Statistical inference

- [Uncertainty Quantification for Prior-Data Fitted Networks Using Martingale Posteriors](https://arxiv.org/abs/2505.11325) (arXiv 2025) - Constructs uncertainty distributions for quantities such as conditional means and quantiles from a predictive model.
- [TabMGP](https://proceedings.mlr.press/v306/ng26a.html) (ICML 2026) - Uses TabPFN as a predictive rule to obtain martingale posteriors for parameters defined by a loss function. [Code](https://github.com/weiyaw/tabmgp)
- [Mechanistic Evidence for Spectral Structures in Prior-Data Fitted Networks](https://arxiv.org/abs/2601.21731) (arXiv 2026) - Probes hidden representations and decodes them into stationary kernels for Gaussian process regression.

## Tabular models

- [TabICL](https://proceedings.mlr.press/v267/qu25d.html) (ICML 2025) - Builds fixed-size row embeddings before applying an in-context transformer to large tables. [Code](https://github.com/soda-inria/tabicl)
- [TabPFN-2.5](https://arxiv.org/abs/2511.08667) (technical report, 2025) - Extends the training regime to tables with more rows and features and evaluates the model on TabArena.
- [TabICLv2](https://proceedings.mlr.press/v306/qu26a.html) (ICML 2026) - Uses ablations to study how the data generator, attention mechanism and optimizer affect performance.
- [TabPFN-3](https://arxiv.org/abs/2605.13986) (technical report, 2026) - Studies scaling to a million training rows and transfer to time series and relational data.
- [TabPFN-3.5](https://arxiv.org/abs/2609.17895) (technical report, 2026) - Evaluates grouped and temporal splits, mixed data types and the trade-off between inference time and accuracy.
- [TabPFN-4](https://priorlabs.ai/technical-reports/tabpfn-4-preview) (technical preview, 2026) - Prior Labs reports subquadratic inference scaling with row count and evaluates contexts of up to ten million rows. [Release notes](https://priorlabs.ai/blog-posts/tabpfn-4)
- [MultiModalPFN](https://arxiv.org/abs/2602.20223) (CVPR 2026) - Projects image and text representations into tokens that a tabular PFN can process. [Code](https://github.com/too-z/MultiModalPFN)

## Architecture and efficiency

- [TuneTables](https://proceedings.neurips.cc/paper_files/paper/2024/hash/97dc07f1253ab33ee514f395a82fa7cc-Abstract-Conference.html) (NeurIPS 2024) - Learns a short context that represents a larger training set through parameter-efficient tuning.
- [Chunked TabPFN](https://arxiv.org/abs/2509.00326) (arXiv 2025) - Computes attention in tiles to retain the full context without further training. [Code](https://github.com/mrsergazinov/chunk_tabpfn)
- [TabPFN-Wide](https://arxiv.org/abs/2510.06162) (arXiv 2025) - Continues pretraining for settings with thousands of features and few observations. [Code](https://github.com/not-a-feature/TabPFN-Wide)
- [EquiTabPFN](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5a66c7adffdbde9dd5e78820cbf6935c-Abstract-Conference.html) (NeurIPS 2025) - Designs the network so that permuting target labels permutes its predictions correspondingly.

## Causal inference

[Compare the assumptions behind causal PFNs](docs/priors.md#causal-effects) before choosing a model for observational data.

- [CausalPFN](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e3d3db07c1bfb63e1d0b998996de1d12-Abstract-Conference.html) (NeurIPS 2025) - Learns treatment effects from simulated observational studies that satisfy ignorability. [Code](https://github.com/vdblm/CausalPFN)
- [CausalFM](https://arxiv.org/abs/2506.10914) (ICLR 2026) - Constructs priors for back-door, front-door and instrumental-variable settings. [Code](https://github.com/yccm/CausalFM)
- [Frequentist Consistency of Prior-Data Fitted Networks for Causal Inference](https://proceedings.mlr.press/v306/melnychuk26a.html) (ICML 2026) - Studies persistent prior-induced bias in average treatment effects and proposes a one-step posterior correction. [Code](https://github.com/Valentyn1997/freq-cons-pfns)
- [Predict and Intervene](https://arxiv.org/abs/2612.22012) (arXiv 2026) - Isolates the contributions of interventional training, explicit intervention queries and experimental data to effect estimation. [Code and weights](https://github.com/andrijaster/IPFN)
- [Amortized Causal Discovery with Prior-Fitted Networks](https://arxiv.org/abs/2512.11840) (arXiv 2025) - Uses a PFN to estimate likelihoods for scoring candidate causal structures.

## Time series

- [ForecastPFN](https://proceedings.neurips.cc/paper_files/paper/2023/hash/0731f0e65559059eb9cd9d6f44ce2dd8-Abstract.html) (NeurIPS 2023) - Trains on synthetic series to forecast a new series from a short history.
- [LaT-PFN](https://arxiv.org/abs/2405.10093) (arXiv 2024) - Predicts in a learned latent space using related series as additional context. [Code](https://github.com/StijnVerdenius/Lat-PFN)
- [TabPFN-TS](https://arxiv.org/abs/2501.02945) (arXiv 2025) - Encodes time as features and applies a pretrained tabular regressor without time-series-specific pretraining. [Code](https://github.com/PriorLabs/tabpfn-time-series)
- [TempoPFN](https://arxiv.org/abs/2510.25502) (arXiv 2025) - Trains a linear recurrent network on synthetic series for long-horizon forecasting. [Code](https://github.com/automl/TempoPFN) · [Weights](https://huggingface.co/AutoML-org/TempoPFN)

## Bayesian optimization

- [PFNs4BO](https://proceedings.mlr.press/v202/muller23a.html) (ICML 2023) - Builds surrogate models from sampled functions and incorporates prior information about likely optima.
- [FT-PFN](https://proceedings.mlr.press/v235/rakotoarison24a.html) (ICML 2024) - Extrapolates partial learning curves to help decide which training runs to resume. [Code](https://github.com/automl/ifBO)
- [NSL-PFN](https://proceedings.mlr.press/v267/lee25q.html) (ICML 2025) - Samples synthetic scaling laws to estimate the uncertainty of extrapolations to larger compute budgets. [Code](https://github.com/DongWooLee-Eli/nslpfn)

## Clustering and graphs

- [Cluster-PFN](https://arxiv.org/abs/2510.24318) (arXiv 2025) - Infers cluster counts and assignments under a finite Gaussian mixture prior, including when entries are missing.
- [TabClustPFN](https://arxiv.org/abs/2601.21656) (arXiv 2026) - Separates cluster-count prediction from partition inference and uses a loss invariant to cluster numbering. [Code](https://github.com/Tianqi-Zhao/TabClustPFN)
- [GraphPFN](https://proceedings.mlr.press/v306/eremeev26a.html) (ICML 2026) - Samples attributed graphs and adds neighborhood aggregation to a tabular model for node prediction. [Code](https://github.com/yandex-research/graphpfn) · [Weights](https://huggingface.co/eremeev-d/graphpfn-1.3)

## Scientific modeling

- [DVA-PFN](https://arxiv.org/abs/2509.20950) (arXiv 2025) - Computes similarities from inputs and routes labels through attention values to approximate Gaussian process prediction. [Code](https://github.com/PSquare-Lab/DVA-PFN)
- [PDE-PFN](https://arxiv.org/abs/2610.13334) (arXiv 2026) - Learns to predict solution fields for partial differential equations from noisy approximate solutions.

## Benchmarks and evaluation

- [TabArena](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1697e3fb412da11dc9488249f9e7bbc9-Abstract-Datasets_and_Benchmarks_Track.html) (NeurIPS 2025) - Compares tabular models across tuning budgets and validation strategies. [Code](https://github.com/autogluon/tabarena)
- [BeyondArena](https://arxiv.org/abs/2606.30410) (arXiv 2026) - Extends evaluation to temporal and grouped splits, varying dimensionality and mixed feature types.
- [A Closer Look at TabPFN v2](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c57b3718381cb2bf9c1ccd63377f2448-Abstract-Conference.html) (NeurIPS 2025) - Probes how the model handles heterogeneous features and studies the representations it learns.
- [Realistic Evaluation of TabPFN v2 in Open Environments](https://arxiv.org/abs/2505.16226) (arXiv 2025) - Tests performance under distribution shifts and class imbalance.

## Software

For historical experiments, see the [original research code](docs/priors.md#original-research-code).

- [PFNs](https://github.com/SamuelGabriel/PFNs) - Define a task generator, train a PFN and inspect the resulting predictive distribution.
- [TabPFN](https://github.com/PriorLabs/TabPFN) - Run tabular classification and regression with the Prior Labs Python package.
- [TabPFN Extensions](https://github.com/PriorLabs/tabpfn-extensions) - Explore feature selection, explanations, data generation and outlier detection.

## Contributing

[Suggest a paper or report a correction](https://github.com/Erkennenden/awesome-pfn/issues/new/choose). The [selection criteria](CONTRIBUTING.md) explain how we check sources, merge versions and choose the starting papers.

For industry examples, see [Awesome TabPFN](https://github.com/PriorLabs/awesome-tabpfn). For a broader bibliography, see [Awesome Prior-Data Fitted Networks](https://github.com/Cloudy1225/Awesome-Prior-Data-Fitted-Networks).
