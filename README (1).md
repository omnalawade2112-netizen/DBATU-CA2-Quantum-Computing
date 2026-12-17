# Quantum Computing – CA2 Assignment

## Student Information

- **Name:** Om Vijay Nalawade
- **Branch:** Integrated Computer Science and Engineering
- **PRN:** 2503033111905038

## Introduction

This repository contains the implementation of the CA2 assignment on **Introduction to Quantum Computing**, completed using Python, Qiskit, Qiskit Aer, Matplotlib, and Pandas in Google Colab or a Jupyter Notebook.

Both experiments use an ideal simulator. The standard measurement setting uses **1,024 shots**. Experiment 2 uses **512 shots for each branch** of the incoherent mixture and pools the results, giving 1,024 shots per measurement basis.

## Experiments

### Experiment 1 – Single-Qubit Computing

- Preparation of four independent single-qubit states: `|0⟩`, `|1⟩`, `|+⟩`, and `|−⟩`.
- Application of quantum gates: X, H, and Z.
- Statevector analysis of each unmeasured preparation circuit.
- Circuit diagrams and Bloch-sphere visualisation.
- Z-basis measurement and X-basis measurement using H followed by Z measurement.
- Labelled count plots for both bases.
- Predicted-versus-observed probability table.
- Explanation of how the relative phase between `|+⟩` and `|−⟩` becomes observable in the X basis.

**Notebook:** `Experiment_1_Single_Qubit.ipynb`

### Experiment 2 – Multi-Qubit Computing

- Preparation of a product state by applying H to q₀ only.
- Preparation of the Bell state `|Φ⁺⟩` using H on q₀ followed by CNOT with q₀ as control and q₁ as target.
- Unmeasured statevector inspection and circuit diagrams.
- ZZ- and XX-basis measurements on fresh circuit copies.
- Required mapping q₀ → c₀ and q₁ → c₁. Qiskit displays the two-bit count strings in c₁c₀ order.
- Incoherent comparison made by pooling the `|00⟩` branch and the `|11⟩` branch.
- Labelled ZZ and XX histograms, joint probabilities, qubit marginals, and agreement rates.
- Factorisation argument showing that the Bell state cannot be written as a product of two single-qubit states.
- Explanation of why the Bell state and incoherent mixture have the same ZZ statistics but different XX correlations.

**Notebook:** `Experiment_2_Multi_Qubit.ipynb`

## Files in This Repository

| File | Description |
|---|---|
| `Experiment_1_Single_Qubit.ipynb` | Complete notebook for single-qubit computing. |
| `Experiment_2_Multi_Qubit.ipynb` | Complete notebook for multi-qubit computing. |
| `README.md` | Project overview and instructions. |

## Requirements

The notebooks install their required packages in the first code cell:

- `qiskit`
- `qiskit-aer`
- `matplotlib`
- `pandas`
- `pylatexenc`

An internet connection is needed when running the installation cell for the first time.

## How to Run

1. Download the two `.ipynb` notebook files or upload them to Google Colab.
2. Open `Experiment_1_Single_Qubit.ipynb` and run all cells from top to bottom.
3. Open `Experiment_2_Multi_Qubit.ipynb` and run all cells from top to bottom.
4. Check the generated circuit diagrams, statevectors, Bloch-sphere plots, histograms, and result tables.
5. Save the notebooks with their outputs before submitting, if the instructor requires the executed results.

## Important Notes

- The notebooks use an ideal simulator, not a physical quantum computer.
- Results are sampled, so counts for probabilistic outcomes may vary slightly between runs.
- In Experiment 2, count strings are interpreted in `c₁c₀` order. The right-hand bit represents q₀ and the left-hand bit represents q₁.
- The incoherent mixture is simulated by running the `|00⟩` and `|11⟩` branches separately and adding their counts; it is not prepared as a coherent superposition.
