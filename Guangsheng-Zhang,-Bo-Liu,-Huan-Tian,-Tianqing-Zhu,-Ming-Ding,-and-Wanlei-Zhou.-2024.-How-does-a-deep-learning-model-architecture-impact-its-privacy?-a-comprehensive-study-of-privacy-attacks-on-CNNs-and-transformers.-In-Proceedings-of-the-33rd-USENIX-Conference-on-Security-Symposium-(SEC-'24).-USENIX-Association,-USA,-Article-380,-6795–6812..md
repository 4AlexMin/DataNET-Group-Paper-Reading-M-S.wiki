[usenixsecurity24-zhang-guangsheng.pdf](https://github.com/user-attachments/files/21482678/usenixsecurity24-zhang-guangsheng.pdf)

汇报人：赵鑫源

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