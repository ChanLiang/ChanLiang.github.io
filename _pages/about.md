---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
hide_title: true
redirect_from: 
  - /about/
  - /about.html
---

## About me

I am a postdoctoral researcher in the [EPFL](https://www.epfl.ch/en/) [NLP Lab](https://nlp.epfl.ch/index.html), working with [Prof. Antoine Bosselut](https://atcbosselut.github.io/).
I received my Ph.D. from [The Chinese University of Hong Kong](https://www.cuhk.edu.hk/english/index.html), advised by [Prof. Kam-Fai Wong](https://www1.se.cuhk.edu.hk/~kfwong/), 
and was a visiting researcher at [LMU Munich](https://www.lmu.de/en/) with [Prof. Hinrich Schütze](https://cisnlp.github.io/about/). 
Earlier, I received my M.S. from Peking University and B.S. from Northwestern Polytechnical University.

I study how to train large language models from imperfect signals. In post-training the supervision is always imperfect, yet standard recipes often ignore it. I work on understanding how these imperfections shape what the model learns, and on building training methods that learn reliably from them.

* **Learning from experience.** LLM reasoning and interaction often unfold over long horizons, yet feedback is typically sparse, with only a single reward at the end. We study how to make better use of such feedback through principled credit assignment, targeted exploration, and learning from failures. [[BRIDGE](https://arxiv.org/pdf/2509.06948) ICML'26, [EEPO](https://openreview.net/pdf?id=ObF4WIMkY6) ICLR'26, [PosteriorTD](https://openreview.net/pdf?id=frQZP31oP9) ICLR'27, [TTT-retry](https://openreview.net/pdf?id=rfMY82zg3B) ICLR'27]  
* **Robust alignment.** Maintaining LLM alignment with human values is challenging: a range of downstream operations can undo it, from adversarial inputs to malicious fine-tuning. We build robust alignment methods that hold up across diverse settings. [[PEARL](https://openreview.net/pdf?id=txoJvjfI9w) ICLR'25, [VAA](https://openreview.net/pdf?id=EMHED4WTHT) ICML'25]  
* **Trustworthy generation.** LLM-generated content is increasingly shaping how people access information and make decisions. We examine its reliability in search and recommendation, and develop methods to make it traceable. [[WatME](https://aclanthology.org/2024.acl-long.496/) ACL'24, [CONNER](https://aclanthology.org/2023.emnlp-main.390.pdf) EMNLP'23, [FORGE](https://arxiv.org/pdf/2606.13610) EMNLP'26]
  
Feel free to reach out if you’d like to chat about research or explore potential opportunities.

## News

* [12/2026] Two papers on [on-policy distillation](https://openreview.net/pdf?id=frQZP31oP9) and [test-time learning](https://openreview.net/pdf?id=rfMY82zg3B) accepted at ICLR 2027.
* [08/2026] One paper on [agentic memory](https://arxiv.org/pdf/2608.07622) accepted at AAAI 2027.
* [10/2026] I am invited to serve as an Area Chair of ACL ARR.
* [09/2026] Two papers accepted at Math-AI@NeurIPS 2026.
* [08/2026] One survey accepted to ACM Computing Surveys.
* [08/2026] One paper on [generation-as-recommendation](https://arxiv.org/pdf/2606.13610) accepted at EMNLP 2026.
* [07/2026] Joined EPFL as a postdoc with Prof. Antoine Bosselut.
* [06/2026] Passed my Ph.D. oral defense.
* [05/2026] One paper on [densifying RL rewards](https://arxiv.org/abs/2509.06948) accepted at ICML 2026.
* [01/2026] One paper on [enhancing RL exploration](https://openreview.net/pdf?id=ObF4WIMkY6) accepted at ICLR 2026.
* [05/2025] One paper on [resilient safety alignment](https://openreview.net/pdf?id=EMHED4WTHT) accepted at ICML 2025.
* [02/2025] One paper on [robust instruction tuning](https://openreview.net/pdf?id=txoJvjfI9w) accepted at ICLR 2025.
* [05/2024] One paper on [LLM watermarking](https://aclanthology.org/2024.acl-long.496.pdf) accepted at ACL 2024.
* [10/2023] One paper on [generation-as-retrieval](https://aclanthology.org/2023.emnlp-main.390.pdf) accepted at EMNLP 2023.

## Selected publications ([Full list](/publications/))


- [Test-time Learning from Reasoning Failures](https://openreview.net/pdf?id=rfMY82zg3B)  
  **Liang Chen**, Tong Che, Zeming Chen, Li Shen, Antoine Bosselut  
  *ICLR 2027*


- [Student as Prior, Teacher as Posterior: A Principle for On-Policy Self-Distillation](https://openreview.net/pdf?id=frQZP31oP9)  
  **Liang Chen**, Xueting Han, Tong Che, Hongzong Li, Jing Bai  
  *ICLR 2027*


- [Beyond Two-Stage Training: Cooperative SFT and RL for LLM Reasoning](https://arxiv.org/abs/2509.06948)  
  **Liang Chen**, Xueting Han, Li Shen, Jing Bai, Kam-Fai Wong  
  *ICML 2026*

- [EEPO: Exploration-Enhanced Policy Optimization via Sample-Then-Forget](https://openreview.net/pdf?id=ObF4WIMkY6)  
  **Liang Chen**, Xueting Han, Qizhou Wang, Bo Han, Jing Bai, Hinrich Schütze, Kam-Fai Wong  
  *ICLR 2026*

- [Vulnerability-Aware Alignment: Mitigating Uneven Forgetting in Harmful Fine-Tuning](https://openreview.net/pdf?id=EMHED4WTHT)  
  **Liang Chen**, Xueting Han, Li Shen, Jing Bai, Kam-Fai Wong  
  *ICML 2025*

- [PEARL: Towards Permutation-Resilient LLMs](https://openreview.net/pdf?id=txoJvjfI9w)  
  **Liang Chen**, Li Shen, Yang Deng, Xiaoyan Zhao, Bin Liang, Kam-Fai Wong  
  *ICLR 2025*

- [WatME: Towards Lossless Watermarking Through Lexical Redundancy](https://aclanthology.org/2024.acl-long.496.pdf)  
  **Liang Chen**, Yatao Bian, Yang Deng, Deng Cai, Shuaiyi Li, Peilin Zhao, Kam-Fai Wong  
  *ACL 2024*

- [Beyond Factuality: A Comprehensive Evaluation of Large Language Models as Knowledge Generators](https://aclanthology.org/2023.emnlp-main.390.pdf)  
  **Liang Chen**, Yang Deng, Yatao Bian, Zeyu Qin, Bingzhe Wu, Tat-Seng Chua, Kam-Fai Wong  
  *EMNLP 2023*

  
---

## Talks

- Learning Good LLMs from Imperfect Data   
  *Invited Talk*, Microsoft Research Asia – November 2025  
  Host: Dr. Jing Bai
  
- Learning Good LLMs from Imperfect Data  
  *Invited Talk*, EPFL – October 2025  
  Host: Prof. Antoine Bosselut

- Beyond Two-Stage Training: Cooperative SFT and RL for Improved LLM Reasoning  
  *PhD Seminar*, LMU Munich – August 2025  
  Host: Prof. Hinrich Schütze

- Vulnerability-Aware Alignment: Protect Open-Source LLMs against Unsafe Fine-tuning  
  *AI Time*, Online Live – June 2025  

- Towards Trustworthy LLMs: Improving Robustness via Post-Training Optimization  
  *PhD Seminar*, LMU Munich – May 2025  
  Host: Prof. Hinrich Schütze

---

## Teaching

Teaching assistant at CUHK:

- Operations Research II (SEEM3440)
- Engineering Innovation and Entrepreneurship (SEEM3450)
- Information Technology Management (SEEM5730)
  
---

## Internships

- Microsoft Research, Systems Research Group
- Tencent AI Lab, Machine Learning Center

---

## Community service

- Area Chair for ACL ARR.

- Program Committee for AAAI 2027.

- Reviewer for ICML, ICLR, NeurIPS, TMLR, AISTATS, ACL, EMNLP, and NAACL.

---

## Miscellaneous

Outside of research, I enjoy walking in parks, as well as swimming, hiking, and table tennis.
  
During my undergrad, I was the runner-up in the Freshmen Cup table tennis singles match and won the team championship three times.

---



<blockquote style="text-align: center; font-style: italic; color: #4b5563; font-size: 1.0em; margin: 4rem auto 3rem; max-width: 30em; border: none;">
  Live long enough to live forever
</blockquote>

