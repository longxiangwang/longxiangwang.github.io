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
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data.json" %}

<span class='anchor' id='about-me'></span>

I am currently a final-year Ph.D. student in [Computer Science](https://www.cs.cityu.edu.hk/) at the [City University of Hong Kong](https://www.cityu.edu.hk/), supervised by Prof.[Cong Wang](https://www.cs.cityu.edu.hk/~congwang/). I am also a visiting Ph.D. student at [ETH Zürich](https://ethz.ch/), hosted by Prof.[Adrian Perrig](https://netsec.ethz.ch/people/aperrig/) in the [Network Security Group](https://netsec.ethz.ch/), where I work on networking for distributed LLM agent systems. Previously, I visited [Zhejiang University](https://www.zju.edu.cn/) and worked with Prof.[Yajin Zhou](https://yajin.org/) on LLM-based multi-agent smart contract auditing. Before that, I obtained my B.Eng. from Wuhan University.
<!-- under the supervision of Prof.[Gao XUN]() -->

My research lies at the intersection of security and AI, with a current focus on **LLM agent security**. On one side, I study how to secure LLM applications and agent systems, including agent guardrails, agent permission control, and prompt leakage in multi-tenant LLM serving. On the other side, I explore how LLMs and machine learning can strengthen security, such as smart contract auditing and risk estimation for encrypted databases.

**I am expected to graduate in 2027 and am actively looking for job opportunities. Please feel free to reach out!**

<!-- My research lies at the intersection of cybersecurity and AI. 
Particularly, I am focused on exploring how advanced machine learning techniques can be leveraged to enhance existing privacy measures, including searchable encryption, blochchain, and in-vehicle networks. -->

<!-- 
 My research interest includes information security, cryptography with recent focus on encrypted search and quantum-proof cryptography. I have published more than 40 more papers data security papers with total <a href='https://scholar.google.com/citations?user=HY5jH_MAAAAJ&hl=en'><img src="https://img.shields.io/endpoint?url=https://cdn.jsdelivr.net/gh/leixu-crypto/leixu-crypto.github.io/google-scholar-stats/gs_data.json&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>, including ACM CCS, VLDB, USENIX NDSI, IEEE INFOCOM, ACM ASIACCS, IEEE Transactions on Dependable and Secure Computing, IEEE Transactions on Information Forensics and Security, IEEE Transactions on Services Computing and so on.   -->


# 🔥 News
- *2026.11*: &nbsp;🎉🎉 Our paper "ForkSentry: LLM-enhanced Multi-agent Framework for Smart Contract Auditing in Forked Projects" was accepted by IEEE TDSC!
- *2026.9*: &nbsp;🎉🎉 Our paper "TWIST: Private Tenant-Dedicated LLM Serving via Joint Model-Token Transformation" was accepted by ACM CCS 26!
- *2026.2*: &nbsp;🎉🎉 Our paper "OptiLeak: Efficient Prompt Reconstruction via Reinforcement Learning in Multi-tenant LLM Services" is now available on arXiv!
- *2025.1*: &nbsp;🎉🎉 Our paper "ALERT: Machine Learning-Enhanced Risk Estimation for Databases Supporting Encrypted Queries" was accepted by USENIX Security 25!
- *2024.12*: &nbsp;🎉🎉 Our paper "CALM: Curiosity-Driven Auditing for Large Language Models" was accepted by AAAI 25 as a poster!
- *2024.10*: &nbsp;🎉🎉 Our paper "Deploying Intrusion Detection on In-Vehicle Networks: Challenges and Opportunities" was accepted by IEEE Network Magazine!
 

# 📝 Selected Publications （* for co-first authors）

## Preprint
- [OptiLeak: Efficient Prompt Reconstruction via Reinforcement Learning in Multi-tenant LLM Services](https://arxiv.org/abs/2602.20595) ![arXiv](https://img.shields.io/badge/arXiv-2026-green?style=flat-square)  
  **Longxiang Wang**, Xiang Zheng, Xuhao Zhang, Yao Zhang, Ye Wu, Cong Wang   
  *arXiv preprint, 2026*

- ["You're Right, Let Me Fix It": How LLM Agents Damage Correct Work When Falsely Accused](https://arxiv.org/abs/2609.32616) ![arXiv](https://img.shields.io/badge/arXiv-2026-green?style=flat-square)  
  Xutao Mao, Rui Qian, **Longxiang Wang**, Xinjian Yi, Mingxuan Li, Linghan Chen, Yudong Gao, Xiang Zheng, Cong Wang   
  *arXiv preprint, 2026*

## Conference Papers
- [ALERT: Machine Learning-Enhanced Risk Estimation for Databases Supporting Encrypted Queries](https://www.usenix.org/conference/usenixsecurity25/presentation/wang-longxiang) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![USENIX SEC](https://img.shields.io/badge/USENIX%20SEC-2025-blue?style=flat-square)  
  **Longxiang Wang**\*, Lei Xu\*, Yufei Chen, Ying Zou, Cong Wang   
  *In Proc. of the 34th USENIX Security Symposium (**USENIX SEC’25**), 2025*

- [TWIST: Private Tenant-Dedicated LLM Serving via Joint Model-Token Transformation](https://doi.org/10.1145/3830454.3846779) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![ACM CCS](https://img.shields.io/badge/ACM%20CCS-2026-blue?style=flat-square)  
  Qizhi Zhang, Yufei Chen, Yu Lin, Wenqiang Ruan, Quanwei Cai, Daode Zhang, **Longxiang Wang**, Jue Hong, Ye Wu, Cong Wang   
  *In Proc. of the 2026 ACM SIGSAC Conference on Computer and Communications Security (**CCS'26**), 2026*

- [CALM: Curiosity-Driven Auditing for Large Language Models](https://arxiv.org/abs/2501.02997) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![AAAI 2025](https://img.shields.io/badge/AAAI-2025-blue?style=flat-square)  
  Xiang Zheng, **Longxiang Wang**, Yi Liu, Xingjun Ma, Chao Shen, Cong Wang   
  *In Proc. of the 39th Annual AAAI Conference on Artificial Intelligence (**AAAI'25**), 2025*  



## Journal Papers
<!-- 
- [Toward Full Accounting for Leakage Exploitation and Mitigation in Dynamic Encrypted Databases](https://ieeexplore.ieee.org/document/10185078) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TDSC 2024](https://img.shields.io/badge/TDSC-2024-blue?style=flat-square)   
  **Lei Xu**, Anxin Zhou, Huayi Duan, Cong Wang, Qian Wang, and Xiahua Jia  
  *IEEE Transactions on Dependable and Secure Computing (**TDSC**), 2024*  

- [Privacy Enhanced Authentication for Online Learning Healthcare Systems](https://ieeexplore.ieee.org/document/10045827) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TSC 2024](https://img.shields.io/badge/TSC-2024-blue?style=flat-square)   
  Jianghua Liu, Jian Yang, Xingyi Huang, **Lei Xu**\*, and Yang Xiang  
  *IEEE Transactions on Services Computing (**TSC**), 2024*  

- [Practical Multi-Source Multi-Client Searchable Encryption With Forward Privacy: Refined Security Notion and New Constructions](#) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TDSC 2024](https://img.shields.io/badge/TDSC-2024-blue?style=flat-square)   
  Lin Mei, Chungen Xu, **Lei Xu**, Xingliang Yuan, and Joseph K. Liu  
  *IEEE Transactions on Dependable and Secure Computing (**TDSC**), 2024*   -->
 
- [ForkSentry: LLM-enhanced Multi-agent Framework for Smart Contract Auditing in Forked Projects](#) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TDSC 2026](https://img.shields.io/badge/TDSC-2026-blue?style=flat-square)  
  **Longxiang Wang**, Yufeng Hu, Lei Wu, Yajin Zhou, Wei-Bin Lee, Cong Wang  
  *IEEE Transactions on Dependable and Secure Computing (**TDSC**), 2026*  

- [Deploying Intrusion Detection on In-Vehicle Networks: Challenges and Opportunities](https://ieeexplore.ieee.org/document/10738266) ![JCR Q1](https://img.shields.io/badge/JCR-Q1-purple?style=flat-square) ![MNET 2024](https://img.shields.io/badge/MNET-2024-blue?style=flat-square)  
  **Longxiang Wang**, Qingchuan Zhao, Wei-Bin Lee, Cong Wang  
  *IEEE Network Magazine, 2024*  

<!-- 
- [Towards Efficient Cryptographic Data Validation Service in Edge Computing](https://ieeexplore.ieee.org/document/9534675) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TSC 2023](https://img.shields.io/badge/TSC-2023-blue?style=flat-square)   
  **Lei Xu**\*, Xingliang Yuan, Zhengxiang Zhou, Cong Wang, and Chungen Xu  
  *IEEE Transactions on Services Computing (**TSC**), vol.16, no.1, pp. 656 - 669, 2023*  

- [PEBA: Enhancing User Privacy and Coverage of Safe Browsing Services](https://ieeexplore.ieee.org/document/9880540) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TDSC 2023](https://img.shields.io/badge/TDSC-2023-blue?style=flat-square)    
  Yuefeng Du, Huayi Duan, **Lei Xu**, Helei Cui, Cong Wang, Qian Wang  
  *IEEE Transactions on Dependable and Secure Computing (**TDSC**), vol.20, no.5, pp.4343 - 4358, 2023*  

- [Toward a Secure, Rich, and Fair Query Service for Light Clients on Public Blockchains](#) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TDSC 2022](https://img.shields.io/badge/TDSC-2022-blue?style=flat-square)    
  Chengjun Cai, **Lei Xu**, Anxin Zhou, and Cong Wang  
  *IEEE Transactions on Dependable and Secure Computing (**TDSC**), vol.19, no.6, pp.3640 - 3655, 2022*  

- [Forward and Backward Private DSSE for Range Queries](#) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TDSC 2022](https://img.shields.io/badge/TDSC-2022-blue?style=flat-square)    
  Cong Zuo, Shifeng Sun, Joseph K. Liu, Jun Shao, Josef Pieprzyk, and **Lei Xu**  
  *IEEE Transactions on Dependable and Secure Computing (**TDSC**), vol.19, no.1, pp.328 - 338, 2022*  


- [Interpreting and Mitigating Leakage-Abuse Attacks in Searchable Symmetric Encryption](https://ieeexplore.ieee.org/document/9617627) ![CCF A](https://img.shields.io/badge/CCF-A-red?style=flat-square) ![TDSC 2022](https://img.shields.io/badge/TIFS-2021-blue?style=flat-square)    
  **Lei Xu**, Huayi Duan, Anxin Zhou, Xingliang Yuan, and Cong Wang  
  *IEEE Transactions on Information Forensics and Security (**TIFS**), vol.16, pp.5310 - 5325, 2021*  

- [Enabling Authorized Encrypted Search for Multi-Authority Medical Databases](https://ieeexplore.ieee.org/document/8668554) ![JCR Q1](https://img.shields.io/badge/JCR-Q1-purple?style=flat-square) ![TETC 2021](https://img.shields.io/badge/TETC-2021-blue?style=flat-square)   
  **Lei Xu**, Shifeng Sun, Xingliang Yuan, Joseph Liu, Cong Zuo, and Chungen Xu  
  *IEEE Transactions on Emerging Topics in Computing (**TETC**), vol.9, no.1, pp.534 - 546, 2021*   -->

<!-- [**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

# 📖 Experiences and Educations
- *2026.10 - To Date*, Visiting Ph.D. Student, supervised by Prof.[Adrian Perrig](https://netsec.ethz.ch/people/aperrig/), ETH Zürich.
- *2024.12 - 2025.06*, Visiting Ph.D. Student, supervised by Prof.[Yajin Zhou](https://yajin.org/), Zhejiang University.
- *2023.09 - To Date*, Ph.D. Student, suprvised by Prof.[Cong Wang](https://www.cs.cityu.edu.hk/~congwang/), Department of Computer Science, City University of Hong Kong.
- *2019.09 - 2023.07*, Bachelor of Engineering, School of Electronic Information, Wuhan University. 

# 💻 Services

<!-- ## Technical Program Committee Member
- 2025: ACM AsiaCCS
- 2024: IEEE MSN, PST, CIKM
- 2023: EAI TRIDENTCOM
- 2021: Qshine
- 2020: BlockApp -->

## Conference Committee
- USENIX Security 2026 Artifact Evaluation Committee (AEC), ⭐ **[Noteworthy Reviewer Recognition](https://secartifacts.github.io/usenixsec2026/awards#-noteworthy-reviewer-recognition)**

## Reviewer and External Reviewer
<!-- - AsiaCrypt 2024, AsiaCrypt 2023, Trustcom 2020, etc. -->
- Conference: ICLR 2026, ICML 2026
- Journal: IEEE TDSC

## Teaching
- Teaching Assistant, CS6290 Privacy-enhancing Technologies, Sem B, 2024-2025
- Teaching Assistant, CS2310 Computer Programming, Sem A, 2024-2025
- Teaching Assistant, CS5491 Artificial Intellegence, Sem B, 2023-2024
- Teaching Assistant, CS2310 Computer Programming, Sem A, 2023-2024
- Teaching Assistant, Analogue Circuit II, Sem A, 2021-2022


<!-- # 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)

# 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->

# 💬 Visitor Tracking
<div style="width: 50%; margin: 0 auto;">
    <script type="text/javascript" id="mapmyvisitors" src="//mapmyvisitors.com/map.js?d=NX1-e7IPKU0zTvPOaJJco8y9O10Ua_Rn6rM91enmAsM&cl=ffffff&w=a"></script>
</div>

---
<div style="text-align: center; margin-top: 20px;">
    <i>Updated: 
    <script>
        var d = new Date(document.lastModified);
        document.write(d.toLocaleString('en-US', { month: 'short', year: 'numeric' }), ' ');
    </script>
    </i>
</div>