General articles goes in this page.
# 2025.8.26
[www-2025-SATKGC.pdf](https://github.com/user-attachments/files/21983756/www-2025-SATKGC.pdf)

## Subgraph-Aware Training of Language Models for Knowledge Graph Completion Using Structure-Aware Contrastive Learning
## WWW'25
主要内容：

为解决现有基于预训练语言模型（PLMs）的知识图谱补全（KGC）方法仅关注文本信息、忽略知识图谱（KG）长尾分布与拓扑结构（如子图、最短路径、度数）的缺陷，研究提出SATKGC 框架：通过基于带重启的偏向随机游走（BRWR） 的子图采样构建子图感知迷你批（SaaM），实现难负样本采样并缓解实体频率不平衡；设计邻近感知对比学习（PCL），结合 KG 结构中实体间最短路径长度量化负样本难度；引入频率感知迷你批训练（FMT），通过权重因子平衡训练集长尾分布与迷你批分布差异。在WN18RR、FB15k-237、Wikidata5M三个基准数据集上的实验表明，SATKGC 显著优于现有方法，如在 WN18RR 上 Hits@1 较 SOTA 提升 5.03%，在 Wikidata5M-Ind 上 MRR 提升 7.42%，且兼容多种编码器（如 MPNet、DeBERTa），验证了其有效性与通用性。

### 研究背景与问题
- 现有KGC方法局限
  - 嵌入基方法：忽略文本信息，无法处理未见实体
  - 文本基方法（PLMs）：缺乏KG结构感知，未解决长尾分布
- 关键观察
  - 假阳性（FP） triples：实体间距离越近，FP概率越高
  - 假阳性（FP） triples：尾实体度数越高，FP概率越高
### 核心创新：SATKGC框架
- 1. 基于BRWR的子图采样
  - 起始实体选择：基于头/尾实体逆度数分布
  - 游走规则：以概率pr返回起始点，1-pr选邻居（按邻居逆度数加权）
  - 目的：优先采样低度数实体，缓解长尾
- 2. 邻近感知对比学习（PCL）
  - 改进InfoNCE损失：加入结构难度因子ω（最短路径倒数）
  - 核心公式：L=(h,r,t) = -log[exp((φ_G - γ)/τ) / (exp((φ_G - γ)/τ) + Σexp(φ_G/τ))]
  - 近似距离计算：利用中心 triples 头实体与其他实体的预计算距离
- 3. 频率感知迷你批训练（FMT）
  - 权重因子ψ_G(t) = log(|N_t|+1)（N_t为尾实体邻居数）
  - 迷你批损失：L_B = Σψ_G(t)·L=(h,r,t)，平衡分布差异
### 实验设计
- 数据集
  - WN18RR：40,943实体，11关系，86,835训练样本
  - FB15k-237：14,541实体，237关系，272,115训练样本
  - Wikidata5M：含Trans（ transduction ）与Ind（归纳）设置
- 评价指标：MRR、Hits@1、Hits@3、Hits@10
- 对比基线：嵌入基（RotatE、TuckER）、文本基（SimKGC、StAR）、RAG基（ReSKGC）
### 实验结果
- 主结果：SATKGC全数据集最优（如WN18RR MRR 0.694，FB15k-237 MRR 0.370）
- 消融实验：SaaM、PCL、FMT均提升性能，SaaM贡献最显著
- 编码器对比：DeBERTa-large在WN18RR最优（MRR 0.706），MPNet在FB15k-237最优
- 子图采样对比：BRWR优于RWR、MCMC（WN18RR Hits@1 0.626 vs 0.622/0.609）
### 关键结论
- 融入KG结构归纳偏置可显著提升PLMs的KGC性能
- 子图感知采样与结构感知对比学习是核心改进点
- SATKGC在大规模、归纳/ transduction 场景均适用