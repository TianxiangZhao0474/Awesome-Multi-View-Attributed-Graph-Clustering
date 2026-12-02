# Awesome Multi-view Attributed Graph Clustering
A curated collection of [papers, code](#papers), and [datasets](#datasets) for multi-view attributed graph clustering.

This repository brings together representative and recent methods to help researchers explore the field and find relevant implementations. Any other interesting papers and codes are welcome. Any problems, please contact zhaotianxiang0474@163.com. If you find this collection useful, please consider giving it a star! ⭐ If you find our work helpful, please consider citing our papers listed in the [Citation](#citation). ❤️

---

## What is Multi-view Attributed Graph Clustering?

Multi-view attributed graph clustering aims to partition a set of nodes into meaningful groups by jointly exploiting information from multiple graph views and node attributes, without using ground-truth labels for training. Different views capture complementary relationships or structural perspectives among the nodes.

<p align="center">
  <img src="./assets/Multi-View  Multi-Relational.png"
       width="95%"
       alt="Multi-view Attributed Graph Clustering">
</p>

---

## Papers

### Multi-View (Multi-Relational) Attributed Graph Clustering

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

### Multi-View (Multi-Attribute) Attributed Graph Clustering

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| 2026 | **Cross-Contrastive Clustering for Multimodal Attributed Graphs with Dual Graph Filtering (DGF)** | KDD | [Link](https://doi.org/10.1145/3770854.3780236) | [Link](https://github.com/HaoranZ99/DGF) |
| 2026 | **Multi-view contrastive deep subspace clustering for attributed graph (MvCDSC)** | ESWA | [Link](https://doi.org/10.1016/j.eswa.2025.130921) | [Link](https://github.com/DHUDBlab/MvCDSC) |
| 2025 | **Deep Multi-modal Graph Clustering via Graph Transformer Network (DMGC-GTN)** | AAAI | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/32844) | - |
| 2022 | **Self-Supervised Graph Convolutional Network for Multi-View Clustering (SGCMC)** | IEEE TMM | [Link](https://doi.org/10.1109/TMM.2021.3094296) | [Link](https://github.com/xdweixia/SGCMC) |
| 2020 | **Multi-View Attribute Graph Convolution Networks for Clustering (MAGCN)** | IJCAI | [Link](https://www.ijcai.org/proceedings/2020/411) | [Link](https://github.com/IMKBLE/MAGCN) |

### Multi-View (Multi-Attribute and Multi-Relational) Attributed Graph Clustering

| Year | Title | Venue | Paper | Code |
|:----:|-------|:-----:|:-----:|:----:|
| 2026 | **Adaptive virtual anchors for efficient and stable clustering over large multi-view attributed graphs (AVAC)** | Information Fusion | [Link](https://doi.org/10.1016/j.inffus.2026.104190) | - |
| 2025 | **TOTF: Missing-Aware Encoders for Clustering on Multi-View Incomplete Attributed Graphs** | IJCAI | [Link](https://ijcai.org/proceedings/2025/340) | - |
| 2025 | **Efficient Integration of Multi-View Attributed Graphs for Clustering and Embedding (SGLA / SGLA+)** | ICDE | [Link](https://doi.org/10.1109/ICDE65448.2025.00288) | [Link](https://github.com/CyanideCentral/SGLA) |
| 2025 | **Multiview Fuzzy Clustering for Multilayer and Multiattribute Graphs (ITF-MVFC)** | IEEE TFUZZ | [Link](https://doi.org/10.1109/TFUZZ.2025.3597439) | - |
| 2023 | **Simultaneous Linear Multi-view Attributed Graph Representation Learning and Clustering (LMGEC)** | WSDM | [Link](https://doi.org/10.1145/3539597.3570367) | [Link](https://github.com/chakib401/LMGEC) |
| 2023 | **Multi-View Attributed Graph Clustering (MAGC)** | IEEE TKDE | [Link](https://doi.org/10.1109/TKDE.2021.3101227) | [Link](https://github.com/sckangz/MAGC) |
| 2022 | **Multi-view graph embedding clustering network: Joint self-supervision and block diagonal representation (MVGC)** | Neural Networks | [Link](https://doi.org/10.1016/j.neunet.2021.10.006) | [Link](https://github.com/xdweixia/NN-2022-MVGC) |
| 2021 | **Multi-view Contrastive Graph Clustering (MCGC)** | NeurIPS | [Link](https://proceedings.neurips.cc/paper/2021/hash/10c66082c124f8afe3df4886f5e516e0-Abstract.html) | [Link](https://github.com/Panern/MCGC) |
| 2021 | **Graph Filter-based Multi-view Attributed Graph Clustering (MvAGC)** | IJCAI | [Link](https://ijcai.org/proceedings/2021/375) | [Link](https://github.com/sckangz/MvAGC) |

### Other Related Methods

| Year | Title | Venue | Paper | Code |
|:---:|:---|:---:|:---:|:---:|
| 2022 | **Deep Graph Clustering via Dual Correlation Reduction (DCRN)** | AAAI | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/20726) | [Link](https://github.com/yueliu1999/DCRN) |
| 2021 | **Attention-driven Graph Clustering Network (AGCN)** | ACM MM | [Link](https://doi.org/10.1145/3474085.3475276) | [Link](https://github.com/ZhihaoPENG-CityU/MM21---AGCN) |
| 2020 | **Structural Deep Clustering Network (SDCN)** | WWW | [Link](https://doi.org/10.1145/3366423.3380214) | [Link](https://github.com/bdy9527/SDCN) |
| 2020 | **Adaptive Graph Encoder for Attributed Graph Embedding (AGE)** | KDD | [Link](https://arxiv.org/abs/2007.01594) | [Link](https://github.com/thunlp/AGE) |
| 2020 | **Unsupervised Attributed Multiplex Network Embedding (DMGI)** | AAAI | [Link](https://ojs.aaai.org/index.php/AAAI/article/view/5985) | [Link](https://github.com/pcy1302/DMGI) |
| 2020 | **Geom-GCN: Geometric Graph Convolutional Networks** | ICLR | [Link](https://arxiv.org/abs/2002.05287) | [Link](https://github.com/bingzhewei/geom-gcn) |
| 2019 | **Attributed Graph Clustering: A Deep Attentional Embedding Approach (DAEGC)** | IJCAI | [Link](https://www.ijcai.org/proceedings/2019/509) | [Link](https://github.com/Tiger101010/DAEGC) |
| 2019 | **Deep Graph Infomax (DGI)** | ICLR | [Link](https://arxiv.org/abs/1809.10341) | [Link](https://github.com/PetarV-/DGI) |
| 2019 | **Heterogeneous Graph Attention Network (HAN)** | WWW | [Link](https://doi.org/10.1145/3308558.3313562) | [Link](https://github.com/Jhy1993/HAN) |
| 2018 | **Adversarially Regularized Graph Autoencoder for Graph Embedding (ARGA / ARVGA)** | IJCAI | [Link](https://www.ijcai.org/proceedings/2018/362) | [Link](https://github.com/TrustAGI-Lab/ARGA) |
| 2016 | **Variational Graph Auto-Encoders (GAE / VGAE)** | NeurIPS Workshop | [Link](https://arxiv.org/abs/1611.07308) | [Link](https://github.com/tkipf/gae) |
| 2015 | **LINE: Large-scale Information Network Embedding (LINE)** | WWW | [Link](https://doi.org/10.1145/2736277.2741093) | [Link](https://github.com/tangjianpku/LINE) |

## Datasets

Download all datasets from [Google Drive](https://drive.google.com/drive/folders/1sXqvqqGtV3f0f5ER4Vx9sRWzniD4imX2?usp=drive_link), or download individual datasets using the links in the table below. Dataset sources are provided in the **Reference** column. If you use these datasets, please cite the corresponding papers to acknowledge their contributions.

### Multi-Relational Graph Datasets

| Dataset | Nodes | Features | Classes | Views | Download | Reference |
|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| ACM | 3,025 | 1,870 | 3 | 2 | [ACM.zip](https://drive.google.com/file/d/1bSk9JCLjebHeDQUBetP_tzNt3SKBTvq3/view?usp=sharing) | [Heterogeneous Graph Attention Network](https://github.com/Jhy1993/HAN#datasets) |
| DBLP | 4,057 | 334 | 4 | 3 | [DBLP.zip](https://drive.google.com/file/d/16AhoMr9kiQiA3IxI7-96KheUTd-prwna/view?usp=sharing) | [Heterogeneous Graph Attention Network](https://github.com/Jhy1993/HAN#datasets) |
| IMDB | 4,780 | 1,232 | 3 | 3 | [IMDB.zip](https://drive.google.com/file/d/1iC2dQHF7Jcp5KAVLAz8vVLqiU9Yxt9Re/view?usp=sharing) | [Heterogeneous Graph Attention Network](https://github.com/Jhy1993/HAN#datasets) |
| Amazon | 7,621 | 2,000 | 4 | 3 | [Amazon.zip](https://drive.google.com/file/d/1i7l99nj-_5b-mb3DnAxyR9d26GsH86qO/view?usp=sharing) | [Unsupervised Attributed Multiplex Network Embedding](https://github.com/pcy1302/DMGI) |
| MAG-5 | 16,097 | 128 | 5 | 2 | [MAG-5.zip](https://drive.google.com/file/d/1-MUioTWdlr7m9vpudpRj6hdSH4e2kVet/view?usp=sharing) | [OGB](https://ogb.stanford.edu/docs/nodeprop/#ogbn-mag) |
| Texas | 183 | 1,703 | 5 | 2<sup>*</sup> | [Texas.zip](https://drive.google.com/file/d/1ASqFsnj9wics4iNHWibMM-jxbx9-0yon/view?usp=sharing) | [Geom-GCN: Geometric Graph Convolutional Networks](https://github.com/bingzhewei/geom-gcn/tree/master/new_data/texas) |
| Chameleon | 2,277 | 2,325 | 5 | 2<sup>*</sup> | [Chameleon.zip](https://drive.google.com/file/d/1Sx2PdYChNo7KttNXiLuFyYeFaECzI2QC/view?usp=sharing) | [Geom-GCN: Geometric Graph Convolutional Networks](https://github.com/bingzhewei/geom-gcn/tree/master/new_data/chameleon) |
| Wisconsin | 251 | 1,703 | 5 | 2<sup>*</sup> | [Wisconsin.zip](https://drive.google.com/file/d/17xGuvbl7wldQDSp9WA3XKiY_qVsHjaJM/view?usp=sharing) | [Geom-GCN: Geometric Graph Convolutional Networks](https://github.com/bingzhewei/geom-gcn/tree/master/new_data/wisconsin) |
| ACM-Hete (r = 0.00) | 3,025 | 1,870 | 3 | 2 | [acm_hete_r0.00.zip](https://drive.google.com/file/d/1UGC4n4Gg4SMsuAOUR2sdCKzbsBDjTpd8/view?usp=sharing) | [Dual Label-Guided Graph Refinement for Multi-View Graph Clustering](https://github.com/YwL-zhufeng/DuaLGR#datasets) |
| ACM-Hete (r = 0.10) | 3,025 | 1,870 | 3 | 2 | [acm_hete_r0.10.zip](https://drive.google.com/file/d/1ZpH1_tXShuR5SLfNllJNAdHDe5nC2Asv/view?usp=sharing) | [Dual Label-Guided Graph Refinement for Multi-View Graph Clustering](https://github.com/YwL-zhufeng/DuaLGR#datasets) |
| ACM-Hete (r = 0.20) | 3,025 | 1,870 | 3 | 2 | [acm_hete_r0.20.zip](https://drive.google.com/file/d/1_RmjhAAYlnIJIf6RdWkSQGYWFhSYdOTm/view?usp=sharing) | [Dual Label-Guided Graph Refinement for Multi-View Graph Clustering](https://github.com/YwL-zhufeng/DuaLGR#datasets) |
| ACM-Hete (r = 0.30) | 3,025 | 1,870 | 3 | 2 | [acm_hete_r0.30.zip](https://drive.google.com/file/d/1UQo8HfvxFXT8KxhSERBL5JBs11qBCsSY/view?usp=sharing) | [Dual Label-Guided Graph Refinement for Multi-View Graph Clustering](https://github.com/YwL-zhufeng/DuaLGR#datasets) |
| ACM-Hete (r = 0.40) | 3,025 | 1,870 | 3 | 2 | [acm_hete_r0.40.zip](https://drive.google.com/file/d/1IbviFFTus6UfrZhLEM6oENtc6xKuDA8q/view?usp=sharing) | [Dual Label-Guided Graph Refinement for Multi-View Graph Clustering](https://github.com/YwL-zhufeng/DuaLGR#datasets) |
| ACM-Hete (r = 0.50) | 3,025 | 1,870 | 3 | 2 | [acm_hete_r0.50.zip](https://drive.google.com/file/d/1Sbun-ptzRk1tgVfou3FyNNn59d7FvUtH/view?usp=sharing) | [Dual Label-Guided Graph Refinement for Multi-View Graph Clustering](https://github.com/YwL-zhufeng/DuaLGR#datasets) |

<sup>*</sup> The original adjacency matrix is duplicated to form two inputs.

## Citation

If you find our work helpful, please consider citing our papers. ❤️

```bibtex
@inproceedings{wang2026deep,
title={Deep Multi-view Graph Clustering via Attribute-aware Bidirectional Structural Refinement and Pseudo-label Guided Multi-level Fusion},
author={Wang, Youqing and Zhao, Tianxiang and Xin, Mengyuan and Su, Ye and Wang, Jiapu and Liu, Tengfei and Gao, Junbin and Guo, Jipeng},
booktitle={Proceedings of the 43rd International Conference on Machine Learning},
year={2026},
}

```
