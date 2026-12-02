# Awesome Multi-View / Multi-Relational Graph Clustering
A curated collection of papers, code, and datasets for multi-view / multi-relational graph clustering.

This repository brings together representative and recent methods to help researchers explore the field and find relevant implementations. If you find this collection useful, please consider giving it a star! ⭐

---

## What is Multi-View / Multi-Relational Graph Clustering?

Multi-view graph clustering aims to partition a shared set of nodes into meaningful groups by jointly exploiting information from multiple graph views and node attributes, without using ground-truth labels for training. Different views capture complementary relationships or structural perspectives among the same nodes.

This collection focuses on the multi-relational setting, where multiple graph structures describe different relations over a common node set. Node attributes may be shared across views or be view-specific. The goal is to integrate consistent and complementary information across views to obtain a unified clustering result.

---

## Papers

### Multi-View / Multi-Relational Graph Clustering

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| 2026 | **Deep Multi-view Graph Clustering via Attribute-aware Bidirectional Structural Refinement and Pseudo-label Guided Multi-level Fusion (APGC)** | ICML | [Link](https://proceedings.mlr.press/v306/wang26lf.html) | [Link](https://github.com/TianxiangZhao0474/APGC) |
| 2026 | **Online Multi-Relational Clustering with Dominant View Mining (OMC-DVM)** | AAAI | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/40162) | - |
| 2026 | **Enhance Before Fusion: Multi-View Graph Clustering With Graph Trend Filter (EGTFC)** | IEEE TPAMI | [Link](https://doi.org/10.1109/TPAMI.2026.3655829) | - |
| 2026 | **SMHGC: Homophily-agnostic multi-view heterophilous graph clustering** | PR | [Link](https://doi.org/10.1016/j.patcog.2026.113668) | [Link](https://github.com/YwL-zhufeng/SMHGC) |
| 2026 | **Tensor-ring based multi-view contrastive graph clustering with high-quality pseudo-labels (TRCGC)** | KBS | [Link](https://doi.org/10.1016/j.knosys.2025.114847) | - |
| 2025 | **Multi-View Graph Clustering via Node-Guided Contrastive Encoding (NGCE)** | ICML | [Link](https://proceedings.mlr.press/v267/ren25a.html) | [Link](https://github.com/Rirayh/NGCE) |
| 2025 | **Learn from Global Rather Than Local: Consistent Context-Aware Representation Learning for Multi-View Graph Clustering (CCARL)** | IJCAI | [Link](https://ijcai.org/proceedings/2025/573) | - |
| 2025 | **Graph Embedded Contrastive Learning for Multi-View Clustering (GMVC)** | IJCAI | [Link](https://ijcai.org/proceedings/2025/594) | [Link](https://github.com/SubmissionsIn/GMVC) |
| 2025 | **TOTF: Missing-Aware Encoders for Clustering on Multi-View Incomplete Attributed Graphs** | IJCAI | [Link](https://ijcai.org/proceedings/2025/340) | - |
| 2025 | **Disentangling Homophily and Heterophily in Multimodal Graph Clustering (DMGC)** | ACM MM | [Link](https://doi.org/10.1145/3746027.3755631) | [Link](https://github.com/Uncnbb/DMGC) |
| 2025 | **Efficient Integration of Multi-View Attributed Graphs for Clustering and Embedding (SGLA / SGLA+)** | ICDE | [Link](https://doi.org/10.1109/ICDE65448.2025.00288) | [Link](https://github.com/CyanideCentral/SGLA) |
| 2025 | **Effective Clustering for Large Multi-Relational Graphs (DEMM / DEMM+)** | ACM SIGMOD | [Link](https://doi.org/10.1145/3769784) | [Link](https://github.com/HKBU-LAGAS/DEMM) |
| 2025 | **Contrastive Multiview Attribute Graph Clustering With Adaptive Encoders (CMAGC)** | IEEE TNNLS | [Link](https://doi.org/10.1109/TNNLS.2024.3391801) | - |
| 2025 | **Dual Information Enhanced Multiview Attributed Graph Clustering (DIAGC)** | IEEE TNNLS | [Link](https://doi.org/10.1109/TNNLS.2024.3401449) | [Link](https://github.com/JiaqiLin-AI/DIAGC) |
| 2025 | **Variational Graph Generator for Multiview Graph Clustering (VGMGC)** | IEEE TNNLS | [Link](https://doi.org/10.1109/TNNLS.2024.3524205) | [Link](https://github.com/cjpcool/VGMGC) |
| 2024 | **Homophily-Related: Adaptive Hybrid Graph Filter for Multi-View Graph Clustering (AHGFC)** | AAAI | [Link](https://doi.org/10.1609/aaai.v38i14.29514) | [Link](https://github.com/ZichenWen1/AHGFC) |
| 2024 | **Upper Bounding Barlow Twins: A Novel Filter for Multi-Relational Clustering (BTGF)** | AAAI | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/29383) | [Link](https://github.com/XweiQ/BTGF) |
| 2024 | **Balanced Multi-Relational Graph Clustering (BMGC)** | ACM MM | [Link](https://doi.org/10.1145/3664647.3681325) | [Link](https://github.com/zxlearningdeep/BMGC) |
| 2024 | **Deep multi-view graph clustering network with weighting mechanism and collaborative training (DMVGC)** | ESWA | [Link](https://doi.org/10.1016/j.eswa.2023.121298) | - |
| 2023 | **Dual Label-Guided Graph Refinement for Multi-View Graph Clustering (DuaLGR)** | AAAI | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/26057) | [Link](https://github.com/YwL-zhufeng/DuaLGR) |
| 2023 | **Multi-View Attributed Graph Clustering (MAGC)** | IEEE TKDE | [Link](https://doi.org/10.1109/TKDE.2021.3101227) | [Link](https://github.com/sckangz/MAGC) |
| 2023 | **Consistent Multiple Graph Embedding for Multi-View Clustering (CMGEC)** | IEEE TMM | [Link](https://doi.org/10.1109/TMM.2021.3136098) | [Link](https://github.com/wangemm/CMGEC-TMM-2021) |
| 2023 | **High-order multi-view clustering for generic data (HMvC)** | Information Fusion | [Link](https://doi.org/10.1016/j.inffus.2023.101947) | [Link](https://github.com/Panern/HMvC) |
| 2022 | **Multilayer graph contrastive clustering network (MGCCN)** | Information Sciences | [Link](https://doi.org/10.1016/j.ins.2022.09.042) | [Link](https://github.com/Lliang97/Multilayer-Clutering-Network) |
| 2021 | **Multi-view Contrastive Graph Clustering (MCGC)** | NeurIPS | [Link](https://proceedings.neurips.cc/paper/2021/hash/10c66082c124f8afe3df4886f5e516e0-Abstract.html) | [Link](https://github.com/Panern/MCGC) |
| 2021 | **Graph Filter-based Multi-view Attributed Graph Clustering (MvAGC)** | IJCAI | [Link](https://ijcai.org/proceedings/2021/375) | [Link](https://github.com/sckangz/MvAGC) |
| 2020 | **One2Multi Graph Autoencoder for Multi-view Graph Clustering (O2MAC)** | WWW | [Link](https://doi.org/10.1145/3366423.3380079) | [Link](https://github.com/googlebaba/WWW2020-O2MAC) |

### Other Related Methods

| Year | Title | Venue | Paper | Code |
|:---:|:---|:---:|:---:|:---:|
| 2022 | **Deep Graph Clustering via Dual Correlation Reduction (DCRN)** | AAAI | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/20726) | [Link](https://github.com/yueliu1999/DCRN) |
| 2021 | **Attention-driven Graph Clustering Network (AGCN)** | ACM MM | [Link](https://doi.org/10.1145/3474085.3475276) | [Link](https://github.com/ZhihaoPENG-CityU/MM21---AGCN) |
| 2020 | **Structural Deep Clustering Network (SDCN)** | WWW | [Link](https://doi.org/10.1145/3366423.3380214) | [Link](https://github.com/bdy9527/SDCN) |
| 2020 | **Adaptive Graph Encoder for Attributed Graph Embedding (AGE)** | KDD | [Link](https://arxiv.org/abs/2007.01594) | [Link](https://github.com/thunlp/AGE) |
| 2019 | **Attributed Graph Clustering: A Deep Attentional Embedding Approach (DAEGC)** | IJCAI | [Link](https://www.ijcai.org/proceedings/2019/509) | [Link](https://github.com/Tiger101010/DAEGC) |
| 2019 | **Deep Graph Infomax (DGI)** | ICLR | [Link](https://arxiv.org/abs/1809.10341) | [Link](https://github.com/PetarV-/DGI) |
| 2018 | **Adversarially Regularized Graph Autoencoder for Graph Embedding (ARGA / ARVGA)** | IJCAI | [Link](https://www.ijcai.org/proceedings/2018/362) | [Link](https://github.com/TrustAGI-Lab/ARGA) |
| 2016 | **Variational Graph Auto-Encoders (GAE / VGAE)** | NeurIPS Workshop | [Link](https://arxiv.org/abs/1611.07308) | [Link](https://github.com/tkipf/gae) |
| 2015 | **LINE: Large-scale Information Network Embedding (LINE)** | WWW | [Link](https://doi.org/10.1145/2736277.2741093) | [Link](https://github.com/tangjianpku/LINE) |
