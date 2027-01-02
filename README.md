# Awesome PFN [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Prior-Data Fitted Networks (PFNs) learn from tasks sampled from a prior. At prediction time, a trained network uses examples in context to approximate a posterior predictive distribution.

**[Reading paths](docs/reading.md)** · [Compare PFN priors](docs/priors.md) · [Suggest a paper](https://github.com/Erkennenden/awesome-pfn/issues/new?template=suggest.yml)

| Goal                        | Start with                                                                                      |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| Build a small PFN           | [Trace one simulated task from generator to prediction](docs/reading.md#build-a-pfn)            |
| Design a training prior     | [Separate the effects of the generator and the training target](docs/reading.md#design-a-prior) |
| Estimate a treatment effect | [Check identification and define the intervention](docs/reading.md#estimate-a-causal-effect)    |
| Evaluate a model            | [Choose a split that matches how the model will be used](docs/reading.md#evaluate-transfer)     |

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
- [Tabular Foundation Models as Statistical Estimators](https://github.com/PinjunD/Tabular-Foundation-Models-as-Statistical-Estimators/blob/main/pretrain/function_approximation/report/README.md) (experiment report in Chinese, 2027) - Uses one training seed to compare a TabICLv2 model trained on a mixture of function families with an ensemble of specialists under Gaussian and Cauchy label noise. [Code and weights](https://github.com/PinjunD/Tabular-Foundation-Models-as-Statistical-Estimators)
- [Structured Priors](https://arxiv.org/abs/2611.04056) (arXiv 2026) - Formalizes how operations such as mixing and projection combine component priors.
- [The Supervision Ladder for Tabular Foundation Models](https://arxiv.org/abs/2612.28081) (arXiv 2026) - Shows how averaging over hidden simulator variables can reduce gradient variance for each query while increasing it for the whole table.
- [Characterizing the Separability Gap in Prior-Data Fitted Networks](https://arxiv.org/abs/2610.14989) (arXiv 2026) - Shows when unlabeled query features carry information about the label mechanism, changing the target of Bayesian prediction.
- [Robustness from the Prior](https://arxiv.org/abs/2612.12150) (arXiv 2026) - Continues pretraining with corrupted context rows and clean query targets, then measures the trade-off between robustness and clean-data accuracy.
- [CellPFN](https://arxiv.org/abs/2612.40854) (arXiv 2026) - Estimates the probability that each numeric cell is corrupted and tests how well it detects error types omitted from its training prior. [Code](https://github.com/JLuengo/CellPFN) · [Weights](https://github.com/JLuengo/CellPFN/releases/tag/v1.0)
- [PriorTune](https://arxiv.org/abs/2611.05141) (arXiv 2026) - Uses tasks sampled from PFN priors to select hyperparameter configurations for conventional tabular models.

## Statistical inference

- [Uncertainty Quantification for Prior-Data Fitted Networks Using Martingale Posteriors](https://arxiv.org/abs/2505.11325) (arXiv 2025) - Constructs uncertainty distributions for quantities such as conditional means and quantiles from a predictive model.
- [TabMGP](https://proceedings.mlr.press/v306/ng26a.html) (ICML 2026) - Uses TabPFN as a predictive rule to obtain martingale posteriors for parameters defined by a loss function. [Code](https://github.com/weiyaw/tabmgp)
- [Looking One Row Ahead](https://arxiv.org/abs/2612.26375) (arXiv 2026) - Estimates the posterior covariance of the regression function from the change in predictions after appending a row with a label sampled from the model.
- [PFN-TS](https://arxiv.org/abs/2605.10137) (arXiv 2026) - Estimates uncertainty in mean rewards for Thompson sampling by comparing PFN predictions at geometrically spaced points in the reward history.
- [EpICL](https://arxiv.org/abs/2612.04473) (arXiv 2026) - Uses a warped Student-t process to model uncertainty about the conditional outcome distribution and dependence across predictions. [Code](https://github.com/ElSacho/EpICL) · [Amortized copula in v0.2.0](https://github.com/ElSacho/EpICL/blob/116c9c56b8a6967d7d736c54a539cd3f5286653a/README.md#models)
- [SCC-TFM](https://arxiv.org/abs/2612.50672) (arXiv 2026) - Fits a copula to the observed context to combine marginal predictions from TabPFN or TabICL, then uses conformal calibration to construct joint prediction regions.
- [WeightedPFN](https://arxiv.org/abs/2611.29789) (arXiv 2026) - Combines weighted attention and a normalized weighted loss to learn from samples with unequal weights. [Code](https://github.com/xiajunwen1007/WeightedPFN) · [Gated weights](https://huggingface.co/xiajunwen/WeightedPFN)
- [Debiased Prior-Data Fitted Networks for Amortized Bayesian Semi-Parametric Inference](https://arxiv.org/abs/2610.28314) (arXiv 2026) - Uses efficient influence functions to correct training labels or adjust the prior when estimating means and weighted average treatment effects.
- [CR-PFN](https://arxiv.org/abs/2612.36398) (arXiv 2026) - Predicts cumulative incidence for competing risks from censored observations by modeling the time and cause of the first event jointly.
- [MCDA-PFN](https://arxiv.org/abs/2612.45468) (arXiv 2026) - Learns from simulated pairwise choices to estimate posterior probabilities for six decision rules and distributions over their parameters. [Code](https://gitlab.ulb.be/smg/mcda-pfn) · [Weights](https://gitlab.ulb.be/-/project/5911/uploads/968900d87338431c7c3558b6d4f44646/mcda_pfn_v1.pt)
- [Mechanistic Evidence for Spectral Structures in Prior-Data Fitted Networks](https://arxiv.org/abs/2601.21731) (arXiv 2026) - Probes hidden representations and decodes them into stationary kernels for Gaussian process regression.
- [Understanding Tabular Foundation Model via Operator Learning](https://arxiv.org/abs/2612.44279) (arXiv 2026) - Derives prediction error bounds for TabPFN-style transformers when tasks share a spectral structure.
- [Tabular Foundation Models for Regression: A Statistical Analysis of Comparative Prediction Risk](https://arxiv.org/abs/2612.46775) (arXiv 2026) - Separates prior mismatch from errors in approximating the posterior mean to derive when a PFN has lower prediction risk than conventional regressors.

## Tabular models

- [TabICL](https://proceedings.mlr.press/v267/qu25d.html) (ICML 2025) - Builds fixed-size row embeddings before applying an in-context transformer to large tables. [Code](https://github.com/soda-inria/tabicl)
- [TabPFN-2.5](https://arxiv.org/abs/2511.08667) (technical report, 2025) - Extends the training regime to tables with more rows and features and evaluates the model on TabArena. [Non-commercial weights](https://huggingface.co/Prior-Labs/tabpfn_2_5)
- [TabICLv2](https://proceedings.mlr.press/v306/qu26a.html) (ICML 2026) - Uses ablations to study how the data generator, attention mechanism and optimizer affect performance.
- [TabPFN-3](https://arxiv.org/abs/2605.13986) (technical report, 2026) - Studies scaling to a million training rows and transfer to time series and relational data. [Non-commercial weights](https://huggingface.co/Prior-Labs/tabpfn_3)
- [TabPFN-3.5](https://arxiv.org/abs/2609.17895) (technical report, 2026) - Evaluates grouped and temporal splits, mixed data types and the trade-off between inference time and accuracy. [Non-commercial weights](https://huggingface.co/Prior-Labs/tabpfn_3_5)
- [TabPFN-4](https://priorlabs.ai/technical-reports/tabpfn-4-preview) (technical preview, 2026) - Prior Labs reports subquadratic inference scaling with row count and evaluates contexts of up to ten million rows. [Release notes](https://priorlabs.ai/blog-posts/tabpfn-4)
- [MultiModalPFN](https://arxiv.org/abs/2602.20223) (CVPR 2026) - Projects image and text representations into tokens that a tabular PFN can process. [Code](https://github.com/too-z/MultiModalPFN)
- [MMView](https://arxiv.org/abs/2612.40043) (arXiv 2026) - Distributes image and text embeddings from frozen layers and fine-tuned adapters across ensemble members in TabPFN-3.5 and TabICLv2. [Code and results](https://github.com/yandex-research/mmview)
- [XPFN](https://arxiv.org/abs/2612.34571) (arXiv 2026) - Queries synthetic response functions on subsets of features to teach a regressor to predict outcomes and estimate Shapley values in one pass. [Code](https://github.com/ruid7181/XPFN)
- [TFM-fANOVA](https://arxiv.org/abs/2612.49434) (arXiv 2026) - Uses a frozen Kumo Small model to fit main effects and pairwise interactions, yielding a regression model with exact Shapley values.
- [Strategic Prior-Data Fitted Network (SPN)](https://proceedings.mlr.press/v306/lv26g.html) (ICML 2026) - Adapts a frozen TabPFN by pairing each context row with a simulated best response to a deployed decision rule. [Code](https://github.com/lvxinpeng1/SPN)
- [DefectPFN](https://arxiv.org/abs/2612.32068) (arXiv 2026) - Trains on synthetic project pairs and selects a source project with overlapping software metrics to predict defects in an unlabeled project.
- [ZEN and FOCUS](https://arxiv.org/abs/2610.06693) (arXiv 2026) - ZEN scores anomalies by nearest-neighbor distances in frozen TabPFN embeddings, and FOCUS downweights suspected outliers when fine-tuning the model. [Code](https://github.com/Maximilianb1/zen-focus-tabular-anomaly-detection)
- [TFM-Rank](https://arxiv.org/abs/2612.46070) (arXiv 2026) - Reuses a compressed context across similar search queries and trains a shared adapter on pairwise preferences to refine a frozen TabPFN’s relevance scores. [Code](https://github.com/Stephen-SMJ/TFM-Rank)

## Architecture and efficiency

- [TuneTables](https://proceedings.neurips.cc/paper_files/paper/2024/hash/97dc07f1253ab33ee514f395a82fa7cc-Abstract-Conference.html) (NeurIPS 2024) - Learns a short context that represents a larger training set through parameter-efficient tuning.
- [PICS](https://arxiv.org/abs/2612.35368) (arXiv 2026) - Optimizes a small synthetic table using class probabilities, then tests whether different frozen classifiers can reuse that context. [Code](https://github.com/oroelipas/PICS)
- [CoCoTab](https://arxiv.org/abs/2612.34981) (arXiv 2026) - Fine-tunes TabPFN-3 and TabICLv2 using learned attention biases for column pairs and a hypergraph of related columns identified by a language model.
- [Chunked TabPFN](https://arxiv.org/abs/2509.00326) (arXiv 2025) - Computes attention in tiles to retain the full context without further training. [Code](https://github.com/mrsergazinov/chunk_tabpfn)
- [Rondo](https://arxiv.org/abs/2612.42556) (arXiv 2026) - Compresses pretrained tabular transformers by reusing a block of layers in a loop and learning to rescale its output before the final layers.
- [FirePFN](https://arxiv.org/abs/2612.05628) (arXiv 2026) - Combines state-space and linear attention layers to process the training context at a cost that scales linearly with its row count. [Code](https://github.com/LUH-AI/FirePFN) · [Regression support in v0.0.5](https://github.com/LUH-AI/FirePFN/releases/tag/v0.0.5)
- [TabPFN-Wide](https://arxiv.org/abs/2510.06162) (arXiv 2025) - Continues pretraining for settings with thousands of features and few observations. [Code](https://github.com/not-a-feature/TabPFN-Wide)
- [EquiTabPFN](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5a66c7adffdbde9dd5e78820cbf6935c-Abstract-Conference.html) (NeurIPS 2025) - Designs the network so that permuting target labels permutes its predictions correspondingly.
- [OrbitTune](https://arxiv.org/abs/2612.46040) (arXiv 2026) - Fine-tunes TabPFN and LimiX on equivalent encodings of features and labels, mapping predictions back to the original encoding before computing the loss.
- [DrTab](https://arxiv.org/abs/2612.47794) (technical report, 2026) - Rotates held-out rows to decide when to stop tuning low-rank adapters or keep the frozen model, then uses the full table at prediction time.

## Causal inference

[Compare the assumptions behind causal PFNs](docs/priors.md#causal-effects) before choosing a model for observational data.

- [CausalPFN](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e3d3db07c1bfb63e1d0b998996de1d12-Abstract-Conference.html) (NeurIPS 2025) - Learns treatment effects from simulated observational studies that satisfy ignorability. [Code](https://github.com/vdblm/CausalPFN)
- [CausalFM](https://arxiv.org/abs/2506.10914) (ICLR 2026) - Constructs priors for back-door, front-door and instrumental-variable settings. [Code](https://github.com/yccm/CausalFM)
- [Amortizing Causal Sensitivity Analysis via Prior Data-Fitted Networks](https://arxiv.org/abs/2605.10590) (arXiv 2026) - Predicts bounds on causal effects from observational data and a specified limit on the strength of unobserved confounding. [Training and evaluation code](https://github.com/EmilJavurek/Amortizing-Causal-Sensitivity-Analysis-via-PFNs)
- [Frequentist Consistency of Prior-Data Fitted Networks for Causal Inference](https://proceedings.mlr.press/v306/melnychuk26a.html) (ICML 2026) - Studies persistent prior-induced bias in average treatment effects and proposes a one-step posterior correction. [Code](https://github.com/Valentyn1997/freq-cons-pfns)
- [ITFM](https://arxiv.org/abs/2612.41970) (arXiv 2026) - Uses inverse propensity weights to sample context rows within each treatment arm for effect estimation with frozen TabPFN and TabICL models.
- [On Candidate-Specific Bias for ATE Estimator Selection](https://arxiv.org/abs/2612.49988) (arXiv 2026) - Uses CausalPFN predictions to estimate each candidate’s bias and compares the resulting choices with those based on a reference effect or simulated data.
- [Predict and Intervene](https://arxiv.org/abs/2612.22012) (arXiv 2026) - Isolates the contributions of interventional training, explicit intervention queries and experimental data to effect estimation. [Code and weights](https://github.com/andrijaster/IPFN)
- [ULoC](https://arxiv.org/abs/2612.27545) (arXiv 2026) - Pairs each counterfactual query with the same unit’s observed record in a PFN that also answers observational and interventional queries. [Code and weights (paper version v1.0.0)](https://huggingface.co/liminalplanes/uloc)
- [iPFN for network interference](https://arxiv.org/abs/2612.30997) (arXiv 2026) - Learns from simulated network experiments to estimate direct, spillover and total treatment effects for individuals and populations.
- [TANI](https://arxiv.org/abs/2612.18119) (arXiv 2026) - Fits a graph encoder on the target network while keeping the TabPFN outcome model frozen to estimate own and peer treatment effects.
- [Amortized Causal Discovery with Prior-Fitted Networks](https://arxiv.org/abs/2512.11840) (arXiv 2025) - Uses a PFN to estimate likelihoods for scoring candidate causal structures.

## Time series

- [ForecastPFN](https://proceedings.neurips.cc/paper_files/paper/2023/hash/0731f0e65559059eb9cd9d6f44ce2dd8-Abstract.html) (NeurIPS 2023) - Trains on synthetic series to forecast a new series from a short history.
- [LaT-PFN](https://arxiv.org/abs/2405.10093) (arXiv 2024) - Predicts in a learned latent space using related series as additional context. [Code](https://github.com/StijnVerdenius/Lat-PFN)
- [TabPFN-TS](https://arxiv.org/abs/2501.02945) (TMLR 2026) - Turns forecasting into tabular regression with time features and tests how covariates and the choice of backbone affect forecasts. [Code](https://github.com/PriorLabs/tabpfn-time-series)
- [RocketPFN](https://arxiv.org/abs/2606.21786) (TMLR 2026) - Compares random convolutional features with pretrained time series embeddings while keeping TabPFN as the classifier.
- [TempoPFN](https://arxiv.org/abs/2510.25502) (NeurIPS 2026) - Trains a linear recurrent network on synthetic series for long-horizon forecasting. [Code](https://github.com/automl/TempoPFN) · [Weights](https://huggingface.co/AutoML-org/TempoPFN)
- [TS-ICL v2](https://arxiv.org/abs/2612.13610) (technical report, 2026) - Samples covariates from causal graphs and trains an in-context regressor to forecast and impute time series at arbitrary timestamps. [Code](https://github.com/EDF-Lab/ts-icl) · [Non-commercial weights](https://huggingface.co/taharnbl/TS-ICL)
- [CausalTimePrior](https://arxiv.org/abs/2603.11090) (TSALM Workshop at ICLR 2026) - Generates paired observational and interventional series from temporal causal models for training and evaluating PFNs. [Code](https://github.com/thummd/CausalTimePrior) · [Checkpoint and test set](https://huggingface.co/thummd/causal-time-prior-pfn)
- [MTS-CFM](https://arxiv.org/abs/2612.05159) (arXiv 2026) - Forecasts outcomes and time-varying covariates together under a planned treatment sequence using a prior over temporal causal models.
- [Tabular Foundation Models for Time Series Segmentation](https://arxiv.org/abs/2612.34534) (NeSy-FM Workshop at AAAI 2027) - Combines TabPFN-3.5 predictions on sliding windows with a Viterbi decoder that penalizes label changes along a subsurface profile.

## Bayesian optimization

- [PFNs4BO](https://proceedings.mlr.press/v202/muller23a.html) (ICML 2023) - Builds surrogate models from sampled functions and incorporates prior information about likely optima.
- [MTPFN](https://openreview.net/forum?id=Ge3wbgb2Vi) (SPIGM Workshop at NeurIPS 2025) - Trains a surrogate on mixtures of related and unrelated tasks to limit negative transfer from past optimization runs. [Training code](https://github.com/yucenli/mtpfn)
- [TIPBO](https://arxiv.org/abs/2612.14220) (arXiv 2026) - Uses TabPFN predictions and input gradients to set the prior mean and length scales of a Gaussian process for high-dimensional optimization.
- [Order or Not](https://arxiv.org/abs/2612.37870) (arXiv 2026) - Compares frozen TabPFN and Gaussian process surrogates across 33 problems, varying the search strategy and distinguishing ordered levels from unordered categories. [Code](https://github.com/chrishat310/order-or-not)
- [FT-PFN](https://proceedings.mlr.press/v235/rakotoarison24a.html) (ICML 2024) - Extrapolates partial learning curves to help decide which training runs to resume. [Code](https://github.com/automl/ifBO)
- [NSL-PFN](https://proceedings.mlr.press/v267/lee25q.html) (ICML 2025) - Samples synthetic scaling laws to estimate the uncertainty of extrapolations to larger compute budgets. [Code](https://github.com/DongWooLee-Eli/nslpfn)

## Clustering and graphs

- [Cluster-PFN](https://arxiv.org/abs/2510.24318) (arXiv 2025) - Infers cluster counts and assignments under a finite Gaussian mixture prior, including when entries are missing. [Code and checkpoints](https://github.com/pbhaskaran/Cluster-PFN)
- [TabClustPFN](https://arxiv.org/abs/2601.21656) (NeurIPS 2026) - Separates cluster-count prediction from partition inference and uses a loss invariant to cluster numbering. [Code](https://github.com/Tianqi-Zhao/TabClustPFN)
- [GraphPFN](https://proceedings.mlr.press/v306/eremeev26a.html) (ICML 2026) - Samples attributed graphs and adds neighborhood aggregation to a tabular model for node prediction. [Code](https://github.com/yandex-research/graphpfn) · [Weights](https://huggingface.co/eremeev-d/graphpfn-1.3)
- [GadrPFN](https://arxiv.org/abs/2612.47843) (arXiv 2026) - Generates node features by simulating advection, diffusion and reaction on random graphs so neighboring nodes can develop similar or contrasting features.
- [Looped NodePFN](https://arxiv.org/abs/2612.45524) (arXiv 2026) - Repeats one block for node classification and selects the depth for each graph by scoring predictions on held-out labeled nodes.
- [NeoGFM](https://arxiv.org/abs/2612.25112) (arXiv 2026) - Trains a transformer with neighborhood attention on synthetic graphs for node classification, node regression and link prediction. [Code](https://github.com/neo4j/graph-foundation-models) · [Weights](https://huggingface.co/neo4j/NeoGFM)
- [MosaicPFN](https://arxiv.org/abs/2612.28765) (arXiv 2026) - Infers missing transition and observation probabilities from partial interaction traces so a solver can reuse the same local rules in a new object graph. [Interactive examples](https://hkbu-knowcomp.github.io/MosaicPFN/)

## Scientific modeling

- [DVA-PFN](https://arxiv.org/abs/2509.20950) (arXiv 2025) - Computes similarities from inputs and routes labels through attention values to approximate Gaussian process prediction. [Code](https://github.com/PSquare-Lab/DVA-PFN)
- [PDE-PFN](https://arxiv.org/abs/2610.13334) (NeurIPS 2026) - Learns to predict solution fields for partial differential equations from noisy approximate solutions.
- [MixSIARPFN](https://arxiv.org/abs/2611.38583) (arXiv 2026) - Trains transformers on simulations from stable isotope mixing models and compares their posterior estimates of source proportions with MCMC. [R package](https://github.com/andrewcparnell/MixSIARPFN)
- [BrainPFN](https://arxiv.org/abs/2611.06934) (arXiv 2026) - Pairs real brain connectivity matrices with synthetic scores from sampled kernel functions to predict behavior in new cohorts. [Code](https://github.com/carloalbertobarbano/BrainPFN)

## Benchmarks and evaluation

- [TabArena](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1697e3fb412da11dc9488249f9e7bbc9-Abstract-Datasets_and_Benchmarks_Track.html) (NeurIPS 2025) - Compares tabular models across tuning budgets and validation strategies. [Code](https://github.com/autogluon/tabarena)
- [BeyondArena](https://arxiv.org/abs/2606.30410) (NeurIPS 2026) - Compares 11 models across 142 datasets with random, temporal or grouped splits. [Examples](https://github.com/autogluon/tabarena/tree/main/examples/beyondarena) · [Datasets](https://huggingface.co/datasets/TabArena/BeyondArena)
- [tabrun](https://arxiv.org/abs/2612.48398) (arXiv 2026) - Measures how long a classifier trained on synthetic tables takes to match CatBoost’s aggregate error across 98 BeyondArena tasks. [Code and training records](https://github.com/m-herre/tabrun)
- [ScAn-Bench-TFM](https://arxiv.org/abs/2612.47552) (arXiv 2026) - Fits a surrogate to 3,288 nanoTabPFN training configurations to study how model size, synthetic table dimensions and optimizer settings should scale with compute.
- [A Closer Look at TabPFN v2](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c57b3718381cb2bf9c1ccd63377f2448-Abstract-Conference.html) (NeurIPS 2025) - Probes how the model handles heterogeneous features and studies the representations it learns.
- [Realistic Evaluation of TabPFN v2 in Open Environments](https://arxiv.org/abs/2505.16226) (arXiv 2025) - Tests performance under distribution shifts and class imbalance.
- [When to Trust a PFN](https://arxiv.org/abs/2611.34767) (NeurIPS 2026) - Uses a labeled reference set to detect harmful shifts in unlabeled batches by testing how readily a decoder can disagree with its own predictions. [CALD implementation for nanoTabICLv2](https://github.com/teivng/cald)
- [TabVeto](https://arxiv.org/abs/2612.46917) (arXiv 2026) - Uses a second TabPFN on complete columns to flag reversals in the link between missingness and class labels without seeing test labels.
- [Rethinking Tabular Foundation Models On Data Streams](https://arxiv.org/abs/2610.05352) (arXiv 2026) - Evaluates context selection, prediction latency and recovery from drift for TabPFN and other classifiers on 12 data streams.
- [When Does Fine-Tuning Help Tabular Foundation Models?](https://arxiv.org/abs/2612.31665) (arXiv 2026) - Compares eight models with and without supervised fine-tuning across 55 datasets and identifies tasks where updating the weights hurts performance. [Code and results](https://github.com/hujuDev/tfm-finetuning)
- [Beyond Oracle Headroom](https://arxiv.org/abs/2612.43553) (arXiv 2026) - Tests whether choosing a context for each query beats using a fixed retrieval rule or averaging predictions across the same candidate contexts. [Analysis code and aggregate results](https://github.com/alexwilliamclerk/beyond-oracle-headroom) · [Interactive demo with synthetic data](https://alexwilliamclerk.github.io/beyond-oracle-headroom/#lab)
- [LUCoS](https://arxiv.org/abs/2605.27254) (arXiv 2026) - Selects diverse rows to label using TabClustPFN embeddings and tests how much of the gain over random selection comes from covering more classes. [Code](https://github.com/ari-dasci/S-LUCoS)

## Software

For historical experiments, see the [original research code](docs/priors.md#original-research-code).

- [PFNs](https://github.com/SamuelGabriel/PFNs) - Define a task generator, train a PFN and inspect the resulting predictive distribution.
- [TFM-Playground](https://github.com/automl/TFM-Playground) - Pair nanoTabPFN and TabICL architectures with different synthetic data generators in a shared pretraining and evaluation pipeline.
- [TabKit](https://github.com/LAMDA-Tabular/TabKit) - Compare predictive performance, fit time and inference time for independent implementations of TabPFN, TabICL and FirePFN on the same [TabArena-Lite splits](https://github.com/LAMDA-Tabular/TabKit/blob/main/benchmarks/tabarena/README.md#tabarena-lite-results).
- [TabPFN](https://github.com/PriorLabs/TabPFN) - Run tabular classification and regression with the Prior Labs Python package and inspect [how test rows attend to training rows](https://github.com/PriorLabs/TabPFN/releases/tag/v10.5.0) in v3 and v3.5. [Example notebook](https://github.com/PriorLabs/tabpfn-cookbook/blob/main/notebooks/decoder_readout.ipynb)
- [TabPFN Extensions](https://github.com/PriorLabs/tabpfn-extensions) - Explore feature selection, explanations, data generation and outlier detection.

## Contributing

[Report a correction](https://github.com/Erkennenden/awesome-pfn/issues/new?template=correction.yml) or [review the selection criteria](CONTRIBUTING.md). For a paper suggestion, tell us what it adds over the closest entry and point to a section or figure that supports it.

## Related Lists

For industry examples, see [Awesome TabPFN](https://github.com/PriorLabs/awesome-tabpfn). For a broader bibliography, see [Awesome Prior-Data Fitted Networks](https://github.com/Cloudy1225/Awesome-Prior-Data-Fitted-Networks).
