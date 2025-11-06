# BalGNN: Balancing Decorrelation and Label Predictability for Deep Graph Representation Learning

Official implementation of our **IEEE BigData 2025** paper.

---

## 🧠 Overview
Deep Graph Neural Networks (GNNs) often face **overcorrelation** among hidden dimensions.  
**BalGNN** jointly optimizes:
- **Decorrelation Loss (LD):** Reduces feature redundancy.  
- **Label Predictability Loss (LL):** Keeps each dimension label-informative.  
- **Matrix Norm:** Stabilizes representation learning.  
- **Initial Feature Flow (IFF):** Preserves raw feature information at the final layer.  

Together, these components enable deeper GNNs to maintain high discriminability.

---

## ⚙️ Setup
```bash
pip install -r requirements.txt
sh run_bal.sh
```
---

## 📊 Datasets
Experiments are conducted on six benchmark graphs:
Cora, CiteSeer, Texas, Cornell, Wisconsin, and Chameleon.
Each split follows a 60/20/20 (train/val/test) ratio.
Heterophilic graphs (e.g., Texas, Chameleon) highlight BalGNN’s robustness.

---

## 🔗 Baselines
Compared against:
- **GCN, GAT, GCNII** (backbones)
- **DeCorr, DeProp** (decorrelation methods)
BalGNN can also be combined with GCNII for deeper and smoother propagation.

---

## 📜 Citation
```bibtex
@inproceedings{park2025balgnn,
  title     = {Balancing Decorrelation and Label Predictability for Deep Graph Representation Learning},
  author    = {Naeun Park and Heasoo Hwang},
  booktitle = {IEEE International Conference on Big Data (BigData)},
  year      = {2025}
}