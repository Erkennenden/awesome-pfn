[← Awesome PFN](../README.md) · [Compare priors](priors.md)

# Reading paths for PFN research

Each path ends with a question you can use to design an experiment or review a paper. Use these questions as proposed checks when comparing papers.

[Build a PFN](#build-a-pfn) · [Design a prior](#design-a-prior) · [Estimate a causal effect](#estimate-a-causal-effect) · [Evaluate transfer](#evaluate-transfer)

## Build a PFN

**What does the model learn before it sees your dataset?**

1. Start with [Transformers Can Do Bayesian Inference](https://arxiv.org/abs/2112.10510). Follow one sampled function through the construction of a context and a query. Which values are hidden from the network when it predicts the query label?
2. Read [Statistical Foundations of Prior-Data Fitted Networks](https://proceedings.mlr.press/v202/nagler23a.html) for a second view of the same prediction. Keep the weights fixed and ask how the prediction changes as more observations enter the context.
3. Open [nanoTabPFN](https://github.com/automl/nanoTabPFN). Locate the split between context and query rows, then trace which labels reach the model and which reach the loss.

**Try it on paper.** Draw three labeled points and a fourth point with only its input visible. If the fourth label changes, which quantities should change before and after the training update?

## Design a prior

**Which part of the simulation taught the model a useful rule?**

1. [Mitra](https://proceedings.neurips.cc/paper_files/paper/2025/hash/177d68f4adef163b7b123b5c5adb3c60-Abstract-Conference.html) studies mixtures of synthetic generators. Identify the kinds of tasks each component adds.
2. [The separability gap](https://arxiv.org/abs/2610.14989) asks when the features of unlabeled queries reveal information about the label mechanism. Check whether the generator samples those features and the mechanism independently.
3. [The Supervision Ladder](https://arxiv.org/abs/2612.28081) varies what the simulator reveals through the target. Compare the variance of one query's gradient with that of the average gradient across the table.

**Design a control.** Keep the backbone, context size and training budget fixed. Compare two generators with the same target, then two targets with the same generator. Which comparison would support a claim about the prior?

## Estimate a causal effect

**What must you know about treatment assignment?**

1. Read [CausalPFN](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e3d3db07c1bfb63e1d0b998996de1d12-Abstract-Conference.html) for adjustment using measured covariates. List the variables observed before treatment and the common causes they might miss.
2. Compare [CausalFM](https://arxiv.org/abs/2506.10914). Draw the causal graph for your study. Which assumptions support a back-door, front-door or instrumental-variable analysis?
3. [Frequentist Consistency of PFNs for Causal Inference](https://proceedings.mlr.press/v306/melnychuk26a.html) examines bias in average treatment effects. Check how bias and interval coverage change as the sample grows.

**If neighbors matter.** Use the [network interference comparison](priors.md#causal-effects) to specify whose treatment changes, whose outcome is measured and what happens to the neighbors. Would two papers reporting a spillover effect estimate the same quantity in your study?

## Evaluate transfer

**What will be unfamiliar at prediction time?**

1. Use [TabArena](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1697e3fb412da11dc9488249f9e7bbc9-Abstract-Datasets_and_Benchmarks_Track.html) to identify what each method can spend on validation, tuning and ensembling.
2. [BeyondArena](https://arxiv.org/abs/2606.30410) adds grouped and temporal splits. For repeated observations from several hospitals, holding out a hospital tests a new site. Holding out later visits tests future predictions.
3. [When to Trust a PFN](https://arxiv.org/abs/2611.34767) studies how to flag harmful shifts before labels arrive. Identify the labeled reference set needed to use the detector.

**Plan the comparison.** Choose the split before inspecting test scores. Give each method the same validation information and report inference costs alongside accuracy. Does the conclusion survive the split that matches deployment?
