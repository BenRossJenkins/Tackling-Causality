# Tackling Causality: Estimating Frame-Level Defensive Impact with Multi-Agent Transformers

**Paper ID 95 | Football Track**

## Overview

This research introduces a causal inference framework for evaluating defensive performance in American football that addresses fundamental limitations in existing metrics. By explicitly modeling violations of the Stable Unit Treatment Value Assumption (SUTVA), we provide the first interference-aware, transformer-based approach to quantifying individual defensive contributions.

## The Problem

Evaluating defensive performance in football presents unique challenges:

- **Attribution Problem**: A tackle often results from coordinated efforts of multiple defenders, not just the tackler
- **Counterfactual Nature**: Valuable defensive actions (closing lanes, forcing suboptimal decisions) don't appear in box scores
- **Temporal Complexity**: Defensive impact evolves continuously throughout a play
- **Interference Effects**: Defenders' actions directly influence teammates' opportunities, violating independence assumptions

Traditional metrics like tackle counts systematically misrepresent player value by ignoring these coordination dynamics.

## Our Solution

### Expected Points Saved (EPS)

We introduce a causal metric that estimates how many expected points a defender prevents by making a tackle, accounting for:
- Coordination with teammates
- Interference effects between defenders
- The defensive context surrounding each play

### Key Technical Contributions

1. **Multi-Agent Transformer Architecture**: Jointly models all 22 players with time-varying attention mechanisms to capture coordination patterns

2. **Interference-Aware Modeling**: Explicitly models three types of defensive interdependence:
   - **Coordination Effects**: Defenders working together in real-time
   - **Direct Interference**: One defender's action amplifying/diminishing another's impact
   - **Substitution Effects**: Compensatory dynamics when teammates miss assignments

3. **Representation Balancing**: Multi-scale adversarial training with gradient reversal layers to address non-random tackle assignment

4. **Doubly Robust Estimation**: Augmented inverse probability weighting ensures consistency if either propensity or outcome model is correct

5. **Bayesian Uncertainty Quantification**: Separates epistemic and aleatoric uncertainty for reliable confidence intervals

6. **Comprehensive Robustness Testing**: Rosenbaum bounds, E-values, and multiple placebo test families

## Data

**Dataset**: 2024 NFL Big Data Bowl
- **Scope**: Weeks 1-9 of 2022 NFL Regular Season
- **Scale**: 12,486 plays, 17,426 tackle attempts
- **Features**: Player tracking data including positions, velocities, accelerations, orientations, and game context

**Access**: [Google Drive Data Repository](https://drive.google.com/drive/folders/147h4AMCkbh4Vzdi6QiZms9pcjgS0t0oN?usp=sharing)

**Data Splits**:
- Training: Weeks 1-6
- Validation: Weeks 7-8
- Testing: Week 9

## Key Findings

### Interference Effects Are Widespread

- **68% of plays** exhibit significant interdependence between defenders
- Mean interference magnitude: **0.127** (p < 0.001)
- Far exceeds the 5-10% range tolerated in standard causal inference

### Spatial Coordination Patterns

- Defenders within **0-5 yards** show correlation of **0.52**
- Correlation decays to **0.11** beyond 15 yards
- Strongest coordination within 10-yard radius

### Temporal Dynamics

- Coordination peaks at **0.47** during frames 15-25 (recognition phase)
- Running plays show stronger coordination (**0.39**) vs passing plays (**0.26**)
- Third-down situations exhibit elevated coordination (**0.42**)

### Bias in Traditional Metrics

- Ignoring interference introduces average bias of **0.084 EPS** per tackle
- **18% of defenders** show errors exceeding **0.15 EPS**
- Bias is largest for linebackers and safeties

### Positional Heterogeneity

- **Defensive tackles/nose tackles**: Highest positive EPS (≈0.15-0.20)
- **Linebackers**: High coordination (0.41), positive EPS
- **Defensive backs**: Often negative EPS (reflects difficult tackle contexts, not poor performance)

### Model Validation

- **Synthetic recovery**: R² = 0.84, RMSE = 0.067
- **Team-level validation**: r = -0.64 (p < 0.001) between team EPS and EPA allowed
- **Ranking quality**: Spearman ρ = 0.81 vs ground truth (supervised methods: ρ = 0.25-0.34)

## Sensitivity Analysis

Our causal estimates demonstrate moderate robustness:

- **Rosenbaum bounds**: Γ = 2.1 (effects remain significant)
- **E-values**: 2.8 (point estimate), 1.9 (confidence bound)
- **Placebo tests**: All four families (position-swapped, reverse-time, spatial, outcome permutation) confirm null effects where expected

## Top Performers (Selected Examples)

### Defensive Tackles
1. Jeffery Simmons: 0.329 EPS
2. Dalvin Tomlinson: 0.324 EPS
3. Javon Hargrave: 0.323 EPS

### Individual Case Study: Aaron Donald
- **EPS**: 0.268 ± 0.091 (95% CI)
- **Effect size**: d = 0.93
- **Interpretation**: Each tackle prevents ~0.27 expected points

Strong alignment with All-Pro and Pro Bowl selections validates the causal estimates.

## Paper Structure

1. **Introduction**: Problem motivation and causal framework overview
2. **Background**: Traditional metrics limitations and causal inference in sports
3. **Methodology**: Multi-agent architecture, interference modeling, estimation procedures
4. **Experimental Design**: Data, preprocessing, and evaluation strategy
5. **Play Examples**: Frame-by-frame analysis of specific defensive plays
6. **Results**: Interference patterns, positional heterogeneity, player rankings, team validation
7. **Model Evaluation**: Propensity score diagnostics and calibration
8. **Sensitivity Analysis**: Robustness checks and placebo tests
9. **Limitations**: Temporal scope, unmeasured confounding, model simplifications
10. **Conclusion**: Summary of contributions and implications

## Implications

### For NFL Teams
- More accurate player evaluation for roster construction
- Identifies hidden contributors missed by traditional stats
- Quantifies coordination value for scheme design

### For Sports Analytics
- First large-scale SUTVA violation quantification in football
- Demonstrates prediction ≠ causation (supervised methods fail at causal recovery)
- Transferable framework for other team sports with multi-agent dynamics

### For Causal Inference
- Shows how transformer architectures can model complex interference patterns
- Extends doubly robust methods to multi-agent settings
- Provides blueprint for observational studies with interdependent units

## Future Directions

- Frame-by-frame causal effect estimation (requires stronger assumptions)
- Multi-season analysis for scheme evolution and stability
- Extension to additional defensive outcomes beyond tackles
- Integration of communication and coaching instruction data
- Application to other team sports (basketball, hockey, soccer)

## References

Lopez, M., Bliss, T., Blake, A., Patton, A., McWilliams, J., Howard, A., & Cukierski, W. (2023). NFL Big Data Bowl 2024. Kaggle. https://kaggle.com/competitions/nfl-big-data-bowl-2024

Rubin, D. B. (1974). Estimating causal effects of treatments in randomized and nonrandomized studies. *Journal of Educational Psychology*, 66(5), 688-701.

Pearl, J. (2009). *Causality: Models, Reasoning, and Inference* (2nd ed.). Cambridge University Press.

Johansson, F., Shalit, U., & Sontag, D. (2016). Learning representations for counterfactual inference. *ICML*. issues or contact the authors directly.
