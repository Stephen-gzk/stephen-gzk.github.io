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

I am a second-year M.S. student at the [School of Computer Science and Technology](http://www.cs.ecnu.edu.cn/), [East China Normal University (ECNU)](https://english.ecnu.edu.cn/), advised by Prof. [Yuan Xie](https://faculty.ecnu.edu.cn/_s16/xy2_11342/main.psp). Before that, I received my B.Eng. degree in Software Engineering from the [School of Informatics](https://informatics.xmu.edu.cn/), [Xiamen University (XMU)](https://en.xmu.edu.cn/) in 2024. Currently, I am a research intern at [Tencent](https://www.tencent.com/en-us/). Previously, I spent a wonderful time at [Shanghai AI Laboratory](https://www.shlab.org.cn/) as a research intern.

My research interest mainly includes **Multimodal Large Language Models (MLLMs)** and **Reinforcement Learning**. Recently, I focus on exploring **Video Deep Research**, **Agentic RL**, and **Embodied AI**, aiming to empower MLLMs with stronger temporal understanding, multi-tool agentic reasoning, and decision-making abilities in real-world scenarios.

> 📢📢📢 If you would like to discuss potential opportunities for collaboration, please feel free to [contact me](mailto:51275901149@stu.ecnu.edu.cn). 😊


# 🔥 News

<div class="news-scroll" role="region" aria-label="News" tabindex="0" markdown="1">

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

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img class='paper-image-with-margin' src='images/tpru.png' alt="tpru" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**TPRU: Advancing Temporal and Procedural Understanding in Large Multimodal Models**](https://arxiv.org/abs/2602.18884)

**Zhenkun Gao**, Xuhong Wang, Xin Tan, Yuan Xie

***International Conference on Learning Representations (ICLR) 2026***

[[Paper]](https://arxiv.org/abs/2602.18884) [[Code]](https://github.com/Stephen-gzk/TPRU)

*We build TPRU, a large-scale high-quality dataset for temporal and procedural understanding with three complementary tasks (temporal reordering, next-frame prediction, and previous-frame recall), and fine-tune Qwen2.5-VL (3B/7B/32B) with GRPO-based reinforcement learning. TPRU-7B achieves significant gains on public multi-image benchmarks such as MUIRBench and LEGO-Puzzles, boosting TPRU-Test accuracy from 50.33% to 75.70%.*

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026</div><img class='paper-image-with-margin' src='images/videosearcher.png' alt="videosearcher" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**VideoSearcher: Empowering Video Deep Research with Multi-Tool Agentic Reasoning via Reinforcement Learning**](https://arxiv.org/abs/2607.02927)

**Zhenkun Gao\***, Yicheng Bao\*, Jinlong Peng\*, Xueheng Li\*, Suyuan Huang\*, Bangwei Liu, Kunquan Li, Zhenye Gan, Tao Hu, Chengjun Xie, Mingqian Yang, Xuanhua He, Zhizhong Zhang, Xin Tan, Chengjie Wang, Yuan Xie

***Conference on Empirical Methods in Natural Language Processing (EMNLP) 2026***

[[Paper]](https://arxiv.org/abs/2607.02927) [[Code]](https://github.com/Stephen-gzk/VideoSearcher)

*We propose VideoSearcher, a closed-loop multi-tool agent framework for Video Deep Research, which unifies key-frame localization, local zoom-in, image search, and web search for video clue grounding, open-web retrieval, and evidence integration. We further develop a video-centric training data pipeline and BiSPO, a dual-branch sequence-level RL algorithm that decouples answer-accuracy optimization from tool-use behavior optimization. VideoSearcher-8B reaches an average score of 57.66% on 8 search-oriented benchmarks, outperforming the Qwen3-VL-8B agentic baseline by 15.71% on average.*

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img class='paper-image-with-margin' src='images/memory_explorer.png' alt="memoryexplorer" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Explore with Long-term Memory: A Benchmark and Multimodal LLM-based Reinforcement Learning Framework for Embodied Exploration**](https://arxiv.org/abs/2601.10744)

Sen Wang, Bangwei Liu, **Zhenkun Gao**, Lizhuang Ma, Xuhong Wang, Yuan Xie, Xin Tan

***IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) 2026***

[[Paper]](https://arxiv.org/abs/2601.10744) [[Code]](https://github.com/wangsen99/LMEE)

*We develop MemoryExplorer, a multimodal LLM-based embodied exploration framework targeting memory maintenance, environment exploration, and decision planning in long-horizon complex tasks. The model is trained with GRPO-based reinforcement learning to actively leverage long-term memory, unifying cognition, memory, and decision-making of embodied agents. I mainly contributed to building the core evaluation pipeline and writing the experimental sections.*

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026 Findings</div><img class='paper-image-with-margin' src='images/llava_radz.png' alt="llava-radz" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**LLaVA-RadZ: Can Multimodal Large Language Models Effectively Tackle Zero-shot Radiology Recognition?**](https://arxiv.org/abs/2503.07487)

Bangyan Li\*, Wenxuan Huang\*, **Zhenkun Gao\***, Yeqiang Wang, Yunhang Shen, Jingzhong Lin, Ling You, Yuxiang Shen, Shaohui Lin, Wanli Ouyang, Yuling Sun

***Findings of the Association for Computational Linguistics: EMNLP 2026***

[[Paper]](https://arxiv.org/abs/2503.07487)

*We propose LLaVA-RadZ, a simple yet effective framework for zero-shot medical disease recognition that fully exploits existing MLLM features. We design an end-to-end Decoding-Side Feature Alignment Training (DFAT) strategy that leverages the MLLM decoder architecture with modality-specific tokens, and a Domain Knowledge Anchoring Module (DKAM) that taps into the intrinsic medical knowledge of large models to mitigate the category semantic gap in image-text alignment. LLaVA-RadZ significantly outperforms traditional MLLMs in zero-shot disease recognition and achieves performance comparable to well-established, highly-optimized CLIP-based approaches.*

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TCSVT 2026</div><img src='images/lookwise.png' alt="LookWise framework for adaptive fine-grained visual reasoning" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**LookWise: Knowing When and Where to Look for Fine-Grained Visual Reasoning in Multimodal Large Language Models**](https://arxiv.org/abs/2603.00171)

Yuxiang Shen\*, Hailong Huang\*, **Zhenkun Gao\***, Xueheng Li, Man Zhou, Chengjun Xie, Haoxuan Che, Xuanhua He, Jie Zhang

***IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), 2026***

[[Paper]](https://arxiv.org/abs/2603.00171) [[Code]](https://github.com/Xiaoxiang100/LookWise)

*We propose LookWise, a training-free framework for adaptive fine-grained visual reasoning. A confidence-based module decides when additional visual evidence is needed, while semantic-guided localization determines where to inspect, reducing redundant cropping and improving target grounding. LookWise improves accuracy on fine-grained and high-resolution visual reasoning benchmarks across MLLM backbones, while achieving approximately 4× faster inference than the search-based method ZoomEye.*

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/watch_think_interact.png' alt="Watch-Think-Interact framework for streaming video reasoning" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Watch-Think-Interact: Bootstrapping Long-Horizon Multi-Turn Streaming Video Reasoning with Reinforcement Learning**](https://arxiv.org/abs/2609.37035)

Ziheng Huang\*, Yicheng Bao\*, Xueheng Li\*, **Zhenkun Gao\***, Bangwei Liu\*, Kunquan Li, Yuxiang Shen, Bangyan Li, Xuejiao Wang, Changbo Wang, Gaoqi He

***AAAI Conference on Artificial Intelligence (AAAI), 2027***

[[Paper]](https://arxiv.org/abs/2609.37035)

*We propose Watch-Think-Interact (WTI), a closed-loop framework for long-horizon multi-turn streaming video reasoning that combines compact time-indexed memory with selective visual recall. The agent learns when to answer, wait for future evidence, or revisit an observed video interval. We construct WTI-82K with 82,335 timed questions across 4,812 interaction trajectories and introduce Stream-GDPO to optimize outcome, format, recall, and memory rewards over complete multi-turn rollouts. WTI achieves 83.3% on StreamingBench and 73.6% on OVO-Bench, setting a new open-source state of the art.*

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Position Paper</div><img class='paper-image-with-margin' src='images/embodied.png' alt="trustworthy-eai" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Towards Safe and Trustworthy Embodied AI: Foundations, Status, and Prospects**](https://openreview.net/pdf?id=Eu6Yt21Alv)

Xin Tan, Bangwei Liu, Yicheng Bao, Qijian Tian, **Zhenkun Gao**, Xiongbin Wu, Zhihao Luo, Sen Wang, Yuqi Zhang, Xuhong Wang, Chaochao Lu, Bowen Zhou

***Position Paper***

[[Paper]](https://openreview.net/pdf?id=Eu6Yt21Alv) [[News]](https://mp.weixin.qq.com/s/CgBf-ZvMgfsWOrFlGKPZ8g)

*A position paper on safe and trustworthy Embodied AI (EAI). We deconstruct the workflow of embodied agents into four core stages — instruction understanding, environmental perception, behavior planning, and physical interaction — systematically review the safety and trustworthiness challenges at each stage, and propose a five-level maturity roadmap towards proactive, intrinsically safe EAI systems.*

</div>
</div>


---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/mandela_bench.png' alt="Mandela-Bench: recognizing edited canonical images" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Mandela-Bench: Multimodal Models Remember Canonical Images Instead of Seeing Them**](https://arxiv.org/abs/2609.32763)

Yicheng Bao\*, **Zhenkun Gao\***, Xiahui Guo\*, Mingqian Yang, Xueheng Li, Bangwei Liu, Mingang Chen, Lijun Li, Xuhong Wang, Xin Tan

***arXiv Preprint, 2026***

[[Paper]](https://arxiv.org/abs/2609.32763)

*We introduce Mandela-Bench to evaluate whether multimodal models can use world knowledge to verify edits to familiar canonical images. The benchmark contains 1,359 knowledge-only forgeries, 148 anchor-free edited controls, and 474 untouched originals, evaluating both forgery detection and fact-grounded explanations. Across 36 models, we find that recognition can bias verification toward remembered images: models still name removed public figures in up to 72.7% of responses, and only one model provides knowledge-grounded detection on at least half of the forged images under explicit verification prompts.*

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
    <span class="internship-brand"><img src="images/ecnu.svg" alt=""></span>
    <div class="internship-details">
      <strong><a href="https://english.ecnu.edu.cn/">East China Normal University (ECNU)</a></strong>
      <span class="internship-date">Sep 2024 – Present</span>
      <span class="internship-role">M.S. in Computer Science and Technology · Shanghai, China</span>
    </div>
  </li>
  <li>
    <span class="internship-brand"><img src="images/xmu.svg" alt=""></span>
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
