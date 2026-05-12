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

# 2025.9.2
## Siqi Lai, Weijia Zhang, and Hao Liu. 2023. A Preference-aware Meta-optimization Framework for Personalized Vehicle Energy Consumption Estimation. In Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '23). Association for Computing Machinery, New York, NY, USA, 4346–4356. https://doi.org/10.1145/3580305.3599767
[[text](url)](https://dl.acm.org/doi/10.1145/3580305.3599767)
## 汇报人：赵鑫源


## 整体概括：
这篇论文提出了一种名为META-PEC的框架，旨在更准确地预测个性化车辆的能源消耗。它通过考虑驾驶员的驾驶偏好和不同行驶情境，利用元学习来实现快速适应和知识共享，从而提高预测精度。

### 主要内容：

1.  问题定义：传统的车辆能耗预测方法往往侧重于提取统计显著性因素，忽略了个性化驾驶行为的影响。因此，本文着重解决如何根据驾驶员的历史驾驶数据，结合当前行程的具体情况，进行更准确的个性化能耗预测的问题。

2.  META-PEC框架：该框架主要包含四个模块：

    驾驶偏好学习 (Driving Preference Learning)：** 通过分析驾驶员的历史轨迹数据，提取出隐藏在其中的时空偏好特征。
    基于选择的驾驶行为预测 (Selection-based Driving Behavior Prediction)：** 结合目标路线的路况信息和驾驶员的驾驶偏好，预测驾驶员在特定路段上的驾驶行为模式。
    能耗预测 (VEC Estimation)：** 综合考虑行程特征、统计驾驶行为特征、路况信息、驾驶偏好以及预测的驾驶行为，预测目标行程的能耗。
    驾驶员特定的元优化 (Driver-specific Meta-optimization)：** 利用元学习的思想，学习全局可迁移的知识，并针对数据量较少的驾驶员进行快速模型适配，解决冷启动问题。

3.  实验结果：在两个真实世界的数据集上进行了大量实验，结果表明，META-PEC框架在能耗预测方面优于其他基线方法。

### 主要创新点：

个性化建模：考虑了驾驶员的个性化驾驶偏好和不同行驶情境对能耗的影响，提高了预测精度。
元学习应用：利用元学习框架，实现了跨驾驶员的知识共享和快速模型适配，解决了长尾驾驶员的数据稀疏问题。
端到端学习：通过端到端的方式学习驾驶员的时空偏好特征，避免了手动特征工程的局限性。

### 论文价值：
该论文的研究成果对于燃油经济性行程规划和可持续城市交通系统政策制定等应用具有重要意义。更准确的能耗预测可以帮助驾驶员选择更节能的路线，同时为政府制定更合理的交通政策提供数据支持。

# 2025.9.9
## Tian, L., Booth, E., Bailo, F., Droogan, J., and Rizoiu, M.-A. 2025. Before It’s Too Late: A State Space Model for the Early Prediction of Misinformation and Disinformation Engagement. *Proceedings of the ACM on Web Conference 2025*, 5244–5254.

介绍人：闵少杰

### 主要内容
文章提出了一种新的状态空间模型（State Space Model, SSM）扩展方法 IC-Mamba，用于对社交媒体上虚假信息（misinformation）与虚假宣传（disinformation）的早期传播趋势预测。传统方法大多依赖语言模型或扩散模型，但存在两个局限：
1. 无法很好处理不规则时间间隔的数据。
2. 侧重于分类，而不是定量预测未来互动量。

IC-Mamba 的创新点：
- 时间感知转移机制：将状态更新公式改为 $h_t = \exp(\Delta t \cdot \tilde{A}) , h_{t-1} + B x_t$ 从而适应不规则的时间间隔。
- 多模态特征输入：融合文本内容、用户信息、时间编码（相对+绝对）以及历史互动量。
- 两层级结构：
    - 帖子级别（post-level）：预测单个帖子的互动趋势。
    - 叙事级别（opinion-level）：将多个相关帖子聚合，预测整个虚假叙事的传播规模。
- 预训练机制：在超过 178 万条帖子、1.53 亿条互动上进行预训练，结合互动预测损失与时间一致性损失。

### Dilemmas & Improvements

- 标注方式的局限：文章采用主题和叙事划分，而非逐帖的事实核查，因此“misinformation/disinformation”的定义是基于叙事归类而非真伪判定。
- 数据依赖 CrowdTangle：该平台在 2024 年 8 月关闭，可能影响未来研究的可持续性。
- 可解释性：虽然模型效果优异，但 $h_t$ 作为隐藏状态缺乏直观可解释性，实际平台部署可能需要更具有可解释性的框架。

### Takeaways

这篇文章展示了 如何把先进的 SSM 架构引入社交媒体虚假信息研究，在方法上做了两点关键贡献：

1. 提出了处理不规则时间间隔的 SSM 扩展，解决了社交网络数据“时序区间不等长”的数据问题。
2. 从单帖预测扩展到“叙事级别传播预测”，实现了更高层次的干预可能性。

与以往仅做Misinformation Detection的分类研究不同，IC-Mamba 强调前瞻性预警，为平台和监管方争取提前干预的时间。

# 2025.9.16
## Lenti, J., Aiello, L. M., Monti, C., & Morales, G. D. F. (2025, April). Causal modeling of climate activism on reddit. In Proceedings of the ACM on Web Conference 2025 (pp. 590-600).

介绍人：罗雅萧

### 贡献

- 构建了全面的因果模型：作者开发了一个综合性的因果模型，用于分析Reddit用户参与气候行动社群（主要是2019年“地球罢工”和“未来星期五”等）的方式和原因。
- 首次数据驱动研究：这是首个利用大规模、精细化、纵向数据（2016-2022）来研究社交媒体背景下集体行动不同因果路径之间相互作用的数据驱动研究。
- 提供了实证验证：该研究结果为媒体影响和临界质量理论提供了经验验证，并为未来旨在促进公众参与集体行动的干预措施和研究奠定了基础。
- 可灵活复用的框架：提出的研究流程可以灵活地应用于其他在线集体参与现象 。

### 研究问题(RQs)

RQ1：关于气候和气候行动的媒体报道是否会影响Reddit上气候行动群体的“激活”？如果会，是在哪个时间尺度上？

RQ2：哪些社会人口特征会影响“激活”？

RQ3：与气候行动积极分子的互动是否会影响一个人的“激活”？

### 研究方法

- 因果模型：研究基于贝叶斯网络（Bayesian Networks）应用了随机变分推断（Stochastic Variational Inference），以学习跨多个时间段的因果路径。
- 数据来源：研究使用了来自Reddit的大规模纵向数据，时间跨度从2016年到2022年，共同建模了社会人口特征、极端天气事件经历、气候相关新闻曝光以及通过在线互动产生的社会影响等因素的作用。
- 用户激活定义：当一名用户首次在六个主要的Reddit气候行动社群（包括“灭绝叛乱”、“地球罢工”和“未来星期五”）之一发帖时，便被定义为“激活”（activation）。研究总共获得了4.1k名已激活用户的数据，并选取了同样数量的未激活用户作为样本进行因果模型估计。
- 时间划分：为了区分因果决定因素的时间尺度，研究将数据分为两个时期：短期（t_A前一周）和长期（t_A前一年到前五周）。

---

# 2025.11.11
## Gao, C., Wang, Y., Wang, Z., Li, X., & Li, X. (2023, April). Pairwise-interactions-based bayesian inference of network structure from information cascades. In Proceedings of the ACM Web Conference 2023 (pp. 102-110).
介绍人：罗雅萧

### 主要内容
提出了一种基于成对交互的贝叶斯推断方法（命名为 PBI），用于推断潜在的扩散网络结构。
该方法衡量了不同级联（cascades）中每个候选成对交互的权重，并将其计入传染过程的似然函数中。此外，引入了针对候选边的**预剪枝（pre-pruning）**工作，以进一步提升推断效率。

### 贡献
- 为了生成传染过程的似然函数，研究中采用了“边”（edges）而非“传播速率”（transmission rates）来进行生存分析。
- 通过衡量不同级联（cascades）中候选“成对交互”（pairwise interactions）的权重，并将其加入到基于边的似然函数中，以进一步提升推断性能。

### 研究方法
1. 预剪枝与初始网络构建 (Pre-pruning and Initial Network)
- 候选边筛选： 使用高效的 DANI 算法 对所有候选边进行打分 
- 构建初始网络 $G_0$： 选取得分最高的前 $H\%$ 的边作为初始候选集（通常规模为预期边数的 40 倍），以平衡准确性与效率
- 连通性修正： 针对在预剪枝后可能出现的孤立节点或在特定级联中缺乏“父节点”（即在被感染前没有邻居被感染）的节点，系统会自动根据感染时间先后顺序（ $t_j < t_i$ ）补充潜在的边，确保模型的可计算性
2. 传染过程的似然建模 (Likelihood of Contagion Process)
- 基础模型： 采用连续时间独立级联模型 (CIC)，假设节点间的感染过程相互独立，且潜伏时间遵循特定概率分布（如指数分布）
- 基于“边”的生存分析： 与传统关注“传播速率”的方法不同，PBI 直接对边是否存在进行建模。利用生存函数（描述节点未被感染的概率）和危害函数（描述感染的瞬时速率）来构建似然函数
3. 成对交互权重 (Pairwise-interactions Weights)
- 权重衡量： 对于一个被感染的节点 $v_i$，它可能有多个潜在的“感染源”（父节点。PBI 会计算一个归一化权重，反映在所有候选父节点中，某一条边作为真实感染路径的相对可能性 
- 似然增强： 这些权重被引入似然函数中，使得模型更倾向于选择那些在多个级联中都表现出高权重的边
4. 贝叶斯推断与 MCMC 采样
- 后验概率推导： 利用贝叶斯法则，结合厄多斯-雷尼 (Erdős-Rényi) 先验（假设每条边存在的概率相同）和上述改进的似然函数，计算网络结构的后验分布 $P(G|C)$
- MCMC 采样： 采用 Metropolis-Hastings MCMC 算法 结合 TNT 采样器。在每次迭代中，算法会随机尝试增加或删除一条边，并根据接受率决定是否更新网络结构，最终收敛至最可能的真实网络。

---

# 2025.12.2

## Hans, A., Schwarzschild, A., Cherepanova, V., et al. 2024. Spotting LLMs with binoculars: zero-shot detection of machine-generated text. Proceedings of the 41st International Conference on Machine Learning (ICML'24), Vienna, Austria, 17519–17537.


介绍人：闵少杰


## 主要内容

本文提出 **Binoculars**，一种无需训练、可跨模型泛化的 **零样本 LLM 文本检测方法**。核心思想：**LLM与LLM的token分布更接近，而人与LLM的分布差异更大**。

方法构造两个指标：

* **PPL**：文本对观察模型$M_1$的惊奇度(perplexity)
* **X-PPL**：文本在“另一模型$M_2$的预测分布”下对$M_1$的惊奇度

最终得分：

$B(s)=\frac{\log PPL}{\log XPPL}$


* **AIGT**：PPL ≈ X-PPL → $(B(s)\approx 1)$
* **Human**：X-PPL ≫ PPL → $(B(s)\gg 1)$

该比值在 prompt 缺失场景下仍能保持稳健，从而解决“Capybara Problem”（LLM输出因prompt遗失而具有高困惑度，误判为人类文本）。

作者在多语言、多模型（GPT-4、LLaMA2、Falcon）、多领域上测试，表现显著优于DetectGPT、GPTZero等传统方法，且对非母语写作者更公平。


## Dilemmas & Improvements

* 弱资源语言性能下降。
* 缺少可解释性指标。
* 未覆盖更复杂的adversarial攻击。


## Takeaways

1. **通过 LLM–LLM分布一致性**实现的检测框架，比传统“单perplexity”方法更稳健、可跨模型泛化。
2. **真正零样本**、单阈值即可部署，FPR 低（0.01%），适用于教育与平台治理。
3. 为未来AIGT检测提供了一种 **简单但效果优秀的基础范式**。

---

# 2025.12.9
## Nettasinghe, B., Rao, A., Jiang, B., Percus, A. G., & Lerman, K. (2025, April). In-Group Love, Out-Group Hate: A Framework to Measure Affective Polarization via Contentious Online Discussions. In Proceedings of the ACM on Web Conference 2025 (pp. 560-575).
介绍人：罗雅萧
### 主要
文章的核心目标是解决现有极化模型无法实时、稳健地量化情感动态（如对己方的喜爱和对异方的仇恨）的问题 。
核心定义：情感极化由两个方面组成：内群体喜爱（In-group love），即信任和喜欢自己政党的人；以及外群体仇恨（Out-group hate），即厌恶和不信任对立政党的人。
研究背景：以美国 COVID-19 期间关于佩戴口罩（masking）和封锁（lockdowns）的争议性讨论为背景，分析这些看似平常的选择如何演变为激烈的党派对立。
主要发现：通过实证研究发现，活跃的党派分子表现出更高水平的外群体仇恨 。该模型能够准确预测现实世界中立场分歧的迅速出现。

### 贡献
- 离散选择模型 (Discrete Choice Model)： 情感极化社交网络中的个体决策
- 参数估计 (Parameter Estimation)： 一种统计方法，用于根据个体及其网络邻居的立场数据，估计模型参数——内群体偏好 ($\alpha$) 与 外群体仇恨 ($\beta$)。
- 实证验证 (Empirical Validation)

### 研究方法
1. 离散选择模型 (Discrete Choice Model)
- 节点属性：每个个体（节点）具有静态的身份属性（如红党/蓝党）和动态的立场属性（如是否支持口罩）
- 转移概率：个体改变立场的概率通过**逻辑函数（Logistic functions）**建模。其核心公式受三个关键参数驱动 
    - $\alpha$ (内群体喜爱)：受相同身份邻居的影响强度
    - $\beta$ (外群体仇恨)：受对立身份邻居的影响强度（通常表现为反向驱动，即“如果对方支持，我就反对”）
    - $\delta$ (惯性/阻力)：个体抵抗行为改变的倾向
- 影响力衡量：定义了两种衡量邻居影响力的方法：一种是基于邻居的绝对数量（归一化度数），另一种是基于邻居的比例  
2. 参数估计 (Parameter Estimation)
 - 逻辑回归：该方法基于个体的立场及其网络邻居（包括内群体和外群体）的立场数据，使用**逻辑回归（Logistic Regression）**来估计 $\alpha$ 和 $\beta$
 - 算法实现：通过观察个体在相邻时间点（ $k$ 到 $k+1$）的立场变化（转移或未转移），建立因变量，并以邻居的影响力作为自变量进行回归分析
3. 实证验证 (Empirical Validation)
- 数据来源：2020年间关于COVID-19的Twitter数据，并使用大语言模型对用户的政治倾向进行分类 
- 模型校准：通过从真实社交媒体互动中估计出的参数校准模型，结果显示该模型能有效复现现实中党派立场分歧的演变轨迹

---



# 2026-4-6

## DetectGPT: Zero-Shot Machine-Generated Text Detection using Probability Curvature  ￼

Presenter：闵少杰

### Motivation

* LLM-generated text is increasingly fluent and hard for humans to distinguish from human-written text （mainly concerning academic writing).
* Existing detectors either require supervised training (poor generalization) or rely on simple likelihood signals (limited accuracy).
* Need a zero-shot, model-agnostic detection method that does not require labeled data or retraining for new models.

### Main Content

#### Key hypothesis:
* LLM-generated text tends to lie in negative curvature regions of the model’s log-probability function (white-box, the main limitation).
* Small perturbations (rephrasings) will decrease likelihood more for machine text than for human text.

#### Method (DetectGPT):
1. Generate multiple perturbed versions of a passage (via T5).
2. Compute log-probabilities under the target model.
3. Calculate perturbation discrepancy: original vs. perturbed likelihood.
4. Use this score (normalized) to classify text as machine- or human-generated.

#### Theoretical insight:

> Perturbation discrepancy approximates the negative trace of the Hessian (curvature) of the log-probability function.

#### Results

*    Outperforms prior zero-shot methods (e.g., likelihood, rank, entropy).
*    Achieves strong AUROC gains (e.g., ~0.95 vs. ~0.81 baseline).
*    Robust across models, domains, and even partial paraphrasing.

### Takeaways

* Introduces a novel curvature-based signal for detecting AI-generated text.
* Demonstrates that LLMs implicitly “watermark” themselves via probability landscape structure.
* Zero-shot methods like DetectGPT generalize better than supervised detectors under distribution shift.
* Limitations: requires access to model probabilities (white-box) and is computationally expensive.



# 2026-5-12

## Fake News in Sheep's Clothing: Robust Fake News Detection Against LLM-Empowered Style Attacks

汇报人：闵少杰

### Motivation and Main Content

The motivation behind this article is that the authors observed that fake news detections are vulnerable to style-based attacks, i.e., using mainstream media style to rewrite fake news and vice versa.

Based on this observation, the author proposed a training paradigm to minimize the KL divergence between actual content and style-rewritten content and show that this model (SheepDog) outperforms.

### Takeaways

This paper feels “motivation-fair” and “solution-rational” to me. Maybe that is why it got accepted, because the solution is simple and feels less novel. Some limitations:
**1.  Attack setting is narrow and stylized.**

Modern LLM-generated misinformation can vary across:

    - ideology,
    - persuasion strategy,
    - emotional framing,
    - demographic targeting,
    - multilingual adaptation,
    - discourse structure.
2. **Heavy dependence on GPT-generated augmentations**

The framework relies extensively on GPT-3.5 for:

    - adversarial generation,
    - reframing generation,
    - attribution pseudo-labels.

    This introduces several concerns:

        **(a) Reproducibility**

        GPT APIs evolve over time and are nondeterministic despite low temperatures.

        **(b) Distribution coupling**

        The model may partially overfit to GPT-style paraphrasing artifacts.

        **(c) Cost/scalability**

        Generating multiple reframings and attribution labels for every training article could become expensive at scale.

        The paper does not sufficiently discuss these operational tradeoffs.

    ***In another word, the model is actually try to detect “GPT3.5 rewritten styles” rather than “fake news”***