# SN–IVF–GMCR forward analysis

The [forward data](Forward_data/README.txt) reproduce the seven scenarios for a modeled supply chain conflict. Start with [member consensus](Forward_data/06_members.csv), [individual stability](Forward_data/10_stability.csv) and [joint equilibria](Forward_data/11_equilibria.csv). State labels run from s1 to s23.

The seven preference matrices are inputs to the analysis. They do not by themselves establish the positions of the named firms. The [input file](Forward_data/01_inputs.csv) distinguishes raw from analysis-ready entries. The upper triangle is retained and the reverse interval is [1 − u, 1 − l]. The [change log](Forward_data/02_reconstructed.csv) lists all 132 reconstructed pairs.

---

## Directory Structure Overview

```
SN-IVF-GMCR/
├── Forward_data/                      # Tabular supplement (11 CSV files and a data dictionary)
├── data/                              # Analysis inputs
├── consensus_model_output/             # Consensus model calculation results
├── feasible_and_reachable_sets_output/ # Feasible set and reachable set analysis
└── heterogeneous_gmcr_output/         # SN–IVF–GMCR comparison experiments
```

---

## 1. data/ - Analysis Inputs

Stores input data files for the SN–IVF–GMCR model, including decision-makers' preference information and social network relationship data.

| File | Format | Description |
|------|--------|-------------|
| `processed_preferences.xlsx` | Excel | Preference evaluation data of decision-makers for different states |
| `social_matrices_CDM.csv` | CSV | Directed evaluations among G, M and R |
| `social_matrices_DMs.csv` | CSV | Internal networks for the members of M and R |

---

## 2. consensus_model_output/ - Consensus Model Output

Stores calculation results and visualizations of the consensus reaching model, documenting the process of different composite decision-makers reaching consensus through social network analysis.

The denominator of Eq. (7) is 2√[m(m−1)] for the sum of the two full Frobenius norms. Both threshold coefficients are 0.5. Each member's CES is the mean incoming evaluation with self-evaluations excluded. Weights are normalized CES values and stay fixed. The legacy workbook column 信任得分 TS in 成员共识 contains CES, not the pairwise trust score TS.

Lexicographic optimization first minimizes CES-weighted shortfall F1, then minimizes weighted squared disagreement F2 at the first optimum. M3 and R1 fall short initially. All six meet their thresholds within 1e−10 at the final solution. Stage 2 reduces F2 from 0.007120 to 0.006535 for M and from 0.011772 to 0.011631 for R. Iteration zero marks the start of each stage.

### Consensus Result Files

| File | Description |
|------|-------------|
| `consensus_results_G.xlsx` | Preference data of Government decision-makers (Group G) |
| `consensus_results_M.xlsx` | Consensus results of Manufacturer group (Group M), containing composite decision-maker consensus results reached by three manufacturers M1, M2, and M3 through social network analysis |
| `consensus_results_R.xlsx` | Consensus results of Retailer group (Group R), containing composite decision-maker consensus results reached by three retailers R1, R2, and R3 through social network analysis |

### Manufacturer Group Consensus Visualization (consensus_plots_M/)

| File | Description |
|------|-------------|
| `consensus_comparison_M_final.png` | Final consensus vs. initial preference comparison chart for M scenario |
| `consensus_comparison_M_initial.png` | Initial state consensus comparison chart for M scenario |
| `individual_consensus_comparison_M.png` | Individual manufacturer consensus level comparison chart |
| `inner_convergence_M.png` | Internal convergence process visualization chart for manufacturer group consensus |
| `inner_convergence_M.pdf` | Internal convergence process report document for manufacturer group consensus |
| `inner_convergence_M_analysis.xlsx` | Detailed analysis data of the convergence process |
| `inner_convergence_M_data.csv` | Raw data file of the convergence process |

#### individual_matrices/ - Individual Preference Matrices

| File | Description |
|------|-------------|
| `individual_preference_M1.png` | Preference matrix visualization for Manufacturer M1 |
| `individual_preference_M2.png` | Preference matrix visualization for Manufacturer M2 |
| `individual_preference_M3.png` | Preference matrix visualization for Manufacturer M3 |

### Retailer Group Consensus Visualization (consensus_plots_R/)

| File | Description |
|------|-------------|
| `consensus_comparison_R_final.png` | Final consensus vs. initial preference comparison chart for R scenario |
| `consensus_comparison_R_initial.png` | Initial state consensus comparison chart for R scenario |
| `individual_consensus_comparison_R.png` | Individual retailer consensus level comparison chart |
| `inner_convergence_R.png` | Internal convergence process visualization chart for retailer group consensus |
| `inner_convergence_R.pdf` | Internal convergence process report document for retailer group consensus |
| `inner_convergence_R_analysis.xlsx` | Detailed analysis data of the convergence process |
| `inner_convergence_R_data.csv` | Raw data file of the convergence process |

#### individual_matrices/ - Individual Preference Matrices

| File | Description |
|------|-------------|
| `individual_preference_R1.png` | Preference matrix visualization for Retailer R1 |
| `individual_preference_R2.png` | Preference matrix visualization for Retailer R2 |
| `individual_preference_R3.png` | Preference matrix visualization for Retailer R3 |

---

## 3. feasible_and_reachable_sets_output/ - Feasible and Reachable Sets Output

Stores results of state feasibility analysis and reachability analysis, used to study the possibility of strategy transitions among conflicting parties.

There are 22 continuing states. Only R can terminate cooperation, from any of these 22 states. The merged state s23 has no outgoing moves. The 144 directed arcs comprise 22 for G, 60 for M and 62 for R.

### State Analysis Files

| File | Description |
|------|-------------|
| `feasible_states.xlsx` | Feasible states table, containing feasible strategy combination states after multi-constraint filtering |
| `reachable_matrices.xlsx` | Reachability matrices for each decision-maker, used to represent state transition relationships and reachability analysis |

### State Transition Diagrams

| File | Description |
|------|-------------|
| `gmcr_state_transition_special.html` | Interactive state transition diagram main file, visualizing all feasible states and their transition relationships |
| `gmcr_state_transition_G_special.html` | State transition diagram from Government's perspective |
| `gmcr_state_transition_M_special.html` | State transition diagram from Manufacturers' perspective |
| `gmcr_state_transition_R_special.html` | State transition diagram from Retailers' perspective |

---

## 4. heterogeneous_gmcr_output/ - SN–IVF–GMCR Comparison Experiments

Stores calculation results and parameter comparison experiment data of the SN–IVF–GMCR model, used to analyze the impact of different parameter settings on model stability.

### Main Result Files

| File | Description |
|------|-------------|
| `heterogeneous_gmcr_results.xlsx` | SN–IVF–GMCR calculation results |

### Experiment settings

All runs share the same inputs, consensus matrices, feasible states and moves. The benchmark uses α = θ = τ = 0.5. Compatibility κ = α sim + (1 − α) CE. The workbook sheet 兼容性分数矩阵 reports off-diagonal CE and 综合相容度矩阵 reports κ. A party classifies its opponent as conservative if κ ≥ θ. Its strategic attitude σ equals one minus the proportion of aggressive opponents. The legacy eta column records a retained software setting and has no role in this rule. A move qualifies as an improvement if v(destination, origin) > τ. The non-inferiority test uses ≥ in the stated direction.

| Scenario | θ | τ | (σG, σM, σR) | Nash | GMR | SMR | SEQ | SSEQ |
|---|---:|---:|---|---:|---:|---:|---:|---:|
| baseline | 0.5 | 0.5 | (0, 1, 1) | 3 | 13 | 13 | 6 | 6 |
| tau_3 | 0.5 | 0.3 | (0, 1, 1) | 1 | 15 | 15 | 15 | 15 |
| tau_4 | 0.5 | 0.4 | (0, 1, 1) | 1 | 15 | 15 | 12 | 12 |
| tau_6 | 0.5 | 0.6 | (0, 1, 1) | 15 | 15 | 15 | 15 | 15 |
| tau_7 | 0.5 | 0.7 | (0, 1, 1) | 17 | 17 | 17 | 17 | 17 |
| theta_0_all_conservative | 0 | 0.5 | (1, 1, 1) | 4 | 13 | 13 | 4 | 4 |
| theta_1_all_aggressive | 1 | 0.5 | (0, 0, 0) | 1 | 15 | 15 | 15 | 15 |

Counts include the irreversible exit s23. The three benchmark states common to all five tests are s11, s18 and s23. The two continuing equilibria differ in policy and cost sharing. All three parties favor s11 over s18 in their direct benchmark comparison. This comparison does not measure emissions or welfare.

| Scenario | θ | τ | Result file |
|---|---:|---:|---|
| Heterogeneous baseline | 0.5 | 0.5 | heterogeneous_gmcr_results.xlsx |
| All-conservative | 0.0 | 0.5 | Comparative_experiment_theta0.xlsx |
| All-aggressive | 1.0 | 0.5 | Comparative_experiment_theta1.xlsx |
| Threshold sensitivity | 0.5 | 0.3 | Comparative_experiment_threshold3.xlsx |
| Threshold sensitivity | 0.5 | 0.4 | Comparative_experiment_threshold4.xlsx |
| Threshold sensitivity | 0.5 | 0.6 | Comparative_experiment_threshold6.xlsx |
| Threshold sensitivity | 0.5 | 0.7 | Comparative_experiment_threshold7.xlsx |

See [equilibria_summary.csv](heterogeneous_gmcr_output/equilibria_summary.csv) for equilibrium state lists and counts under each stability criterion.
