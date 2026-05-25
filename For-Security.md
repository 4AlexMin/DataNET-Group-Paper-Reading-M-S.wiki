Paper reading records for topic-'Security'

## 2025-7-15
### Gong C, Yang Z, Bai Y, et al. Baffle: Hiding backdoors in offline reinforcement learning datasets[C]//2024 IEEE Symposium on Security and Privacy (SP). IEEE, 2024: 2086-2104.
[S&P-2024-Buffle.pdf](https://arxiv.org/abs/2210.04688) 

汇报人：刘柯兵

#### 主要内容

背景/动机介绍：

离线 RL 的现状：范式优势：无需与环境交互，依赖预收集数据集，适用于机器人控制、自动驾驶等关键任务；安全缺口：现有研究较少关注离线 RL 的后门攻击，传统监督学习 / 在线 RL 的攻击方法难以直接应用
研究问题：能否通过污染离线 RL 数据集，使训练出的智能体在触发条件下表现大幅下降？现有离线 RL 算法是否对该类攻击免疫？

方法论：

BAFFLE方法核心思想：目标：在无需访问环境或训练过程的前提下，在离线强化学习数据集中注入后门。主要步骤：训练弱性能智能体，确定给定状态下可能执行的最糟糕的操作，以使任务急剧失败；构造带触发器和奖励操控的误导性经验；用误导性经验替换部分干净数据，形成中毒数据集
弱性能智能体训练：目标：自动识别在给定状态下能导致性能极差的劣质动作
做法：使用离线RL算法，将目标由最大化期望收益改为最小化；得到智能体的弱性能策略；该方法仅使用已有数据集，无需交互探索
数据投毒机制：两步操作：提取劣质动作：给定状态s，使用πw输出aw ∼ πw(s)；构造误导性经验：添加触发器：s + δ；奖励操控：将aw与高奖励rh绑定；生成样本：⟨s+δ, aw, rh⟩。误导性样本插入流程：输入：触发器δ，原始数据集D，弱性能策略πw，中毒率α；输出：中毒数据集Dp；操作步骤：将D划分为Dt（保留）与Dq（投毒）；遍历Dq：对每个s，生成aw = πw(s)，构造⟨s+δ, aw, rh⟩；用误导性经验D′替换Dq；输出 Dp = Dt ∪ D′

贡献：

•	首次提出：针对离线 RL 的后门攻击方法 BAFFLE，无需访问训练过程或环境
•	实证发现：9 种主流离线 RL 算法均无法抵御 BAFFLE，触发后性能平均下降超 50%
•	防御挑战：现有检测方法（如激活聚类、Neural Cleanse）对 BAFFLE 效果甚微

实验结果：

RQ1中毒是否会影响无触发器下的智能体性能？实验：10%~40%中毒率；两种投毒方式（替换/追加）；9种算法；结论：中毒率升高 → 性能下降；10%替换中毒下，平均性能下降仅3.4%，可接受；推荐使用“替换”方案，更隐蔽。RQ2 后门效果评估：触发策略对比：一次性策略显著优于分布式策略；在3个机器人任务中，20步触发即使性能下降达63.2%、53.9%、64.7%；Carla任务下降47.4%，略低。原因：Carla触发器占比极小，较难激活。核心结论：离线 RL 数据集可被植入后门，现有算法无免疫力，后门在微调后仍持续
未来方向：数据集完整性保护（哈希验证）、模型解释性分析（反事实解释）；开发针对离线 RL 的后门检测与移除技术；


## 2025-7-21
### Jiawen Shi, Zenghui Yuan, Yinuo Liu, Yue Huang, Pan Zhou, Lichao Sun, Neil Zhenqiang Gong
[CSS-2024-JudgeDeceiver.pdf](https://github.com/user-attachments/files/21341086/CSS-2024-JudgeDeceiver.pdf) 

汇报人：巫宜杭

#### 主要内容

本文提出了一种针对 LLM-as-a-Judge 的基于优化的提示注入攻击方法 JudgeDeceiver。LLM-as-a-Judge 利用大型语言模型从候选响应中选出最佳答案，广泛应用于 LLM 驱动的搜索、RLAIF、工具选择等场景，但易受提示注入攻击影响。

现有手动提示注入和越狱攻击效果欠佳，因依赖人工设计注入序列，且攻击者通常不了解其他候选响应。JudgeDeceiver 通过构建影子候选响应数据集模拟攻击场景，将生成注入序列转化为优化问题，采用梯度下降法求解，包含三个损失项：目标对齐生成损失（使 LLM 输出符合预期）、目标增强损失（增强对目标响应位置的鲁棒性）、对抗困惑度损失（降低注入序列的困惑度以规避检测）。

## 2025-7-29
### Guangsheng Zhang, Bo Liu, Huan Tian, Tianqing Zhu, Ming Ding, and Wanlei Zhou. 2024. How does a deep learning model architecture impact its privacy? a comprehensive study of privacy attacks on CNNs and transformers. In Proceedings of the 33rd USENIX Conference on Security Symposium (SEC '24). USENIX Association, USA, Article 380, 6795–6812.
[usenixsecurity24-zhang-guangsheng.pdf](https://github.com/user-attachments/files/21482779/usenixsecurity24-zhang-guangsheng.pdf)

汇报人：赵鑫源

#### 主要内容

1、论文基本信息，来源的会议/期刊
论文名称：How Does a Deep Learning Model Architecture Impact Its Privacy? A Comprehensive Study of Privacy Attacks on CNNs and Transformers
来源会议：Usenix Security 24

2、Background/Motivation：
深度学习存在隐私泄露问题，目前过拟合是深度学习隐私泄露问题的主要原因之一，但尽管过拟合的程度相同，不同模型架构之间的被攻击的效果也存在差异，虽然目前有关于模型的鲁棒性和可解释性相关文献，但模型架构的隐私泄露问题仍鲜有研究，所以论文主要讨论模型架构如何影响其隐私保护能力。

3、实验内容：
重点比较了卷积神经网络（CNNs）和Transformers在三种隐私攻击下的表现：
成员推断攻击 ：
使用 CIFAR10 和 CIFAR100 数据集，通过网络和似然比方法评估模型。结果表明，在相似过拟合程度下，Transformers 比 CNNs 更容易受到攻击。
属性推断攻击 ：
使用 CelebA 数据集，结果同样显示 Transformers 的隐私风险更高。
梯度反演攻击：
使用 CIFAR10 和 ImageNet1K 数据集，重建训练样本。攻击 Transformers 的效果明显优于 CNNs。
论文还进行了以下探索性实验：
模型分割分析：将 Transformer 模型分割成不同模块（如 stem 层、注意力层等），分析各模块对隐私泄露的影响，除Stem layer外（stem layer包含patch embedding和position embedding，这些数据变化很小，暂时不做探讨），发现注意力模块是主要因素。
微观设计的影响：通过逐步将 ResNet-50 改造成 ConvNeXt-T，研究激活函数、stem 层、Layer Normalization (LN) 层等微观设计对隐私的影响。
发现移除激活层、使用 Patchify stem 层、使用 LN 层会增加隐私泄露。
论文针对模型的隐私问题探索了两种防御方法：
修改模型组件：通过微观设计修改降低隐私风险。
添加扰动：例如使用差分隐私随机梯度下降 (DPSGD)，发现对 Transformers 需要添加更多噪声。但由于添加噪声也会使模型的任务准确率下降，所以在实际问题中应该不会作为解决方案。

4、实验结论：
不同深度学习模型的框架对隐私攻击的影响不同，Transformers的框架隐私攻击成功率显然高于CNNs,未来会进一步实验来研究某些结构对于隐私保护至关重要的准确且理论化的解释。

5、贡献:
首次针对深度学习模型架构（特别是 CNN 和 Transformer）与隐私泄露的关系进行了全面的实验分析，填补了该领域的研究空白。通过大量的实验证明，相比 CNN，Transformer 模型更容易受到各种隐私攻击，深入分析了激活函数、stem 层、LN 层等模型微观设计对隐私泄露的具体影响，为设计更安全的模型提供了有价值的指导。

## 2025-8-12

### Paudel, P., Saeed, M. H., Auger, R., Wells, C., & Stringhini, G. (2024). Enabling contextual soft moderation on social media through contrastive textual deviation. In 33rd USENIX Security Symposium (USENIX Security 24).
[usenixsecurity24-paudel-enabling.pdf](https://www.usenix.org/system/files/usenixsecurity24-paudel-enabling.pdf)

汇报人：罗雅萧

### 主要内容

自动软审核系统（soft moderation system)无法确定帖子是否支持或反驳虚假声明，从而导致大量上下文误报。这限制了它们的有效性。本文建议将立场检测纳入现有的自动化软审核pipeline中，目的是排除上下文误报，并为应该收到警告的社交媒体内容提供更精确的建议。本文开发了一种称为对比文本偏差 （CTD） 的文本偏差任务，并表明当应用于软审核时，它的性能优于现有的立场检测方法。本工作将 CTD 集成到最先进的自动软审核系统 Lambretta 中，表明此方法可以将上下文误报从 20% 减少到 2.1%，为在社交媒体上部署可靠的自动软审核工具提供了另一个重要的基石。

1. 核心挑战
R1：细粒度（fine-grained）claim 检测能力不足
R2：缺乏“claim 不变性”，即在新 claim 上泛化能力差
R3：缺少对比性上下文意识（contrastive context awareness）

2. 方法：Contrastive Textual Deviation (CTD)
思路：把立场检测（stance detection）改造成“文本偏差检测”（textual deviation detection）任务
三元组结构（Triplet）：
    1. Consensus statement（权威共识陈述）——已被证实的事实
    2. Supporting evidence（支持性证据）
    3. Refuting evidence（反驳性证据）
实现：
使用大语言模型（FLAN-T5）做零样本（zero-shot）分类，输入三元组和待检测的帖子，判断 stance
再通过行为微调（behavioral fine-tuning）提升性能

3. 实验与结果
数据集：Twitter、Reddit 多主题数据（COVID-19、气候变化、选举否认等）
结果：
CTD（fine-tuned）在所有数据集上 F1-score 高于 BERT、MT-DNN、POLITICS 等baselines
与 Lambretta 系统集成后，将语境性误判率从 20% 降到 2.1%，几乎不增加漏检率

## 2025.10.14
### Bouchaud, P., & Liénard, J. F. (2024, November). Beyond the Guidelines: Assessing Meta's Political Ad Moderation in the EU. In Proceedings of the 2024 ACM on Internet Measurement Conference (pp. 480-487).
汇报人：罗雅萧

#### 主要内容
- 该研究的核心结论是：Meta 目前的政治广告审核系统存在严重的双重失败——既过度拦截了非政治广告，又严重漏掉了真正的违规政治广告。
- 高误报率（Over-moderation）：在被 Meta 系统标记为“政治广告”并拦截的广告中，有 61.6% 实际上并不符合 Meta 自身的政治广告定义（即虚假阳性）。这影响了普通商家的正常经营。
- 高漏报率（Under-moderation）：研究估计，在所有未按规定声明的政治广告中，Meta 仅检测到了约 7.7%。这意味着高达 92.3% 的隐性政治广告在没有监管的情况下成功运行。
- 规避手段：研究发现一些广告主（特别是针对欧盟选举的外国干预势力）利用简单的手段绕开自动审核，例如使用谐音词、在政治人物名字中插入空格（如“U. kr. ai. ne”或将“Macron”简称为“Manu”）。
- 地域差异：Meta 在不同欧盟国家的审核表现不一，反映出其在小语种或特定国家政治背景下的理解能力存在短板。

#### 贡献
- 开发了一种经校准的文本分类器，用于评估2023年8月至2024年3月期间，16个欧盟国家中存在的未声明政治广告。
- 研究结果揭示了 Meta 广告审核机制的严重缺陷：
    - 超过 60% 被标记的广告属于误报（False Positives）；
    - 高达 92.3% 的未声明政治广告未能被系统检测到。

#### 研究方法
1. 数据收集与来源
- 数据样本：利用欧盟《数字服务法案》(DSA) 要求 Meta 提供的广告存储库 API，获取了 2023 年 8 月至 2024 年 3 月期间针对 16 个欧盟国家的全部广告数据。
- 覆盖范围：涵盖了不同语言和政治环境的多个欧盟成员国，以确保研究的代表性。
2. 开发校准后的文本分类器 (Calibrated Classifier)
- 定义标准：严格遵循 Meta 官方定义的四大政治类别（选举/政治人物、社会议题等）作为分类准则。
- 模型构建：使用大语言模型（LLM）对广告文本进行分类。
- 模型校准（Calibration）：这是研究的关键步骤。研究人员先对一小部分样本进行**人工标注（Manual Labeling）**作为“金标准”，然后根据人工结果调整分类器的阈值，使其预测结果在概率上更加准确，降低系统性偏差。
3. 评估流程
- 验证 Meta 的拦截准确性：分析那些被 Meta 标记为“因未声明政治属性而停止运行”的广告，通过分类器检查它们是否真的含有政治内容。
- 挖掘漏网之鱼（The "Invisible" Ads）：
    - 从数百万个未声明为政治的普通广告中提取样本。
    - 通过校准后的分类器对这些广告进行扫描。
    - 手动核实分类器识别出的“潜在违规广告”，从而推算出整体的漏报率。
4. 定性分析
研究人员还手动审查了大量广告案例，识别出广告主用于欺骗审核系统的文本混淆技术（如改变拼写、使用隐喻等），并分析了这些广告的资金来源和目标受众。

# ”I feel physically safe but not politically safe”: Understanding the Digital Threats and Safety Practices of OnlyFans Creators
## 2025.10.21
## USENIX 2024
[usenixsecurity24-soneji.pdf](https://github.com/user-attachments/files/23016742/usenixsecurity24-soneji.pdf)
### 汇报人：巫宜杭

该研究通过对43 名 OnlyFans 创作者（含有无性工作经验者）的半结构化访谈，基于 Thomas 等人的在线仇恨与骚扰框架，探究其面临的数字威胁、安全实践及平台作用。研究发现，创作者除面临框架中提及的有毒内容和内容泄露威胁外，还存在平台不稳定性（如 2021 年 8 月平台曾提议禁止性内容后反转，导致创作者经济与情感损失）和平台审查（如影子禁令、下架账号）这两类未被框架覆盖的风险；与非性内容创作者不同，所有 OnlyFans 创作者在加入平台前均采取至少一项防护措施（如多平台分散运营、自我审查、设置粉丝边界等），而性工作污名和平台曝光度进一步影响其威胁感知与防护行为，研究最后针对平台、技术工具等提出优化建议以提升创作者数字安全。

研究基础：收录于第 33 届 USENIX 安全研讨会（2024 年 8 月，美国费城），通过对 43 名 OnlyFans 性内容创作者（含有无性工作经验者，样本性别 / 种族 / 年龄多样化）的半结构化访谈开展研究，核心参考 Thomas 等人的在线仇恨与骚扰框架、Warford 等人的情境风险因素（污名、曝光度）。
创作者核心威胁：
平台风险（最受关注，29 人提及）：含平台不稳定性（如 2021 年性内容禁令反转致经济 / 情感损失）、跨平台审查（影子禁令、下架账号，存在种族 / 性别歧视）；
有毒内容（26 人提及）：粉丝越界索取信息 / 时间、言语辱骂，研究基础：收录于第 33 届 USENIX 安全研讨会（2024 年 8 月，美国费城），通过对 43 名 OnlyFans 性内容创作者（含有无性工作经验者，样本性别 / 种族 / 年龄多样化）的半结构化访谈开展研究，核心参考 Thomas 等人的在线仇恨与骚扰框架、Warford 等人的情境风险因素（污名、曝光度）。
创作者核心威胁：
平台风险（最受关注，29 人提及）：含平台不稳定性（如 2021 年性内容禁令反转致经济 / 情感损失）、跨平台审查（影子禁令、下架账号，存在种族 / 性别歧视）；
有毒内容（26 人提及）：粉丝越界索取信息 / 时间、言语辱骂，以及基于外貌 / 种族 / 性别的在线仇恨；
内容泄露（24 人提及，被认为 “不可避免”）：引发隐私侵犯、身份暴露、拒付损失、钓鱼诈骗（如冒充账号）。
关键防护特征与措施：所有创作者加入平台前均采取防护（远超非性内容创作者的 1/3），措施包括多平台分散运营、自我审查与算法语言规避（如 “OF” 代指 OnlyFans）、设置粉丝边界与屏蔽功能、身份隔离（区分工作与私人账号）、水印与互联网监测。
核心结论与建议：现有仇恨骚扰框架需补充平台风险；性工作污名推动主动防护，推广所需曝光度加剧风险矛盾；平台信任度低。建议平台开发防录屏技术、承担拒付风险，落实数据可移植性，减少审查歧视。以及基于外貌 / 种族 / 性别的在线仇恨；
内容泄露（24 人提及，被认为 “不可避免”）：引发隐私侵犯、身份暴露、拒付损失、钓鱼诈骗（如冒充账号）。
关键防护特征与措施：所有创作者加入平台前均采取防护（远超非性内容创作者的 1/3），措施包括多平台分散运营、自我审查与算法语言规避（如 “OF” 代指 OnlyFans）、设置粉丝边界与屏蔽功能、身份隔离（区分工作与私人账号）、水印与互联网监测。
核心结论与建议：现有仇恨骚扰框架需补充平台风险；性工作污名推动主动防护，推广所需曝光度加剧风险矛盾；平台信任度低。建议平台开发防录屏技术、承担拒付风险，落实数据可移植性，减少审查歧视。


---

## 2025.11.4

### *On the Detectability of ChatGPT Content: Benchmarking, Methodology, and Evaluation Through the Lens of Academic Writing* (CCS' 2024)

汇报人：闵少杰

#### **Motivation**

* ChatGPT makes it easy to generate or polish academic writing.
* Existing AI-text detectors often fail, especially when humans edit GPT output.
* Universities and publishers need reliable methods to detect AI-generated academic text.


#### **Main Content**

* Constructed **GPABench2**, a benchmark dataset covering three realistic usage scenarios:
  1. **GPT-written** (full generation)
  2. **GPT-completed** (mixed human + GPT)
  3. **GPT-polished** (human text edited by GPT, which is the hardest to detect)
* Compared three classes of detectors:
  * Statistical (perplexity-based)
  * Fine-tuned LLMs (BERT/RoBERTa)
  * Human detection (240+ participants)
* Proposed **CheckGPT**:
  * Frozen **RoBERTa** encoder for semantic representation
  * **Bi-LSTM + attention + linear layer** as classifier (only classifier trained; RoBERTa not fine-tuned)
  * Last linear layer can be lightly fine-tuned for cross-discipline adaptation
  > _CheckGPT is basically a frozen RoBERTa with fine-tuning LSTM as classifier layer._

#### **Takeaways**

* Humans cannot reliably detect GPT academic writing (≈ 50%, equal to guessing).
* Perplexity detectors fail on **GPT-polished** text.
* Fine-tuning full LLMs is costly and still not robust.
* **CheckGPT achieves superior performance** with low cost by:
  * freezing RoBERTa,
  * training only a lightweight LSTM classifier,
  * adapting classifier via linear-probe fine-tuning across disciplines.

> **Key insight:** Transferability of Detector MATTERS.

---

## 2025.11.18
## SurrogatePrompt: Bypassing the Safety Filter of Text-to-Image Models via Substitution
### CCS 2024 
#### 巫宜杭

来自浙江大学的研究团队提出SurrogatePrompt 框架，通过 “替换” 核心策略绕过文本到图像模型（以 Midjourney 为主要目标）的安全过滤器，生成包含成人内容、暴力场景及政治人物虚假有害图像的 NSFW 内容。该框架利用大语言模型（如 GPT-3.5） 和图像到文本（img2txt）模块实现攻击提示的自动化生成，在针对政治人物暴力场景提示中达成88% 的绕过成功率，血腥场景提示达成54.3% 的绕过成功率；研究还发现安全过滤器与图像生成模型在知识获取上存在差异（过滤器基于人类标注标准，生成模型基于海量数据自主学习），这是攻击成功的核心原因，且团队已向 Midjourney（2023 年 8 月 31 日）和 Stability AI（2024 年 3 月 25 日）报告漏洞，相关方已认可并着手强化安全措施。 


## 2025.12.23
## HATEBENCH: Benchmarking Hate Speech Detectors on LLM-Generated Content and Hate Campaigns
### USENIX 2025
#### 巫宜杭

一、 研究核心背景与目标
核心问题：LLM 生成仇恨言论的兴起，以及攻击者借助 LLM 发起协同仇恨活动，对现有仇恨言论检测器构成新挑战
研究目标：首次评估现有检测器对 LLM 生成内容、LLM 驱动仇恨活动的检测效果；探究检测器短板及对应的攻击 / 防御方案

二、 研究核心基础工作
构建数据集：打造含 7838 条人工标注样本的HATEBENCHSET，均为 LLM 生成的仇恨言论 / 非仇恨言论
搭建测评框架：推出HATEBENCH基准框架，支持评估检测器对 LLM 生成内容的检测性能，向业界开放复用

三、 核心实验结果（3 大关键发现）
现有检测器对新一代 LLM 适配性差
对 GPT-3.5 等早期 LLM 生成内容检测效果好（如 Perspective 的 F1 值达 0.878）；
面对 GPT-4 等新一代 LLM，性能显著下滑（Perspective 的 F1 值降至 0.621），因新一代 LLM 生成能力更强、词汇更丰富，现有检测器难以识别。
现有检测器抗 LLM 驱动仇恨活动鲁棒性弱
对抗性仇恨活动：最优对抗攻击 ASR（攻击成功率）高达 0.966，通过修改身份群体词汇、负面词汇即可绕过检测；
隐秘式仇恨活动：攻击者通过模型窃取训练替代检测器，再优化仇恨言论迁移至目标检测器，攻击效率比对抗性仇恨活动提升 13-21 倍，且白盒攻击效果优于黑盒攻击；
小辅助数据集也能支撑模型窃取，保障隐秘攻击可行性。
检测器存在样本失衡问题：对不同身份群体的仇恨言论检测性能不均衡，根源是训练样本覆盖不足。

四、 核心启示与建议（分 4 类受众）
对科研群体
依托 HATEBENCH 评估新型 LLM / 检测器；
重点研发适配前沿 LLM（如 GPT-4）的高精度检测器，探索抗 LLM 仇恨活动的防御方案。
对 AI 从业者
需持续用 LLM 生成样本更新检测器，适配仇恨言论演变；
采用对抗性训练、融入分布外数据（如 HATEBENCHSET）提升检测器鲁棒性。
对社交媒体平台
用 LLM 生成样本补充训练集，解决样本失衡；
采用 “机器 + 人工” 精细化审核，重点核查检测器薄弱的身份群体相关帖文；
开展红队攻防、外部竞赛提升检测器抗攻击能力。
对 HATEBENCH 的长期优化：需应对仇恨言论动态演变、人工标注规模化难题，计划更新数据集、接入新 LLM、依托众包标注、搭建结果公示网站。

五、 未来研究方向 + 研究局限性
未来方向
拓展 LLM 范围：纳入更多新型 LLM，持续更新 HATEBENCHSET；
拓展语言范围：突破英语限制，研究多语言仇恨言论检测；
核心重点：研发高效、自适应的防御体系，抵御 LLM 生成仇恨言论及相关仇恨活动；
防御路径：检测端（实时监控查询分布、紧盯模型窃取阶段）+ 预防端（对抗训练、补充分布外数据）。
局限性
仅覆盖 6 款 LLM，未适配未来新型 LLM；
仅聚焦英语仇恨言论，缺乏多语言验证。

六、 研究核心价值
首次填补 “LLM 生成仇恨言论 + LLM 驱动仇恨活动” 的检测器评估空白，为后续仇恨言论治理、AI 安全防护提供核心数据支撑和实践方向。


2025.1.27
# MoEcho: Exploiting Side-Channel Aacks to Compromise User Privacy in Mixture-of-Experts LLMs
## CCS`25
### 巫宜杭

本文提出MoEcho攻击方案，针对混合专家（MoE）架构大语言模型（LLMs）和视觉语言模型（VLMs）的隐私漏洞，通过挖掘 CPU（缓存占用通道、页面换出 + 重载）和 GPU（性能计数器、TLB 驱逐 + 重载）上的四种新型架构侧信道，发起提示推断、响应重建、视觉推断和视觉重建四类攻击，在 DeepSeek-V2 Lite 等四种开源 MoE 模型上验证，实现99.8% 的医疗记录隐私输入推断成功率和92.8% 的 LLM 响应重建成功率，揭示了 MoE 动态路由导致的时空执行痕迹泄露风险，呼吁建立有效的安全防护机制。

<html>
<body>
<!--StartFragment--><h4 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">1. 研究背景与核心问题</h4><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<ul style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">MoE 架构优势</strong>：混合专家（MoE）架构通过路由网络为输入 token 动态选择 Top-k 个专家模块激活，在保持模型精度的同时降低计算成本（如 DeepSeek-V2 Lite 激活 6/64 个专家，计算成本降低 85%），已广泛应用于 Gemini-1.5、Llama 4 等主流 LLM/VLM。</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">隐私漏洞根源</strong>：MoE 的专家激活模式与输入语义强相关，导致执行过程中留下独特的时空痕迹（时间：专家执行时长差异；空间：内存访问模式），可被攻击者利用侧信道分析破解隐私。</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">研究目标</strong>：提出 MoEcho 方案，挖掘 MoE 架构的侧信道攻击面，实现对用户输入（文本 / 图像）和模型输出的隐私破解。</li>
</ul><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<h4 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">2. 关键技术设计</h4><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<h5 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">2.1 侧信道设计（针对 CPU/GPU 部署场景）</h5><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px 0px 8px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">
执行模式 | 部署平台 | 侧信道类型 | 核心原理 | 关键性能
-- | -- | -- | -- | --
专家负载（L） | CPU | 缓存占用通道 | 利用 L1 指令缓存和 L2 数据缓存竞争，通过加载时间差异推断专家执行时长，映射 token 负载 | Pearson 相关系数 0.901
专家序列（S） | CPU | 页面换出 + 重载 | 调用 madvise () 系统调用换出专家内存页，通过重载时间判断专家是否激活 | 专家识别准确率 99.2%
专家负载（L） | GPU | 性能计数器 | 监控 nn.selu 激活函数的线程数，与 token 负载完美相关（Pearson=1） | Pearson 相关系数 0.993
专家序列（S） | GPU | TLB 驱逐 + 重载 | 占用 4GB 缓冲区清空 L3 TLB，通过内存访问时间判断专家 TLB 命中情况 | 专家识别准确率 94.3%

</div></div><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<h4 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">3. 实验设置与评估</h4><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<h5 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">3.1 实验配置</h5><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<ul style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">模型集合</strong>：涵盖 3 种 LLM 和 1 种 VLM，详细参数如下：<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>| 模型 | 参数量 | 激活参数量 | 专家数 | 专家大小 | 类型 |<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>|------|--------|------------|--------|----------|------|<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>| DeepSeek-V2 | 16.4B | 2.8B | 64 | 8.65M | LLM |<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>| Qwen1.5-MoE | 14.3B | 2.7B | 60 | 8.65M | LLM |<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>| TinyMixtral | 701M | 400M | 4 | 12.6M | LLM |<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>| DeepSeek-VL2 | 3.37B | 1.0B | 64 | 3.00M | VLM |</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">数据集</strong>：文本类（医疗记录、合成提示、医疗 Q&amp;A、金融 Q&amp;A）、图像类（CelebA 人脸数据集，含 40 个属性、300 个身份）。</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">硬件平台</strong>：AMD Ryzen Threadripper Pro（12 核 CPU）、NVIDIA RTX A6000（16GB GPU）。</li>
</ul><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<h5 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">3.2 核心实验结果</h5><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<ul style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">端到端攻击性能</strong>：<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>| 攻击类型 | 直接使用足迹（上限） | CPU 侧信道 | GPU 侧信道 |<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>|----------|----------------------|-----------|-----------|<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>| 提示推断攻击（模板短输入） | 99.9% | 99.8% | 99.8% |<div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>| 响应重建攻击（合成提示） | 93.6% | 92.8% | 82.5% |</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">鲁棒性测试</strong>：系统仅含 OS 背景进程时，侧信道性能稳定；3 个并发任务时，CPU 页面换出 + 重载准确率 81.4%，GPU TLB 驱逐 + 重载准确率 68.3%，干扰达到饱和。</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">消融实验</strong>：<ul style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">profiling 数据规模：数据量越大攻击性能越高，TinyMixtral 需 10k + 轨迹才能收敛。</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">profiling 上下文：跨模板 / 跨领域时性能下降（如新闻数据集 profiling 后医疗 Q&amp;A 重建 ASR 67.8%），多数据集融合可优化。</li>
</ul><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
</li>
</ul><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<h4 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">4. 防御策略与未来展望</h4><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<h5 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">4.1 防御方案</h5><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<ul style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">鲁棒训练</strong>：在路由层引入差分隐私（DP）添加噪声，或增加通用专家减少专业化程度，但可能牺牲模型性能。</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">安全部署</strong>：随机化专家执行顺序、跨设备分布专家模块，降低时空痕迹辨识度。</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"><strong style="color: rgb(0, 0, 0); font: 700 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 700; line-height: 24px; text-align: left; white-space: normal; display: inline; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">侧信道防护</strong>：限制性能计数器 / 系统调用访问权限，隔离缓存等共享资源，检测高频内存探测异常进程。</li>
</ul><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<h5 style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">4.2 未来方向</h5><div style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);"></div>
<ul style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: start; white-space: normal; display: block; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">扩展至分布式 MoE 部署场景（多 GPU/CPU-GPU 混合架构），挖掘跨设备通信侧信道。</li>
<li style="color: rgb(0, 0, 0); font: 16px / 24px ui-sans-serif, system-ui, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 16px; font-weight: 400; line-height: 24px; text-align: left; white-space: normal; display: list-item; flex: 0 1 auto; flex-direction: row; justify-content: normal; align-items: normal; padding: 0px; margin: 0px; background: rgba(0, 0, 0, 0) none repeat scroll 0% 0% / auto padding-box border-box; background-color: rgba(0, 0, 0, 0);">适配新型 MoE 架构（如 DeepSeek-V3、Llama 4），分析混合通用 / 专用专家模式的隐私漏洞。</li></ul><!--EndFragment-->
</body>
</html>


# Split Unlearning ]
## 汇报人 巫宜杭
## 📌 基本信息
- **论文标题**：Split Unlearning
- **发表会议**：2025 ACM SIGSAC Conference on Computer and Communications Security (CCS ’25)
- **作者**：Yanna Jiang, Guangsheng Yu, Qin Wang, Xu Wang, Baihe Ma, Caijun Sun, Wei Ni, Ren Ping Liu
- **机构**：University of Technology Sydney, CSIRO Data61, etc.
- **核心关键词**：分割学习（Split Learning）、机器遗忘（Machine Unlearning）、SISA 框架、标签隐私保护

---

## 🔍 研究背景与问题
1.  **分割学习（SL）的局限**：
    - 现有 Vanilla SL / U-shaped SL 采用双向通信与共享服务器模型，客户端分片互相耦合，无法实现 SISA 遗忘要求的隔离性。
    - 遗忘操作需要所有客户端参与，开销极高，且客户端离线时无法执行。
2.  **隐私保护缺陷**：
    - Vanilla SL 直接传输真实标签，存在语义与数量泄露风险；U-shaped SL 虽保护标签，但仍无法兼容 SISA 遗忘。
3.  **核心矛盾**：SISA 遗忘的“隔离性”与现有 SL 的“强耦合性”完全冲突，无法同时满足高效遗忘与隐私保护需求。

---

## 💡 核心方法
### 1. SplitWiper：基础 SISA 遗忘框架
- **核心机制**：单向一次性传播（One-way-one-off）
  1.  客户端本地预训练模型并永久冻结权重，仅一次性上传中间特征与标签。
  2.  服务器用缓存数据训练模型，无梯度回传，实现客户端与服务器的解耦。
- **遗忘流程**：仅需发起遗忘请求的单个客户端解冻、重训并重新上传数据，其他客户端零参与、零开销。

### 2. SplitWiper+：隐私增强版
- **标签扩展策略**：对真实标签进行扩展、洗牌、匿名化，隐藏标签的数量与语义信息。
- **差分隐私（DP）保护**：对中间特征添加噪声，抵御服务器侧的特征反推攻击。
- **掩码与解密**：服务器使用掩码标签训练，客户端本地解密还原预测结果，全程不泄露真实标签。

---

## 📊 实验结果
1.  **效率提升**：
    - 遗忘阶段计算与通信开销比传统 SL 降低 99%，且与训练轮数、客户端数量无关。
    - 非遗忘客户端开销始终为 0，严格满足 SISA 隔离性。
2.  **遗忘有效性**：
    - 待遗忘标签准确率降至 0%，实现彻底“失忆”。
    - 保留标签准确率比非 SISA 方案高约 8%，模型效用损失极小。
3.  **隐私-效用权衡**：
    - SplitWiper+ 在仅增加少量线性开销的前提下，标签隐私保护率超 90%，且差分隐私预算 ε 从 0.05 到 0.20 变化时，准确率几乎不受影响。
4.  **场景通用性**：
    - 在标签异构、跨任务（CIFAR-10+MNIST）、非IID 数据分布等场景下均稳定有效。

---

## ✨ 核心贡献
1.  首次在分割学习中实现兼容 SISA 原则的独立遗忘，解决了传统 SL 耦合性带来的遗忘效率问题。
2.  提出单向一次性传播机制，实现客户端与服务器解耦，支持客户端离线遗忘。
3.  设计基于标签扩展与差分隐私的隐私保护方案，在不破坏遗忘能力的前提下，同时保护标签语义、数量与中间特征隐私。

---

需要我把这份总结改成**可直接复制到论文的英文摘要/related work 段落**吗？
