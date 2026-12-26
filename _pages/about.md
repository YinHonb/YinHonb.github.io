---
layout: academic
permalink: /
title: "Hongbo Yin"
description: "Hongbo Yin is a Ph.D. candidate at UESTC, working on federated learning, collective intelligence, blockchain, and vehicular edge computing."
last_modified_at: 2026-12-27
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section class="hero" id="-Biography" aria-labelledby="profile-name" markdown="1">
<div class="hero-copy" markdown="1">

<p class="eyebrow"><span class="status-dot" aria-hidden="true"></span> Ph.D. Candidate · UESTC</p>

# Hongbo Yin <span class="name-cn" lang="zh-CN">尹宏博</span>
{: #profile-name }

<p class="hero-subtitle">Federated learning & collective intelligence</p>

I am a Ph.D. candidate in the School of Information and Communication Engineering at the **University of Electronic Science and Technology of China (UESTC)**, supervised by Professor Yin Zhang.

I received my M.S. degree from the School of Communication and Information Engineering at Chongqing University of Posts and Telecommunications, supervised by Professor [Xiaoge Huang](https://faculty.cqupt.edu.cn/huangxg/zh_CN/index.htm). My research interests include federated learning, blockchain, the Internet of Vehicles, and mobile edge computing.

<div class="contact-links">
<a class="contact-link contact-link--primary" href="mailto:{{ site.author.email }}"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 6 9 7 9-7"/></svg>Email</a>
<a class="contact-link" href="https://github.com/{{ site.author.github }}"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path d="M9 19c-4 1-4-2-6-2m12 5v-3.5c0-1 .1-1.5-.5-2 3.2-.4 6.5-1.5 6.5-7A5.5 5.5 0 0 0 19.5 6c.2-.8.2-2-.2-3-1.2-.4-3.7 1.4-3.7 1.4a13 13 0 0 0-7.2 0S5.9 2.6 4.7 3c-.4 1-.4 2.2-.2 3A5.5 5.5 0 0 0 3 9.5c0 5.5 3.3 6.6 6.5 7-.6.5-.6 1.5-.5 2V22"/></svg>GitHub<span class="external-arrow" aria-hidden="true">↗</span></a>
<a class="contact-link" href="{{ site.author.orcid }}"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M8 10v7m0-10v.1M11 7h2.5a5 5 0 0 1 0 10H11z"/></svg>ORCID<span class="external-arrow" aria-hidden="true">↗</span></a>
</div>

</div>
<figure class="portrait">
<div class="portrait-frame"><img src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Hongbo Yin" width="276" height="332" fetchpriority="high"></div>
<figcaption><span class="location-pin" aria-hidden="true">⌖</span> {{ site.author.location }}</figcaption>
</figure>
</section>

<section class="research-interests" aria-labelledby="interests-title" markdown="1">

<h2 id="interests-title">Research interests</h2>

- Collective intelligence
- Machine learning & federated learning
- Blockchain
- Internet of Vehicles & mobile edge computing

</section>

<section class="content-section news-section" id="-News" aria-labelledby="news-title">
<div class="section-heading">
<div><p class="section-kicker">LATEST ACCEPTANCES</p><h2 id="news-title">News<span class="heading-period">.</span></h2></div>
</div>
<ul class="news-list">
<li><strong>AAAI 2027</strong><span>Two papers accepted! Our work on <a href="#gui-grounding">continual GUI grounding</a> was selected for an <b>oral presentation</b> and <a href="#eviflow">EviFlow</a> for a <b>poster</b>.</span></li>
<li><strong>IEEE TDSC</strong><span>Our paper on <a href="#bytecode">detecting vulnerabilities in deployed smart contracts</a> was accepted for publication.</span></li>
<li><strong>EMNLP 2026</strong><span><a href="#fedling">FedLing</a>, our work on fair multilingual LLM adaptation, was accepted to Findings of EMNLP.</span></li>
<li><strong>GLOBECOM 2026</strong><span>Both <a href="#fedtac">FedTAC</a> and our paper on <a href="#dag-offloading">multi-agent task offloading</a> were selected for oral presentations.</span></li>
<li><strong>ICML 2026</strong><span><a href="#collaboration-geometry">Controlled Collaboration Geometry for Personalized Federated Learning</a> was accepted as a poster.</span></li>
</ul>
</section>

<section class="content-section publications-section" id="-Publications" aria-labelledby="publications-title" markdown="1">

<div class="section-heading">
<div><p class="section-kicker">RESEARCH</p><h2 id="publications-title">Publications<span class="heading-period">.</span></h2></div>
<p class="section-aside">Published & accepted</p>
</div>

<div class="publication-tools" hidden>
<div class="publication-filters" aria-label="Filter publications by year"></div>
<div class="publication-actions">
<label class="publication-rank">Rank by
<select name="rank" aria-label="Rank by">
<option value="year">Year</option>
<option value="ccf">CCF</option>
<option value="jcr">JCR</option>
<option value="cas" lang="zh-CN">中科院分区</option>
</select>
</label>
<label class="publication-search"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true"><circle cx="10.8" cy="10.8" r="6.8"/><path d="m16 16 4.5 4.5"/></svg><span class="sr-only">Search publications by title, author, venue, or rank</span><input type="search" placeholder="Search publications" autocomplete="off"></label>
</div>
</div>
<p class="publication-count" aria-live="polite" hidden></p>

- {: #gui-grounding data-ccf="A"} <span class="publication-badge publication-badge--ccf-a" title="CCF A 类">CCF-A</span> Xiaorui Luo, **Hongbo Yin**, Yinming Shen, Kaiyi Hu, Yin Zhang, Yan Zhang “Localization Geometry Alignment for Continual GUI Grounding under Constrained Screenshot Retention”, **AAAI Conference on Artificial Intelligence (AAAI)**, 2027. <span class="paper-note paper-note--presentation">(Oral)</span>

- {: #eviflow data-ccf="A"} <span class="publication-badge publication-badge--ccf-a" title="CCF A 类">CCF-A</span> Yinming Shen, **Hongbo Yin**, Shuai Wang, Xiaorui Luo, Yan Zhang, Yin Zhang “EviFlow: Evidence-Flow Graph Transitions for Reliable LLM Multi-Agent Reasoning”, **AAAI Conference on Artificial Intelligence (AAAI)**, 2027. <span class="paper-note paper-note--presentation">(Poster)</span>

- {: data-cas="4" data-jcr="4"} <span class="publication-badge publication-badge--sci" title="中科院 SCI 四区">SCI四区</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2026 JCR release">JCR Q4</span> Shuai Wang, Sai Wu, **Hongbo Yin**, Yutong Zhao, Ke Zhang “Collaborative 3D Continuous Trajectory Optimization Method for Multi-UAV Post-Disaster Emergency Exploration”, **Journal of Circuits, Systems and Computers**, 2026. <span class="paper-note">(Accepted)</span> [[paper]](https://doi.org/10.1142/S0218126626440081)

- {: data-cas="4" data-jcr="4"} <span class="publication-badge publication-badge--sci" title="中科院 SCI 四区">SCI四区</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2026 JCR release">JCR Q4</span> Jichun Wu, **Hongbo Yin**, Gaoxiang Wu, Hu Wan “SPO-YOLO: Lightweight Small-Object Detection for UAV Aerial Imagery with Federated Learning”, **Journal of Circuits, Systems and Computers**, 2026. <span class="paper-note">(Accepted; Co-first author)</span> [[paper]](https://doi.org/10.1142/S0218126626440135)

- {: data-ccf="C"} <span class="publication-badge publication-badge--ccf-c" title="CCF C 类">CCF-C</span> **Hongbo Yin**, Jichun Wu, Shuai Wang, Kim Dongkyun, Yin Zhang “FIFOFL: A FIFO Queue-Driven Asynchronous Federated Learning Approach for Real-Time Vehicle Object Detection”, **BlockSys**, 2026. <span class="paper-note">(Accepted)</span>

- {: #collaboration-geometry data-ccf="A"} <span class="publication-badge publication-badge--ccf-a" title="CCF A 类">CCF-A</span> **Hongbo Yin**, Jichun Wu, Zhou Yang, Chi Jiang, Yin Zhang, Yan Zhang “Controlled Collaboration Geometry for Personalized Federated Learning”, **International Conference on Machine Learning (ICML)**, 2026. <span class="paper-note">(Accepted)</span> [[paper]](https://icml.cc/virtual/2026/poster/61399)

- {: #fedtac data-ccf="C"} <span class="publication-badge publication-badge--ccf-c" title="CCF C 类">CCF-C</span> **Hongbo Yin**, Jinglin Wang, Chi Jiang, Ming Tao, Yin Zhang, Yan Zhang “FedTAC: Efficient Task Adaptive Collaboration for Personalized Federated Continual Learning in Edge Networks”, **IEEE GLOBECOM**, 2026. <span class="paper-note">(Accepted)</span>

- {: #dag-offloading data-ccf="C"} <span class="publication-badge publication-badge--ccf-c" title="CCF C 类">CCF-C</span> Chi Jiang, Tao Qiu, **Hongbo Yin**, Tianqing Zhu, Yin Zhang, Yan Zhang “Multi-Agent DAG Task Offloading in Vehicular Edge Networks with Topology and Resource Awareness”, **IEEE GLOBECOM**, 2026. <span class="paper-note">(Accepted)</span>

- {: #fedling data-ccf="B"} <span class="publication-badge publication-badge--ccf-b" title="CCF B 类">CCF-B</span> Xiaorui Luo, **Hongbo Yin**, Ziyu Chen, Yin Zhang “FedLing: Linguistic-Structure-Aware Federated Learning for Fair Multilingual LLM Adaptation”, **Findings of the Association for Computational Linguistics: EMNLP**, 2026. <span class="paper-note">(Accepted)</span> [[paper]](https://aclanthology.org/2026.findings-emnlp.440/)

- {: #bytecode data-ccf="A" data-cas="2" data-jcr="1"} <span class="publication-badge publication-badge--ccf-a" title="CCF A 类">CCF-A</span> <span class="publication-badge publication-badge--sci" title="中科院大类分区">SCI二区TOP</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2026 JCR release">JCR Q1</span> Chi Jiang, **Hongbo Yin**, Shuai Wang, Tianqing Zhu, Ming Tao, Yin Zhang, Yan Zhang “Multi-Modal and Multi-Scale Vulnerability Detection for Deployed Smart Contract Bytecode”, **IEEE Transactions on Dependable and Secure Computing**, 2026. <span class="paper-note">(Accepted)</span>

- 王帅, **尹宏博**, 江池, 张科, 张引 “车联网中联邦学习模型低时延传输迁移方法研究”, **物联网学报**, 2025. [[paper]](https://www.wlwxb.com.cn/zh/article/doi/10.11959/j.issn.2096-3750.2026.00525/)

- {: data-ccf="C"} <span class="publication-badge publication-badge--ccf-c" title="CCF C 类">CCF-C</span> Binglei Yue, **Hongbo Yin**, Ke Zhang, Yin Zhang, Yan Zhang “ParaDepth: Distributed Multi-View 3D Reconstruction for Fire Scene”, **GPC**, 2025.

- {: data-cas="3" data-jcr="2"} <span class="publication-badge publication-badge--sci" title="中科院 SCI 三区">SCI三区</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2024 JCR release">JCR Q2</span> Xiaoge Huang, **Hongbo Yin**, Yongsheng Wang, Qianbin Chen, Jie Zhang “Joint Optimization of Energy Consumption and Network Latency in Blockchain-enabled Fog Computing Networks”, **China Communications**, 2024. [[paper]](https://ieeexplore.ieee.org/abstract/document/10507212)

- {: data-ccf="C" data-cas="1" data-jcr="1"} <span class="publication-badge publication-badge--ccf-c" title="CCF C 类：IEEE Internet of Things Journal">CCF-C</span> <span class="publication-badge publication-badge--sci" title="中科院大类分区">SCI一区TOP</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2024 JCR release">JCR Q1</span> Hanwen Zhang, Supeng Leng, **Hongbo Yin**, Shui Yu “Intelligent Consensus Enhanced Spectrum Sharing in Heterogeneous Wireless Networks”, **IEEE Internet of Things Journal**, 2024. [[paper]](https://ieeexplore.ieee.org/document/10584475)

- Zixu Zhang, **Hongbo Yin**, Ying Wang, Guangsheng Yu, Xu Wang, Wei Ni, Ren Ping Liu “Enabling Efficient Cross-Shard Smart Contract Calling via Overlapping”, **ProvSec**, 2024. [[paper]](https://link.springer.com/chapter/10.1007/978-981-96-0957-4_9)

- **尹宏博**, 王帅, 张科, 张引 “车辆算力网络中异步鲁棒联邦学习方法研究”, **物联网学报**, 2024. [[paper]](https://www.wlwxb.com.cn/zh/article/doi/10.11959/j.issn.2096-3750.2024.00452/)

- {: data-cas="2" data-jcr="1"} <span class="publication-badge publication-badge--sci" title="中科院 SCI 二区 TOP">SCI二区TOP</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2024 JCR release">JCR Q1</span> **Hongbo Yin**, Xiaoge Huang, Chengchao Liang, Bin Cao, Mu Zhou “Secure and Efficient Data Sharing for Internet of Vehicles: A Hierarchical Blockchain Enabled Asynchronous Federated Learning Approach”, **IEEE Transactions on Vehicular Technology**, 2024. [[paper]](https://ieeexplore.ieee.org/document/11015654)

- {: data-cas="2" data-jcr="1"} <span class="publication-badge publication-badge--sci" title="中科院 SCI 二区">SCI二区</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2023 JCR release">JCR Q1</span> Xiaoge Huang, **Hongbo Yin**, Qianbin Chen, Yu Zeng, Jianfeng Yao “DAG-based swarm learning: a secure asynchronous learning framework for Internet of Vehicles”, **Digital Communications and Networks**, 2023. [[paper]](https://www.sciencedirect.com/science/article/pii/S2352864823001578)

- {: data-cas="3" data-jcr="2"} <span class="publication-badge publication-badge--sci" title="中科院 SCI 三区">SCI三区</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2023 JCR release">JCR Q2</span> **Hongbo Yin**, Xiaoge Huang, Yuhang Wu, Chengchao Liang, Qianbin Chen “Multi-Region Asynchronous Swarm Learning for Data Sharing in Large-Scale Internet of Vehicles”, **IEEE Communications Letters**, 2023. [[paper]](https://ieeexplore.ieee.org/document/10247620)

- {: data-cas="3" data-jcr="4"} <span class="publication-badge publication-badge--sci" title="中科院大类分区">中科院三区</span> <span class="publication-badge publication-badge--jcr" title="JIF quartile · 2024 JCR release">JCR Q4</span> 黄晓舸, 吴雨航, **尹宏博**, 梁承超, 陈前斌 “车联网中基于有向无环图区块链的个性化联邦互蒸馏学习方法”, **电子与信息学报**, 2023. [[paper]](https://jeit.ac.cn/cn/article/doi/10.11999/JEIT230976)

- Xiaoge Huang, **Hongbo Yin**, Yongsheng Wang, Qianbin Chen, Jie Zhang “Location-Based Reliable Sharding in Blockchain-Enabled Fog Computing Networks”, **Wireless Communications and Signal Processing (WCSP)**, 2022. [[paper]](https://ieeexplore.ieee.org/document/10039136)

<p class="publication-empty" hidden>No publications match your search. Try another title, author, or year.</p>
</section>

<div class="details-grid" markdown="1">
<section class="content-section education-section" id="-Education" aria-labelledby="education-title" markdown="1">

<div class="section-heading"><div><p class="section-kicker">BACKGROUND</p><h2 id="education-title">Education<span class="heading-period">.</span></h2></div></div>

<ul class="education-timeline">
<li><span class="education-date">2024.09 — Present</span><div><h3>University of Electronic Science and Technology of China</h3><p>Ph.D. Candidate · Electronic Information</p></div></li>
<li><span class="education-date">2021.09 — 2024.06</span><div><h3>Chongqing University of Posts and Telecommunications</h3><p>Master of Engineering · Information and Communication Engineering</p></div></li>
<li><span class="education-date">2017.09 — 2021.06</span><div><h3>Yangtze Normal University</h3><p>Bachelor of Engineering · Electronic Information Science and Technology</p></div></li>
</ul>

</section>

<section class="content-section services-section" id="-Services" aria-labelledby="services-title" markdown="1">

<div class="section-heading"><div><p class="section-kicker">ACADEMIC COMMUNITY</p><h2 id="services-title">Service<span class="heading-period">.</span></h2></div></div>

<p class="service-label">Reviewer</p>

- IEEE Internet of Things Journal
- IEEE Network Magazine
- IEEE Transactions on Industrial Informatics (IEEE TII)
- CVPR 2027
- WWW 2027
- ACM MM 2026
- AIoTSys 2024

</section>
</div>
