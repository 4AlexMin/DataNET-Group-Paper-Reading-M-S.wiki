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