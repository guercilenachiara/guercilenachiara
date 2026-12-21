# Hi, I'm Chiara 👋

**MSc Data Science for Decision Making @ Maastricht University** · specialising in Quantum Computing

I turn mathematical models into tested code, from graph neural networks to quantum circuits, and I care about honest evaluation: strong baselines, walk-forward validation, and saying so when a method doesn't win.

🎯 **Open to internships** in machine learning, optimization, quantum computing or space applications.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chiara-guercilena-b9b227288/)

---

## Featured projects

### 🕸️ [Mining the Nobel Prize Knowledge Graph](https://github.com/guercilenachiara/Nobel-Knowledge-Graph)
*Individual research project*
Temporal knowledge graph of Nobel laureates and institutions built from Wikidata (1901–2025). GraphSAGE predicts which institutions will produce a laureate in the next decade with a mean ROC-AUC of **0.815**, against **0.699** for Random Forest, in 11-fold walk-forward validation. Also includes link prediction and SHAP explanations.
`Python` `PyTorch Geometric` `NetworkX` `SPARQL` `SHAP`

### ⚛️ [Quantum Gaussian Belief Propagation](https://github.com/guercilenachiara/Quantum-AI-Quantum-Belief-Propagation)
*Team project (3 people)* · **My part:** package setup, encoding, factor-graph nodes, Kalman step and shot analysis
Gaussian message passing and Kalman filtering with quantum circuits, validated against the closed-form solution. We tested amplitude amplification and ran the equality node on IBM quantum hardware (`ibm_kingston`). Result: gate overhead and noise rule out a practical quantum advantage for this approach.
`PennyLane` `Qiskit` `QFT arithmetic` `pytest`

## Other project work
*Private repositories, happy to walk through them in an interview.*

- **Deep Learning for Satellite Telemetry** (team): resource-efficient anomaly detection on the ESA Anomaly Detection Benchmark. **My part:** model quantization and initial deployment on an AMD Kria KV260 FPGA. The team's pipeline compressed an MLP from 123k to 1.55k parameters (about **79×**).
- **Quantum Portfolio Optimization** (Amsterdam Qiskit Fall Fest hackathon, team): binary portfolio selection under realistic constraints, comparing QAOA and Pauli correlation encoding with classical mathematical programming and heuristics.
- **Optimization for Machine Learning** (team): first- vs second-order methods. **My part:** Newton and stochastic Newton methods, the neural network formulation and the convergence experiments.

## Toolkit

- **Core:** Python · NumPy · pandas · SciPy · Matplotlib · Jupyter · Git · pytest
- **ML & graphs:** PyTorch · PyTorch Geometric · scikit-learn · SHAP · NetworkX · SPARQL · pruning & quantization
- **Optimization:** gradient-based and Newton methods · mixed-integer quadratic programming · heuristics
- **Quantum:** PennyLane · Qiskit · QAOA · QFT · amplitude amplification

## What I'd like to work on next

Learning to optimize · resource-efficient quantum–classical algorithms · reliable, efficient AI under memory and energy constraints.
