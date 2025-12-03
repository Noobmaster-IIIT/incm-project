# 🧠 Neural Cognitive Modelling: Flexible Decision Making with Neuromodulated GRUs

This project investigates **cognitive flexibility** using biologically inspired recurrent neural networks.  
Inspired by dopamine/acetylcholine neuromodulation in the prefrontal cortex, we compare:

1. **Standard RNN**
2. **Gated Recurrent Unit (GRU)**
3. **Neuromodulated GRU** (our proposed model)
4. **Learnable Neuromodulated GRU** (optional extension)

We train all models on a **context-dependent two-alternative decision task** and analyze:
- training dynamics  
- neural population trajectories (PCA)  
- decision boundary separability  
- mixed selectivity  
- catastrophic interference  
- effects of neuromodulation on representational geometry  

---

## 🚀 Project Highlights

### ✔️ **Novel Architecture**
A *Neuromodulated GRU* where an external modulatory signal \(m_t\) multiplicatively gates:
- the **update gate**
- the **candidate activation**

This models biological neuromodulation (e.g., dopamine gating).

### ✔️ **Flexible Decision-Making Task**
The network must select between two stimuli based on a **rule signal**.

### ✔️ **Neuroscience-Style Analyses**
- Mixed selectivity (stimulus, rule, interaction)
- PCA neural manifolds  
- Decision separability  
- Catastrophic forgetting tests  
- Comparison of architecture efficiency

### ✔️ **Colab-Friendly**
The entire notebook runs on Google Colab and computes all analyses.

---
