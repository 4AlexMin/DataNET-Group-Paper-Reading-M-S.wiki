> Paper reading records for topic-'Measurement'.

---
## Flocking to Mastodon: Tracking the Great Twitter Migration (IMC23)

**Date:** 2025-08-05

**Presenter:** Shaojie Min

#### Motivation

Understand why and how Twitter users migrated en masse to Mastodon after Elon Musk’s acquisition of Twitter, and explore the implications for decentralization and user behavior. **(Migration: Twitter -> Mastodon)**

#### About

* Tracks 136,009 users who migrated from Twitter to Mastodon (2,879 instances) after October 2022.
* Explores distribution across instances, influence of Twitter social networks on migration, and cross-platform usage patterns.

#### Takeaways

* **Centralization trend:** 96% of users join the top 25% of Mastodon instances despite the decentralized design.
* **Social network influence:** Migration and instance choice are affected by users’ existing Twitter networks.
* **Distinct usage:** Most users post different content on Mastodon vs. Twitter and maintain accounts on both.
* **Lower toxicity:** Mastodon posts are generally less toxic than Twitter posts among migrants.
* **Active small instances:** Smaller instances attract more engaged users, even if less populous.

---

## Fediverse Migrations: A Study of User Account Portability on the Mastodon Social Network (IMC24)

**Date:** 2025-08-05

**Presenter:** Shaojie Min

#### Motivation

Investigate Mastodon's account portability (instance switching), a key feature for interoperability, and understand why users switch instances and how this affects their engagement and networks. **(Migration: Instance -> Instance)**

#### About

* Analyzes 8,745 users who switched between Mastodon instances, especially post-Twitter migration wave.
* Examines motivations, patterns, engagement effects, and predictability of switching behavior.

#### Takeaways

* **1.69% switched:** Switching is more common than expected; most move from large to niche/topic-specific instances.
* **Network-driven:** Users with fewer followers and more followees are more likely to switch to expand connections.
* **Temporary engagement spike:** Switching boosts engagement briefly (more likes), then returns to normal.
* **Content shift:** Users often realign topics and hashtags after switching.
* **Predictable switching:** Follower/followee counts are strong predictors (F1=0.891 for the best model).

---

## Comparison of Two Papers:

* **Focus:** The first paper covers the Twitter-to-Mastodon migration broadly; the second zooms in on account portability within Mastodon.
* **Findings:** Both find initial clustering in large instances, then movement toward niche communities; social networks drive both migration and switching.
* **Engagement:** Switching provides a short engagement boost; overall, users diversify content after moving or switching.
* **Innovation:** The second paper highlights Mastodon's interoperability and predicts switching behavior, while the first examines cross-platform habits and toxicity.

---

# Looking AT the Blue Skies of Bluesky (IMC 24)

[IMC-blueSky.pdf](https://github.com/user-attachments/files/22489726/IMC-blueSky.pdf)

### Yihang Wu

# 文章简短总结
## 一、研究背景与目标
1. **背景**：Facebook、Twitter等集中式社交平台存在控制集中、透明度低、问责难等问题，去中心化社交网络（DSN）应运而生，Bluesky是其中典型的去中心化微博平台，于2022年部署，区别于Mastodon等平台的架构。
2. **目标**：开展首份Bluesky大规模分析，探究其组件生态运行、运营商参与情况及用户选择，重点关注PDSes、Feed Generators、Labelers三大关键组件。

## 二、Bluesky核心架构
基于AT协议构建，拆解为五大可由第三方提供的核心组件：
1. **DIDs（去中心化用户标识）**：加密验证，分PLC（依赖Bluesky服务）和WEB（基于自有域名）模式，用户可跨提供商使用。
2. **PDSes（个人数据服务器）**：存储用户数据仓库，支持数据迁移与自建，摆脱单一服务器依赖。
3. **Relays（中继器）**：聚合多PDS数据，提供Firehose实时流（留存3天），默认由bsky.network运营。
4. **Feed Generators（Feed生成器）**：第三方可开发，用户可订阅选择，实现个性化内容推荐。
5. **Labelers（标注器）**：为帖子、账号打标签（如nsfw），用户可自定义标签响应规则，辅助内容过滤。

## 三、数据与研究方法
1. **核心数据集**：2024年3-5月数据，含552.39万用户、2.25亿条帖子、4.04万个Feed生成器、62个标注器。
2. **分析维度**：用户活动（增长、语言社区、账号热度）、身份去中心化（域名集中性、所有权验证）、内容标注（标注器增长、标签类型）、内容推荐（Feed生成器生态）。

## 四、关键研究发现
1. **用户与身份**
    - 日活用户：2024年4月约50万，远低于Twitter（2.45亿），接近Mastodon（100万）。
    - 身份集中：98.9%用户用bsky.social域名，仅1.1%用其他域名，机构参与度低（仅2.8%自有域名来自Tranco Top100万）。
    - 语言分布：英语（80万用户）、日语（70万用户）为主，葡萄牙语社区因营销4月快速增长。
2. **内容标注（Labelers）**
    - 增长快：2024年3月开放社区后，标注器增至62个，4月社区标注量占88.7%。
    - 标签特征：共222种标签，热门标签为no-alt-text（社区主导）、porn（官方主导）；仅3.2%对象被多标注器标注。
    - 效率差异：自动化标注反应快（如no-alt-text中位数0.58秒），人工标注慢（如trolling中位数13911秒）。
3. **内容推荐（Feed Generators）**
    - 规模与状态：4.04万个可访问生成器，9.4%未发内容，21.8%近月 inactive；覆盖46种语言，艺术、NSFW话题热门。
    - 集中化：Skyfeed等三大aaS平台托管95.8%生成器，Skyfeed占85.86%；不同平台内容点赞量差异大。
    - 用户价值：生成器点赞量与创作者粉丝数相关系数0.533，优质生成器提升影响力。

## 五、挑战与结论
1. **挑战**
    - 集中化风险：Firehose、AppView等核心组件由Bluesky PBC掌控，身份和Feed托管集中。
    - 经济问题：依赖捐赠，无明确盈利模式，规模化动力不足。
    - 合规与互操作：数据可恢复或违GDPR，暂不支持与Mastodon等ActivityPub平台互通。
2. **结论**：Bluesky平衡了易用性与去中心化，标注器和Feed生成器生态有活力，但需解决核心组件集中、经济模型及合规问题以实现长期发展。

# Spatial-Temporal Analysis of Collective Emotional Resonance in China During Global Health Crisis
[text](url)(https://dl.acm.org/doi/10.1145/3696410.3714913)
### 赵鑫源
### 2025.9.30
## 1. 研究背景与目标
COVID-19疫情作为21世纪最新的全球健康危机，给全球范围内的社会行为和心理健康带来了重大影响。本文利用来自新浪微博的数据，分析了中国社交媒体用户在疫情初期（即2020年）所表达的情感，尤其是疫情爆发后的第一年。该研究重点关注中国这个疫情初期的重灾区，以及疫情爆发后的短时间内情感波动最为剧烈的时期。研究的目标包括：
空间维度：探索情感共鸣如何与地理位置相关联。
时间维度：研究情感共鸣如何随时间的推移发生变化。
全国情感共鸣指数：通过渗透理论来量化情感共鸣的传播程度，分析全国范围内的情感共鸣水平。
## 2. 情感共鸣的空间维度
研究首先通过情感共鸣系数（Emotional Resonance Coefficient，ERC）来衡量不同省份之间情感的相关性。情感共鸣系数是通过计算两个省份之间每月情感表达的皮尔逊相关系数来得到的。研究发现：
空间异质性：不同地区的情感共鸣呈现显著的空间差异。大城市如北京、武汉的情感共鸣较强，而较为偏远或人口稀少的地区则表现出较弱的情感共鸣。
物理距离的影响：情感共鸣与物理距离之间呈负相关关系，表明在地理上更接近的省份，其情感共鸣更强。这一发现表明，即使在疫情期间，社交平台上虚拟的情感传播也呈现出与物理距离相似的规律。
## 3. 基于渗透理论的情感共鸣分析
渗透理论（Percolation Theory）被用来分析情感共鸣在网络中的传播。情感共鸣网络（ERN）包括34个省份节点，节点之间的链接权重由省与省之间的情感共鸣系数ERC决定。
情感共鸣指数（ERI）：通过定义每条连接的渗透阈值，识别情感共鸣的临界点。通过计算网络中连接成分的变化，得出全国范围内的情感共鸣指数（ERI）。
阶段过渡：文章观察到情感共鸣网络的阶段过渡点，即情感共鸣指数从低到高的转变，标志着情感共鸣的广泛传播。这个临界点是通过分析网络中次大连通分量（SG）的变化来确定的。
情感共鸣与经济指标的关系：研究进一步发现情感共鸣指数与经济环境（如粮食消费价格指数）之间存在显著的负相关关系。这意味着经济状况和公众情感之间存在相互影响，疫情引发的情感波动可能会反映经济环境的变化。
## 4. 情感共鸣的时间维度
时间延迟交叉相关（Time-delayed Cross-correlation）：为了分析情感共鸣的时间变化，文章定义了时间延迟交叉相关度。该方法用于衡量省份之间情感波动的同步性，并揭示情感波动的先后关系。
引领者与跟随者的角色：通过时间延迟交叉相关分析，研究发现一些情感波动较强的省份（如北京、上海）在情感传播中扮演着引领者的角色，而其他情感波动较弱的省份（如甘肃、青海）则更多地作为跟随者。
“低活跃”地区的双重角色：研究发现，情感波动较小的地区（即“低活跃”地区）在情感传播过程中起到了重要作用，既是引领者，又是跟随者。这些地区可能在情感传播中发挥着关键作用，尽管它们的社交媒体活跃度较低。
## 5. 研究结果的讨论
情感传播与地理位置的关系：研究表明，疫情期间情感共鸣呈现出明显的空间异质性。物理距离较近的地区，情感共鸣通常较强，而距离较远的地区则表现出较弱的情感共鸣。这表明，地理隔离和社交平台上的互动之间存在强烈的联系，社交媒体提供了一个虚拟的“社交距离”模式。
情感波动的社会影响：情感波动不仅与疫情本身的进展相关，也与重大社会事件（如清明节、春节等）密切相关。研究还发现，情感共鸣指数的变化与经济环境之间存在显著的负相关关系，表明情感共鸣可以作为经济健康的一个指标。
低活跃地区的重要性：文章强调了“低活跃”地区在情感共鸣传播中的重要性。虽然这些地区的社交媒体使用频率较低，但它们在情感传播网络中却扮演着重要的“桥梁”角色，可能在情感波动的扩散中发挥了重要作用。
## 6. 研究贡献与展望
贡献：这项研究通过情感分析、空间-时间建模和渗透理论的结合，为全球健康危机中的集体情感传播提供了新的视角。研究不仅揭示了情感共鸣在疫情期间的空间和时间特征，还提出了如何利用这些情感波动来进行舆论干预和危机管理。
未来研究方向：未来的研究可以进一步探讨用户的社会人口学特征、媒体影响和线下社交互动等因素如何影响情感共鸣的传播。此外，随着全球数据的积累，跨国情感共鸣的比较研究将成为一个重要方向。