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
# Exposing Cross-Platform Coordinated Inauthentic Activity in the Run-Up to the 2024 U.S. Election
[text](url)https://dl.acm.org/doi/10.1145/3696410.3714698
## 汇报人：赵鑫源
## 2025.10.28

## 研究动机与目标

既有研究多聚焦于**单一平台**（尤以Twitter为主）的协同行为检测，忽视了信息生态的**跨平台**联动。本研究将范围扩展到**X、Facebook、Telegram**三大平台，围绕三类问题展开：
1）是否存在**域名/网站的（跨平台/平台内）协同推广**？
2）是否存在围绕特定话题的**内容协同扩散**？
3）这些协同网络获得了怎样的**互动/影响力**，以及**AI生成内容（AIGC）**的使用情况？

---

## 数据与范围

研究覆盖**2024年美国总统大选相关**的三个平台：Facebook、X（Twitter）、Telegram，汇总了账号/页面/频道、帖子/推文/消息及**唯一URL**等统计（数据量级见表1）——例如：X含**178,379**账号、**6,021,428**推文、**582,052**唯一URL；Telegram含**15,537**频道、**4,309,880**消息、**2,087,078**唯一URL。

---

## 方法概述

### 1）两条“协同线索”

* **域名/URL 协同推广**（跨/内平台皆可）：构建用户—URL二部图，TF-IDF表征用户的URL分布，计算**用户间余弦相似度**得到**用户相似网络**；通过边权（相似度）与节点中心性（特征向量中心性）筛选疑似协同群体。
* **文本相似驱动的内容扩散**（**仅平台内**）：为避免跨平台文本体裁/长度差异引入偏差，仅在各平台内部用句向量嵌入与高阈值相似度约束（窗口按日）构建**文本相似网络**并筛选中心性最高的节点。

### 2）“密度驱动”的无监督网络拆解

作者提出以**连通子图密度**作为“集体相似”的指示量，在**边权阈值 × 节点中心性阈值**二维空间做**网格搜索**：逐步提高筛选阈值，观察各连通分量密度的**跃迁区间**来选择阈值组合，偏向**保守**以降低误判（高精准、低召回）。各平台得到的最优分位阈值示例：Facebook（50%,45%）、X（85%,99%）、Telegram（99%,99%）；在公开标注的IO数据集上取得**>0.9精准率**（召回约0.1），符合“宁严勿松”的设计目标。 

---

## 主要发现

### A. 平台内的URL协同推广

* **Telegram**：识别到**33**个高度协同的频道，频繁推广**右倾且低可信**的域名（依据MBFC），并出现**俄罗斯国家媒体**（如**RT.com**）及其子站**Ruptly.tv**的系统性推广；同时推广极右网站（如**thegatewaypundit.com**）与“对极端内容较友好”的视频平台（**odysee.com**），与阴谋论/反疫苗/5G等内容相伴随。
* **X/Twitter**：识别到**19**个协同账号，主要推广**右倾**媒体（如**foxnews.com**等），账号简介与内容多呈保守/宗教叙事。
* **Facebook**：未见主流媒体占据统治地位，但**gorightnews.com**最常被推送；网络与美国活动人士**Peter Boykin**相关，围绕“Gays for Trump”运动的账号与内容较多。 

### B. 跨平台协同网络

**统一网络**显示：**Telegram 与 X 的协同成分形成“巨型连通体”**，而Facebook相对**弱联通/较分离**。跨平台桥节点多来自**Telegram频道与X账号**，其简介与内容常见**非主流媒体**与**阴谋论**（如**平地论**），并推广**MAGAPAC**、**Truth Social**等域名与**QAnon**相关口号（如“WWG1WGA”）。 

更广泛的跨平台推广域名统计显示，**thegatewaypundit.com、zerohedge.com、truthsocial.com、nypost.com、theepochtimes.com**等在协同网络内被频繁分享；其中还出现多家**俄罗斯国家关联媒体**域名（如**ruptly.tv**等），且少数（约1%）的Telegram协同账户贡献了近**半数**链接到这些域名的分享量，显示其**放大效应**显著。

---

## 内容议题与阴谋论特征（内容扩散）

* **Telegram**：识别到**57**个协同频道；最突出话题包括**公共卫生/疫苗怀疑**、另类疗法、禽流感阴谋论、平地论、反犹叙事，以及大选/俄乌/移民等政治议题。**QAnon相关关键词**（如 *wwg1wga, plandemic, adrenochrome* 等）的**相对占比**在协同群体中**远高于**有机群体（协同0.59% vs 有机0.05%，以“wwg1wga”为例）。
* **X/Twitter**：识别到**221**个协同用户；**RFK（小罗伯特·肯尼迪）**相关话题显著高于有机群体，此外还有**Bowman–Lattimer**初选、**边境安全、疫苗、爱泼斯坦档案、亨特·拜登**、黑人选民态度、学生贷减免与石油储备等政治/社会议题。人工复核其代表帖未发现明显阴谋内容（“qanon”出现极少）。 
* **Facebook**：识别到**16**个协同用户，几乎全部与**The Young Turks**网络相关（MBFC划为左倾）。整体未见误导/阴谋/煽动性内容占主导。

---

## 互动影响力与AIGC使用

* **互动（Engagement）**：协同用户整体互动量**低于**有机用户（后者包含主流媒体与KOL），但在**X与Facebook**上协同与有机的互动分布**相对接近**，说明协同网络并非“无人问津”。同时，**不同协同策略的重叠度很低**（URL协同 vs 文本协同），因此需要**互补检测**；合并后估计**协同用户比例**：Telegram **1.49%**、X **0.43%**、Facebook **0.41%**。 
* **AIGC**：**Facebook**是AIGC占比最高的平台（协同与有机均高）；**Telegram**上AIGC**主要由协同用户扩散**，**Facebook**则**相反**（有机更多）。X上两者**接近**。

---

## 贡献、意义与局限

* **方法贡献**：提出**跨平台**、**网络密度驱动**的**无监督协同识别框架**，联合**边权**与**中心性**筛选，能在整体相似度**跃迁**处找出**高可信**的协同群体；相较以往单平台方法，更能捕捉**跨平台**的隐蔽协同信号。
* **实证意义**：发现多起**域名推广与议题扩散**型协同网络，系统性放大**党派化、低可信、阴谋论**内容；并揭示**俄罗斯关联媒体**在**Telegram 与 X**的跨平台推广迹象，提示**跨平台治理**的紧迫性。
* **局限**：时间窗口与平台机制可能影响外推性；不同平台相似度分布差异可能带来融合偏差；未覆盖**多模态**（图像/视频），对合成媒体的协同尚未纳入。作者提出在未来引入**更严格的统计显著性检验**、扩展平台/模态与行为信号。

---

论文以**跨平台视角**与**保守的无监督网络法**，系统识别了在大选语境下的**协同非真实行为**，既包含**链接导流型**也包含**话题扩散型**。结果显示，**Telegram–X**之间的协同最为显著，**右倾与低可信内容、阴谋叙事**被显著放大，并存在**俄罗斯关联媒体**的系统性推广信号。该工作为**跨平台治理与监管**提供了**方法学与证据基础**。  


# The Odyssey of robots.txt Governance: Measuring Convention Implications of Web Bots in Large Language Model Services(CCS25)
### 巫宜杭

本文针对**18个LLM爬虫**与**582,281个robots.txt文件**展开系统性研究，发现**7.42%的域名**已在robots.txt中配置LLM爬虫规则，金融、新闻、科技类站点尤为积极；但站点面临**生态复杂、配置错误、第三方数据商冲突**等问题，且存在**LLM记忆受限内容、ChatGPT-User等RAG爬虫违反robots.txt**的合规漏洞，揭示现有协议无法有效约束大模型数据抓取，亟需**透明披露、标准化扩展、强制合规**的治理机制。

---
# 二、思维导图
```mindmap
## 研究基础
- 背景：robots.txt协议、LLM依赖网络数据、厂商宣称合规
- 数据：18个LLM爬虫、58万+robots.txt、558个域名历史数据、108个政策限制域名
## 站点应对现状
- 覆盖率：7.42%域名配置LLM爬虫规则
- 行业分布：金融/科技/新闻占比高
- 响应速度：官方公示爬虫约30天，无文档爬虫滞后
- 配置问题：语法错误、厂商与数据商规则冲突、政策与配置脱节
## 合规性发现
- 记忆问题：闭源/开源LLM记忆475句受限内容
- 爬虫违规：ChatGPT-User访问禁止URL、实时获取受限站点信息
- 数据泄露：75个禁止AI训练域名进入FineWeb数据集
## 研究贡献
- 首篇LLM爬虫与robots.txt治理实证研究
- 揭示站点配置困境与协议失效问题
- 提出标准化与透明化改进建议
## 改进建议
- 公开爬虫信息、建立中央库
- 扩展robots.txt支持用途区分
- 厂商披露数据使用与合规核查
```

---
# 三、详细总结
## 1. 研究背景与数据设计
### 核心背景
- **robots.txt**（RFC 9309）是站点管控爬虫的主流协议，非强制但主流LLM厂商宣称遵守。
- LLM训练与RAG依赖海量网络数据，催生**GPTBot、Google-Extended、ChatGPT-User**等专用LLM爬虫。
- 现有研究缺乏LLM爬虫的**合规性、站点应对、协议有效性**的大规模实证分析。

### 研究数据
| 数据集 | 规模 | 用途 |
| --- | --- | --- |
| D1（当前快照） | 582,281个robots.txt，42,930个含LLM爬虫 | 全景分析LLM爬虫规则 |
| D2（历史数据） | 558域名、234,511条记录（2023.1-2025.4） | 站点响应时序分析 |
| D3（政策文件） | 122,536个政策，108个明确禁止AI训练 | 政策与配置一致性检验 |
- 目标爬虫：**18个LLM相关爬虫**，覆盖LLM厂商、数据商、RAG服务商三类。

---
## 2. 站点对LLM爬虫的应对行为
### 覆盖与行业分布
- **7.42%（42,930/582,281）**的域名在robots.txt中明确配置LLM爬虫规则。
- 高敏感行业占比领先：**商业金融、科技计算、新闻政治**。

### 响应速度
- 有官方文档的爬虫（GPTBot、Google-Extended）：站点**中位数27-38天**内响应。
- 无官方文档爬虫：响应延迟可达**80天以上**。
- 2023.3-2024.3规则配置增速**59.71%**，2024.3-2025.4增速**16.67%**。

### 配置问题
1. **语法错误**：74个站点误用`Disallow: *`（应为`Disallow: /`），导致封禁失效。
2. **规则冲突**：**35,689个域名**存在厂商爬虫与CCBot冲突，**5,880个为完全冲突**（禁厂商爬虫但放行数据商爬虫）。
3. **政策脱节**：108个明确禁止AI训练的域名中，**18.36%完全放行所有LLM爬虫**，无站点封禁全部相关爬虫。
4. **第三方泄露**：FineWeb数据集包含**75个禁止训练域名**的197,151条页面。

---
## 3. LLM爬虫的robots.txt合规性检验
### LLM记忆受限内容
- 测试**7个主流LLM**（闭源4个、开源3个），针对**2,622句唯一受限内容**。
- 闭源模型：**382句**高相似（ROUGE-L≥0.83），**107句**近乎完全匹配（≥0.9）。
- 开源模型：**93句**高相似，**24句**近乎完全匹配。
- 高频泄露领域：**新闻政治、教育、视频游戏**。

### RAG爬虫违规（ChatGPT-User）
- 自建服务器验证：ChatGPT-User读取robots.txt后仍访问**禁止路径**。
- 真实站点验证：对5个禁止访问的站点，回答准确率达**36%-60%**，证明实时爬取受限内容。
- 对比：cohere-ai、YouBot合规，PerplexityBot存在部分违规。

---
## 4. 研究贡献与改进建议
### 核心贡献
1. 首次对**18个LLM爬虫**的robots.txt治理开展大规模实证研究。
2. 系统揭示站点配置困境、规则冲突与政策脱节。
3. 实证发现**LLM记忆违规、RAG爬虫实时违规**，证明协议失效。

### 改进建议
1. LLM厂商**公开爬虫标识、用途、合规承诺**。
2. 建立**LLM爬虫中央公共库**，降低站点配置成本。
3. 扩展robots.txt语法，支持**按用途（训练/RAG/索引）精细化管控**。
4. 厂商提供**数据来源核查入口**，保障站点知情权。


