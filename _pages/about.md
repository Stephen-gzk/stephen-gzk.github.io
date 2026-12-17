---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a third-year M.S. student at the [School of Computer Science and Technology](http://www.cs.ecnu.edu.cn/), [East China Normal University (ECNU)](https://english.ecnu.edu.cn/), advised by Prof. [Yuan Xie](https://faculty.ecnu.edu.cn/_s16/xy2_11342/main.psp) and Prof. [Xin Tan](https://faculty.ecnu.edu.cn/_s16/tx2/main.psp). Before that, I received my B.Eng. degree in Software Engineering from the [School of Informatics](https://informatics.xmu.edu.cn/), [Xiamen University (XMU)](https://en.xmu.edu.cn/) in 2024. Currently, I am a research intern at [Tencent](https://www.tencent.com/en-us/). Previously, I spent a wonderful time at [Shanghai AI Laboratory](https://www.shlab.org.cn/) as a research intern.

If all goes well, I will join the [Department of Computer Science and Engineering (CSE)](https://www.cse.cuhk.edu.hk/) at [The Chinese University of Hong Kong (CUHK)](https://www.cuhk.edu.hk/english/) in August 2027 as a Ph.D. student under the supervision of [Prof. Pheng Ann Heng](https://www.cse.cuhk.edu.hk/people/faculty/pheng-ann-heng/).

My research interest mainly includes **Multimodal Large Language Models (MLLMs)** and **Reinforcement Learning**. Recently, I focus on exploring **Video Deep Research**, **Agentic RL**, and **Embodied AI**, aiming to empower MLLMs with stronger temporal understanding, multi-tool agentic reasoning, and decision-making abilities in real-world scenarios.

> 📢📢📢 If you would like to discuss potential opportunities for collaboration, please feel free to [contact me](mailto:51275901149@stu.ecnu.edu.cn). 😊


# 🔥 News

<div class="news-scroll" role="region" aria-label="News" tabindex="0" markdown="1">

- *2026.12* &ensp; Three papers have been accepted to **ICLR 2027** — [VideoSeeker](https://openreview.net/forum?id=sgGxNSI0Qj), [Mandela-Bench](https://openreview.net/forum?id=C730NvcGml), and [BAPO](https://openreview.net/forum?id=rkpwMfjTvb)! 🎉
- *2026.12* &ensp; [Watch-Think-Interact (WTI)](https://arxiv.org/abs/2609.37035) has been accepted to **AAAI 2027**! 🎉
- *2026.10* &ensp; [LookWise](https://arxiv.org/abs/2603.00171) is accepted by **IEEE TCSVT**! 🎉
- *2026.09* &ensp; I am honored to receive the **China National Scholarship** (Top 0.2%)! 🎉
- *2026.08* &ensp; Two papers are accepted by EMNLP 2026 — [VideoSearcher](https://arxiv.org/abs/2607.02927) to the **Main Conference** and [LLaVA-RadZ](https://arxiv.org/abs/2503.07487) to **Findings**! 🎉
- *2026.07* &ensp; We release [VideoSearcher](https://arxiv.org/abs/2607.02927), the first closed-loop agent for video deep research task! 🎉
- *2026.02* &ensp; [MemoryExplorer](https://arxiv.org/abs/2601.10744) is accepted by CVPR 2026! 🎉
- *2026.01* &ensp; [TPRU](https://arxiv.org/abs/2602.18884) is accepted by ICLR 2026! 🎉
- *2026.01* &ensp; I join [Tencent](https://www.tencent.com/en-us/) as a research intern! 🔬
- *2025.09* &ensp; [Position paper of Embodied AI](https://mp.weixin.qq.com/s/CgBf-ZvMgfsWOrFlGKPZ8g) is accepted by Synced Review! 🎉
- *2024.10* &ensp; I join [Shanghai AI Laboratory](https://www.shlab.org.cn/) as a research intern! 🔬
- *2024.09* &ensp; I start my M.S. journey at [ECNU](https://english.ecnu.edu.cn/)! 👨‍🎓
- *2024.06* &ensp; I graduate from [Xiamen University](https://en.xmu.edu.cn/) as an Outstanding Graduate! 👨‍🎓
- *2023.07* &ensp; [PSGM](https://link.springer.com/chapter/10.1007/978-3-031-44192-9_30) is accepted by ICANN2023! 🎉
- *2020.09* &ensp; I start my B.Eng. journey at [Xiamen University](https://en.xmu.edu.cn/)! 👨‍🎓

</div>

# 📝 Publications

*(\* Equal Contribution)*

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/videoseeker.png' alt="VideoSeeker framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**VideoSeeker: Empowering Cross-Video Understanding via Multi-Turn Evidence-Seeking Agentic Reasoning**](https://openreview.net/forum?id=sgGxNSI0Qj)

**Zhenkun Gao\***, Yicheng Bao\*, Xueheng Li, Yuxiang Shen, Rong Wu, Mingqian Yang, Bangwei Liu, Xiahui Guo, Zhenyun Yin, Chengjun Xie, Xuanhua He, Xin Tan, Yuan Xie

***International Conference on Learning Representations (ICLR) 2027***

VideoSeeker replays and compares relevant clips across multiple videos, keeping track of evidence as it answers a question.

[[Paper]](https://openreview.net/pdf?id=sgGxNSI0Qj) [[OpenReview]](https://openreview.net/forum?id=sgGxNSI0Qj)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/mandela_bench.png' alt="Mandela-Bench: recognizing edited canonical images" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Mandela-Bench: Multimodal Models Remember Canonical Images Instead of Seeing Them**](https://arxiv.org/abs/2609.32763)

Yicheng Bao\*, **Zhenkun Gao\***, Xiahui Guo\*, Mingqian Yang, Xueheng Li, Bangwei Liu, Mingang Chen, Lijun Li, Xuhong Wang, Xin Tan

***International Conference on Learning Representations (ICLR) 2027***

Mandela-Bench shows that multimodal models often describe familiar images from memory even after a recognizable object has been removed.

[[Paper]](https://arxiv.org/abs/2609.32763) [[OpenReview]](https://openreview.net/forum?id=C730NvcGml)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/bapo.png' alt="BAPO framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**BAPO: Behavior-Aware Policy Optimization for Fine-Grained Credit Assignment in Long-Horizon Agents**](https://openreview.net/forum?id=rkpwMfjTvb)

Yihe Liu\*, **Zhenkun Gao\***, Yihong Huang, Yicheng Bao, Xiyue Shang, Xianming Hu, Jiahao Xiong, Kai Zhang

***International Conference on Learning Representations (ICLR) 2027***

BAPO tracks changes in how agents use tools to identify and reward the steps that contribute most to success on long tasks.

[[Paper]](https://openreview.net/pdf?id=rkpwMfjTvb) [[OpenReview]](https://openreview.net/forum?id=rkpwMfjTvb)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div class="compact-figure"><div class="badge">ICLR 2026</div><img style="aspect-ratio: 1200 / 855" src='images/tpru.png' alt="tpru" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**TPRU: Advancing Temporal and Procedural Understanding in Large Multimodal Models**](https://arxiv.org/abs/2602.18884)

**Zhenkun Gao**, Xuhong Wang, Xin Tan, Yuan Xie

***International Conference on Learning Representations (ICLR) 2026***

TPRU trains multimodal models to order shuffled frames, predict what happens next, and recall what happened before.

[[Paper]](https://arxiv.org/abs/2602.18884) [[Code]](https://github.com/Stephen-gzk/TPRU)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div class="compact-figure"><div class="badge">EMNLP 2026</div><img style="aspect-ratio: 1200 / 955" src='images/videosearcher.png' alt="videosearcher" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**VideoSearcher: Empowering Video Deep Research with Multi-Tool Agentic Reasoning via Reinforcement Learning**](https://arxiv.org/abs/2607.02927)

**Zhenkun Gao\***, Yicheng Bao\*, Jinlong Peng\*, Xueheng Li\*, Suyuan Huang\*, Bangwei Liu, Kunquan Li, Zhenye Gan, Tao Hu, Chengjun Xie, Mingqian Yang, Xuanhua He, Zhizhong Zhang, Xin Tan, Chengjie Wang, Yuan Xie

***Conference on Empirical Methods in Natural Language Processing (EMNLP) 2026***

VideoSearcher inspects individual frames and searches the web to answer video questions that require outside knowledge.

[[Paper]](https://arxiv.org/abs/2607.02927) [[Code]](https://github.com/Stephen-gzk/VideoSearcher)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img class='paper-image-with-margin' src='images/memory_explorer.png' alt="memoryexplorer" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Explore with Long-term Memory: A Benchmark and Multimodal LLM-based Reinforcement Learning Framework for Embodied Exploration**](https://arxiv.org/abs/2601.10744)

Sen Wang, Bangwei Liu, **Zhenkun Gao**, Lizhuang Ma, Xuhong Wang, Yuan Xie, Xin Tan

***IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) 2026***

MemoryExplorer trains embodied agents to use memories of earlier observations when deciding where to explore next.

[[Paper]](https://arxiv.org/abs/2601.10744) [[Code]](https://github.com/wangsen99/LMEE)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026 Findings</div><img class='paper-image-with-margin' src='images/llava_radz.png' alt="llava-radz" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**LLaVA-RadZ: Can Multimodal Large Language Models Effectively Tackle Zero-shot Radiology Recognition?**](https://arxiv.org/abs/2503.07487)

Bangyan Li\*, Wenxuan Huang\*, **Zhenkun Gao\***, Yeqiang Wang, Yunhang Shen, Jingzhong Lin, Ling You, Yuxiang Shen, Shaohui Lin, Wanli Ouyang, Yuling Sun

***Findings of the Association for Computational Linguistics: EMNLP 2026***

LLaVA-RadZ aligns radiology images with medical concepts so a model can recognize diseases without labeled examples of the target conditions.

[[Paper]](https://arxiv.org/abs/2503.07487)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TCSVT 2026</div><img src='images/lookwise.png' alt="LookWise framework for adaptive fine-grained visual reasoning" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**LookWise: Knowing When and Where to Look for Fine-Grained Visual Reasoning in Multimodal Large Language Models**](https://arxiv.org/abs/2603.00171)

Yuxiang Shen\*, Hailong Huang\*, **Zhenkun Gao\***, Xueheng Li, Man Zhou, Chengjun Xie, Haoxuan Che, Xuanhua He, Jie Zhang

***IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), 2026***

LookWise uses model confidence to decide when to zoom in and the question to guide where to look.

[[Paper]](https://arxiv.org/abs/2603.00171) [[Code]](https://github.com/Xiaoxiang100/LookWise)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/watch_think_interact.png' alt="Watch-Think-Interact framework for streaming video reasoning" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Watch-Think-Interact: Bootstrapping Long-Horizon Multi-Turn Streaming Video Reasoning with Reinforcement Learning**](https://arxiv.org/abs/2609.37035)

Ziheng Huang\*, Yicheng Bao\*, Xueheng Li\*, **Zhenkun Gao\***, Bangwei Liu\*, Kunquan Li, Yuxiang Shen, Bangyan Li, Xuejiao Wang, Changbo Wang, Gaoqi He

***AAAI Conference on Artificial Intelligence (AAAI), 2027***

Watch-Think-Interact trains video agents to decide when to answer, wait for more evidence, or revisit an earlier moment.

[[Paper]](https://arxiv.org/abs/2609.37035)

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Position Paper</div><img class='paper-image-with-margin' src='images/embodied.png' alt="trustworthy-eai" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Towards Safe and Trustworthy Embodied AI: Foundations, Status, and Prospects**](https://openreview.net/pdf?id=Eu6Yt21Alv)

Xin Tan, Bangwei Liu, Yicheng Bao, Qijian Tian, **Zhenkun Gao**, Xiongbin Wu, Zhihao Luo, Sen Wang, Yuqi Zhang, Xuhong Wang, Chaochao Lu, Bowen Zhou

***Position Paper***

We identify safety risks at each stage of embodied decision-making and propose five levels of maturity for assessing how agents anticipate them.

[[Paper]](https://openreview.net/pdf?id=Eu6Yt21Alv) [[News]](https://mp.weixin.qq.com/s/CgBf-ZvMgfsWOrFlGKPZ8g)

</div>
</div>


# 📅 Academic Services

- Conference Reviewer: ICML 2026, ECCV 2026, CVPR 2026, ICLR 2026, ICCV 2025


# 💼 Internships

<ul class="internship-list">
  <li>
    <span class="internship-brand tencent"><img src="images/tencent.svg" alt=""></span>
    <div class="internship-details">
      <strong><a href="https://www.tencent.com/en-us/">Tencent</a></strong>
      <span class="internship-date">Jan 2026 – Present</span>
      <span class="internship-role">Research Intern · Mentor <a href="https://pjl1995.github.io/">Jinlong Peng</a></span>
    </div>
  </li>
  <li>
    <span class="internship-brand shlab"><img src="images/shanghai-ai-lab.png" alt=""></span>
    <div class="internship-details">
      <strong><a href="https://www.shlab.org.cn/">Shanghai AI Laboratory</a></strong>
      <span class="internship-date">Oct 2024 – Jan 2026</span>
      <span class="internship-role">Research Intern · Mentor <a href="https://wangxuhongcn.github.io/">Xuhong Wang</a></span>
    </div>
  </li>
</ul>

# 📖 Educations

<ul class="internship-list">
  <li>
    <span class="internship-brand university-crest"><img class="cuhk-crest" src="images/cuhk.png" alt=""></span>
    <div class="internship-details">
      <strong><a href="https://www.cuhk.edu.hk/english/">The Chinese University of Hong Kong (CUHK)</a></strong>
      <span class="internship-date">Expected start · Aug 2027</span>
      <span class="internship-role">Ph.D. in <a href="https://www.cse.cuhk.edu.hk/">Computer Science and Engineering</a> · Hong Kong, China</span>
      <span class="internship-role">Prospective advisor · <a href="https://www.cse.cuhk.edu.hk/people/faculty/pheng-ann-heng/">Prof. Pheng Ann Heng</a></span>
    </div>
  </li>
  <li>
    <span class="internship-brand university-crest"><img src="images/ecnu.svg" alt=""></span>
    <div class="internship-details">
      <strong><a href="https://english.ecnu.edu.cn/">East China Normal University (ECNU)</a></strong>
      <span class="internship-date">Sep 2024 – Present</span>
      <span class="internship-role">M.S. in Computer Science and Technology · Shanghai, China</span>
      <span class="internship-role">Advisor · <a href="https://faculty.ecnu.edu.cn/_s16/xy2_11342/main.psp">Prof. Yuan Xie</a></span>
    </div>
  </li>
  <li>
    <span class="internship-brand university-crest"><img src="images/xmu.svg" alt=""></span>
    <div class="internship-details">
      <strong><a href="https://en.xmu.edu.cn/">Xiamen University (XMU)</a></strong>
      <span class="internship-date">Sep 2020 – Jun 2024</span>
      <span class="internship-role">B.Eng. in Software Engineering (卓越班) · Xiamen, China</span>
      <span class="internship-role">GPA: 3.678/4.00 (Rank: 14/136)</span>
    </div>
  </li>
</ul>

# 🏅 Selected Awards

- *2026.09* &ensp; **China National Scholarship** (Top 0.2%)
- *2024.06* &ensp; Outstanding Graduate of Xiamen University
- *2020 - 2024* &ensp; Merit Student of Xiamen University (Twice)
- *2020 - 2024* &ensp; First-Class Academic Excellence Scholarship, Xiamen University (Twice)
- *2022.09* &ensp; Academic Innovation Scholarship, Xiamen University
- *2020 - 2024* &ensp; Outstanding Communist Youth League Member, Xiamen University (Three Times)
