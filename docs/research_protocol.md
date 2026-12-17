# Research protocol — draft; freeze before training

Research questions: How does withheld condition identity influence open-set recognition? Which novelty score performs best on the same trained models? How does known acceptance trade off with unknown rejection? Is Gummosis performance confounded by plant organ?

Audit the entire original dataset before partitioning solely for leakage prevention. Remove redundant exact copies with consistent labels; review pixel and perceptual candidates, group plausible repeated views, and adjudicate or exclude cross-label conflicts. Freeze manifest and splits. Proposed known splits: approximately 65/15/20 train/validation/test, group-aware and reused within classes. Healthy stays known; hold each affected class out in turn. Unknown class examples are test-only, never used for model or threshold tuning. Unknown means absent from task-specific development, not necessarily historical pretraining.

Two planned architectures (ResNet18 and MobileNetV3-Small), three seeds per scenario. Scores higher for unknown: 1-max softmax, entropy, negative maximum logit, negative logsumexp energy with T=1, minimum distance to training-class feature prototypes. Freeze detailed feature and training settings before experiments. Fit 95th percentile of known validation novelty scores, reject above; nominal validation acceptance not guaranteed on test.

Report per-class scenario AUROC, AUPR-unknown, OSCR, known macro F1, known acceptance and unknown rejection, seed variation. Avoid treating related images as independent. Report Gummosis separately; leaf-only sensitivity analysis conditional on verified organ annotations and adequate data. No claim of geographic transfer, novel pathogen diagnosis, or independent plants without appropriate data.
