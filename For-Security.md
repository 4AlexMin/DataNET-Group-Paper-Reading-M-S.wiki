Paper reading records for topic-'Security'

[CSS-2024-JudgeDeceiver.pdf](https://github.com/user-attachments/files/21341086/CSS-2024-JudgeDeceiver.pdf) 
## 2025-7-21
### Jiawen Shi, Zenghui Yuan, Yinuo Liu, Yue Huang, Pan Zhou, Lichao Sun, Neil Zhenqiang Gong

汇报人：巫宜杭

#### 主要内容

本文提出了一种针对 LLM-as-a-Judge 的基于优化的提示注入攻击方法 JudgeDeceiver。LLM-as-a-Judge 利用大型语言模型从候选响应中选出最佳答案，广泛应用于 LLM 驱动的搜索、RLAIF、工具选择等场景，但易受提示注入攻击影响。

现有手动提示注入和越狱攻击效果欠佳，因依赖人工设计注入序列，且攻击者通常不了解其他候选响应。JudgeDeceiver 通过构建影子候选响应数据集模拟攻击场景，将生成注入序列转化为优化问题，采用梯度下降法求解，包含三个损失项：目标对齐生成损失（使 LLM 输出符合预期）、目标增强损失（增强对目标响应位置的鲁棒性）、对抗困惑度损失（降低注入序列的困惑度以规避检测）。