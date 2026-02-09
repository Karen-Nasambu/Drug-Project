# 🧬 Deep-Cure: Graph Neural Networks for Drug Discovery

![PyTorch](https://img.shields.io/badge/PyTorch-Geometric-red?style=for-the-badge&logo=pytorch)
![RDKit](https://img.shields.io/badge/Bioinformatics-RDKit-blue?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)
![Status](https://img.shields.io/badge/Status-Research_Prototype-success?style=for-the-badge)

> **Accelerating the search for life-saving medications by using Geometric Deep Learning to predict molecular bio-activity.**

---

## 📋 Table of Contents
- [Overview](#-overview)
- [The Problem](#-the-problem)
- [Our Solution](#-our-solution)
- [Methodology (GNNs)](#-methodology)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Installation](#-installation)
- [Results](#-results)
- [Future Work](#-future-work)

---

## 📖 Overview

**Deep-Cure** is an AI research project that applies **Graph Neural Networks (GNNs)** to the field of computational chemistry. 

By treating chemical compounds as mathematical graphs—where atoms are nodes and bonds are edges—the model predicts whether a specific molecule will effectively inhibit the HIV virus. This approach allows for the "Virtual Screening" of millions of compounds without the need for expensive physical lab tests.

---

## 🚩 The Problem

* **Cost & Time:** Developing a new drug takes over **10 years** and costs **$2.6 billion** on average.
* **High Failure Rate:** Over **90%** of drug candidates fail in clinical trials because they are toxic or ineffective.
* **Limitations of Traditional AI:** Standard machine learning models (like Random Forests) require "fingerprinting" molecules into flat lists of numbers, losing vital 3D structural information.

## 💡 Our Solution

We leverage **Geometric Deep Learning** to analyze the raw structure of the molecule.
Instead of manually engineering features, our Graph Convolutional Network (GCN) automatically learns which atomic patterns (substructures) correlate with fighting the virus.

---

## 🔬 Methodology

The pipeline follows these steps:

1.  **SMILES Ingestion:** We take the text representation of a molecule (e.g., `CC(=O)OC1=CC=CC=C1C(=O)O`).
2.  **Graph Transformation (RDKit):**
    * **Nodes (Atoms):** Featurized by Atomic Number, Chirality, Hybridization.
    * **Edges (Bonds):** Featurized by Bond Type (Single, Double, Aromatic).
3.  **Message Passing:** The GNN layers allow atoms to "exchange information" with their neighbors to understand their local environment.
4.  **Global Pooling:** The node states are aggregated to form a single vector representing the whole molecule.
5.  **Classification:** A final dense layer predicts the probability of the molecule being **Active (1)** or **Inactive (0)** against the target.

---

## 📊 Dataset

We utilize the **HIV Dataset** from the **MoleculeNet** benchmark (maintained by DeepChem).

* **Source:** [MoleculeNet.org](https://moleculenet.org/datasets-1)
* **Size:** 41,127 compounds.
* **Target:** Binary Classification (Inhibits HIV replication: Yes/No).
* **Challenge:** The dataset is highly imbalanced (only ~3.5% of compounds are active), requiring advanced sampling techniques.

---

## 🛠️ Tech Stack

| Domain | Tools |
| :--- | :--- |
| **Deep Learning** | PyTorch, PyTorch Geometric (PyG) |
| **Cheminformatics** | RDKit (Rational Discovery Toolkit) |
| **Data Handling** | DeepChem, Pandas, NumPy |
| **Visualization** | Matplotlib, NetworkX (for graph plotting) |
| **Environment** | Google Colab (GPU accelerated) |

---

## 🚀 Installation

To replicate this project locally:
