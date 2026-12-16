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

Zero Trust 6G Wireless Blockchain Networks!

<span class='anchor' id='projects'></span>

# 🚀 Open-Source Projects

<div class="proj-card">
  <div class="proj-header">
    <div class="proj-title">guomi-gpu <span class="proj-ver">v12.0</span></div>
    <div class="proj-actions">
      <a class="proj-btn proj-btn-primary" href="/guomi-gpu/">🚀 Live Interactive Dashboard</a>
      <a class="proj-btn" href="/guomi-gpu/#sec-baseline">⚡ vs SOTA Baselines</a>
      <a class="proj-btn" href="https://github.com/lcy1317/guomi-gpu" target="_blank" rel="noopener">💻 GitHub Repo</a>
      <a class="proj-btn" href="/guomi-gpu/guomi_v9_gpu_matrix.csv" target="_blank">📊 360-Row CSV</a>
    </div>
  </div>

  <p style="margin:0.4em 0 0.6em 0;font-size:0.92em;color:#334155;">
    High-performance native CUDA acceleration framework for Chinese commercial cryptography (<strong>SM2 / SM3 / SM4 / SM9</strong>, <code>sm_80..sm_120</code>), featuring GB/T-compliant C++ batch APIs, <code>35/35</code> standard &amp; boundary compliance tests, <code>20/20</code> GmSSL 3.x interop tests, and a unified <strong>12-GPU (7 Dedicated Bare-Metal + 5 Vast.ai Reference)</strong> v12.0 benchmark suite including an identical <strong>RTX 3080 (68 SMs)</strong> directly compared against GAPS Table 4.
  </p>

  <div class="proj-notice">
    <strong>Scope &amp; Attribution Notice:</strong> Non-academic engineering project provided for practitioners who need SM cryptographic computation optimization. Released under MIT License — <strong>must not be claimed as self-developed</strong>; please attribute the source (<code>guomi-gpu</code> / <code>lcy1317</code>).
  </div>

  <a class="proj-preview" href="/guomi-gpu/" title="Click to open the interactive v12.0 12-GPU dashboard">
    <img src="images/guomi_gpu_v10_preview.png" alt="guomi-gpu v12.0 12-GPU Interactive Dashboard Preview" />
  </a>

  <div class="proj-kpis">
    <div class="proj-kpi"><span class="proj-kpi-k">Same-GPU 3080 vs GAPS T4</span><span class="proj-kpi-v">5.92× – 31.54×</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">RTX 5060 Ti v12 UB (≤100%)</span><span class="proj-kpi-v">95.35% / 95.51%</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">12-GPU v12.0 Matrix</span><span class="proj-kpi-v">360 / 360 Verified</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">Peak SM9 Pairing (5090)</span><span class="proj-kpi-v">5.61M op/s (35.29×)</span></div>
  </div>

  <details open style="margin-top:0.6em;">
    <summary style="cursor:pointer;font-size:0.86em;font-weight:700;color:#0f172a;">v12.0 12-GPU Benchmark Highlights (Click to toggle · <a href="/guomi-gpu/">Open Full 30-Op Interactive Charts →</a>)</summary>
    <div class="proj-tbl-wrap">
      <table class="proj-tbl">
        <thead>
          <tr>
            <th>GPU Model</th>
            <th>Env</th>
            <th>Arch / SMs</th>
            <th class="num">SM3 Multi (same GPU)</th>
            <th class="num">SM4 Best (same GPU)</th>
            <th class="num">SM2 Sign (same GPU)</th>
            <th class="num">SM2 Verify</th>
            <th class="num">SM9 Pairing (vs GAPS T4)</th>
          </tr>
        </thead>
        <tbody>
          <tr><td><strong>RTX 3080</strong></td><td>Vast.ai (340W)</td><td>sm_86 · 68</td><td class="num">3,075.1 Gbps (12.20×)</td><td class="num">1,763.2 Gbps (1.47×)</td><td class="num">296.7M (36.1×)</td><td class="num">11.60M (3.77×)</td><td class="num"><strong>0.94M (5.92× same-GPU)</strong></td></tr>
          <tr><td><strong>RTX 4060 Ti</strong></td><td>Bare-Metal</td><td>sm_89 · 34</td><td class="num">2,021.6 Gbps (8.86×)</td><td class="num">995.9 Gbps (1.16×)</td><td class="num">150.4M (29.6×)</td><td class="num">7.38M (4.11×)</td><td class="num">0.96M (6.03×)</td></tr>
          <tr><td><strong>RTX 4070 SUPER</strong></td><td>Bare-Metal</td><td>sm_89 · 56</td><td class="num">3,227.1 Gbps (9.09×)</td><td class="num">1,665.2 Gbps (1.13×)</td><td class="num">274.0M (27.1×)</td><td class="num">14.34M (4.28×)</td><td class="num">1.84M (11.58×)</td></tr>
          <tr><td><strong>RTX 4080 SUPER</strong></td><td>Vast.ai (320W)</td><td>sm_89 · 80</td><td class="num">4,805.1 Gbps (9.93×)</td><td class="num">2,424.5 Gbps (1.22×)</td><td class="num">362.6M (26.1×)</td><td class="num">20.40M (4.46×)</td><td class="num">2.55M (16.03×)</td></tr>
          <tr><td><strong>RTX 4090</strong></td><td>Bare-Metal</td><td>sm_89 · 128</td><td class="num">6,813.9 Gbps (12.30×)</td><td class="num">3,597.9 Gbps (1.17×)</td><td class="num">537.9M (32.1×)</td><td class="num">29.10M (4.34×)</td><td class="num">3.80M (23.90×)</td></tr>
          <tr><td><strong>RTX 5060</strong></td><td>Bare-Metal</td><td>sm_120 · 30</td><td class="num">2,146.7 Gbps (7.17×)</td><td class="num">1,231.2 Gbps (1.61×)</td><td class="num">224.0M (39.9×)</td><td class="num">8.99M (4.30×)</td><td class="num">1.18M (7.42×)</td></tr>
          <tr><td><strong>RTX 5060 Ti</strong></td><td>Bare-Metal</td><td>sm_120 · 36</td><td class="num">2,843.1 Gbps (8.12×)</td><td class="num">1,494.5 Gbps (1.60×)</td><td class="num">265.0M (35.7×)</td><td class="num">11.28M (4.46×)</td><td class="num">1.47M (9.24×)</td></tr>
          <tr><td><strong>RTX 5070</strong></td><td>Vast.ai (200W)</td><td>sm_120 · 48</td><td class="num">3,755.0 Gbps (6.52×)</td><td class="num">2,056.6 Gbps (1.63×)</td><td class="num">379.0M (37.5×)</td><td class="num">15.21M (4.16×)</td><td class="num">1.97M (12.40×)</td></tr>
          <tr><td><strong>RTX 5070 Ti</strong></td><td>Bare-Metal</td><td>sm_120 · 70</td><td class="num">5,234.5 Gbps (9.68×)</td><td class="num">2,813.2 Gbps (1.62×)</td><td class="num">491.0M (39.2×)</td><td class="num">20.89M (4.68×)</td><td class="num">2.73M (17.17×)</td></tr>
          <tr><td><strong>RTX 5080</strong></td><td>Bare-Metal</td><td>sm_120 · 84</td><td class="num">5,764.1 Gbps (8.94×)</td><td class="num">3,221.6 Gbps (1.56×)</td><td class="num">523.3M (37.0×)</td><td class="num">23.56M (4.84×)</td><td class="num">3.05M (19.18×)</td></tr>
          <tr><td><strong>RTX 5090</strong></td><td>Vast.ai (600W)</td><td>sm_120 · 170</td><td class="num">11,066.4 Gbps (11.98×)</td><td class="num">5,734.3 Gbps (1.71×)</td><td class="num">1022.2M (40.8×)</td><td class="num">43.64M (5.16×)</td><td class="num">5.61M (35.29×)</td></tr>
          <tr><td><strong>B200</strong></td><td>Vast.ai (1000W)</td><td>sm_100 · 148</td><td class="num">8,222.1 Gbps (2.47×)</td><td class="num">4,648.1 Gbps (1.81×)</td><td class="num">751.9M (28.1×)</td><td class="num">24.03M (2.99×)</td><td class="num">3.45M (21.70×)</td></tr>
        </tbody>
      </table>
    </div>
    <p style="margin:0.45em 0 0 0;font-size:0.76em;color:#64748b;">
      * GAPS Table 4 Pairing baseline: 158,991.15 op/s (RTX 3080, 68 SMs, <em>Cybersecurity</em> 2024). Vast.ai entries serve strictly as same-instance relative speedup references.
    </p>
  </details>
</div>

<!-- My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


<!-- # 🔥 News
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. -->

# 📝 Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">WCSP 2022</div><img src='images/paperimg/WCSP2022.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[GaS-PBFT: A Game-based Node Selection Consensus Mechanism for Internet of Things](https://ieeexplore.ieee.org/document/10039397)

**Yiheng Jiang**, Yuwei Le, Jiaheng Wang, Xiaohu You

<!-- [**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. -->
**Cite**
- Y. Jiang, Y. Le, J. Wang and X. You, "[GaS-PBFT: A Game-based Node Selection Consensus Mechanism for Internet of Things](https://ieeexplore.ieee.org/document/10039397)," 2022 14th International Conference on Wireless Communications and Signal Processing (WCSP), Nanjing, China, 2022, pp. 17-21, doi: 10.1109/WCSP55476.2022.10039397.

</div>
</div>


<!-- - [GaS-PBFT: A Game-based Node Selection Consensus Mechanism for Internet of Things](https://ieeexplore.ieee.org/document/10039397), Yiheng Jiang, Yuwei Le, Jiaheng Wang, Xiaohu You, **WCSP 2022** -->


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICBC 2025</div><img src='images/paperimg/ICBC2025.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Useful Proof of Work Consensus for Efficient Route Planning as Block Mining](https://link.springer.com/chapter/10.1007/978-3-032-06176-8_5)

**Yiheng Jiang**, Yuwei Le, Rui Jiang, Xiaoyang Zhou, Jiaheng Wang

<!-- [**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. -->
**Cite**
- Y. Jiang, Y. Le, R. Jiang, X. Zhou and J. Wang, "[Useful Proof of Work Consensus for Efficient Route Planning as Block Mining](https://link.springer.com/chapter/10.1007/978-3-032-06176-8_5)," In International Conference on Blockchain (pp. 74-88). Cham: Springer Nature Switzerland.

</div>
</div>


<!-- - [Useful Proof of Work Consensus for Efficient Route Planning as Block Mining](https://link.springer.com/chapter/10.1007/978-3-032-06176-8_5), Yiheng Jiang, Yuwei Le, Rui Jiang, Xiaoyang Zhou, Jiaheng Wang, **ICBC 2025** -->




<div class='paper-box'><div class='paper-box-image'><div><div class="badge">iThings 2022</div><img src='images/paperimg/iThings2022.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Efficient and Secure Collaborative Processing in Mobile Edge Computing via Blockchain](https://ieeexplore.ieee.org/document/9903099)

Yuwei Le, **Yiheng Jiang**, Xintong Ling, Jiaheng Wang

**Cite**
- Y. Le, Y. Jiang, X. Ling and J. Wang, "[Efficient and Secure Collaborative Processing in Mobile Edge Computing via Blockchain](https://ieeexplore.ieee.org/document/9903099)," 2022 IEEE International Conferences on Internet of Things (iThings) and IEEE Green Computing & Communications (GreenCom) and IEEE Cyber, Physical & Social Computing (CPSCom) and IEEE Smart Data (SmartData) and IEEE Congress on Cybermatics (Cybermatics), Espoo, Finland, 2022, pp. 155-160, doi: 10.1109/iThings-GreenCom-CPSCom-SmartData-Cybermatics55523.2022.00061.

</div>
</div>

<!-- - Y. Le, Y. Jiang, X. Ling and J. Wang, "[Efficient and Secure Collaborative Processing in Mobile Edge Computing via Blockchain](https://ieeexplore.ieee.org/document/9903099)," 2022 IEEE International Conferences on Internet of Things (iThings) and IEEE Green Computing & Communications (GreenCom) and IEEE Cyber, Physical & Social Computing (CPSCom) and IEEE Smart Data (SmartData) and IEEE Congress on Cybermatics (Cybermatics), Espoo, Finland, 2022, pp. 155-160, doi: 10.1109/iThings-GreenCom-CPSCom-SmartData-Cybermatics55523.2022.00061. -->


<!-- - [Blockchain-Enabled Secure Data Interactions for Responsive Cyber-Physical Spaces](https://ieeexplore.ieee.org/abstract/document/11100788), Kun Huang, Yuwei Le, Yiheng Jiang, Jiaheng Wang, Xintong Ling, **GC Wkshps 2024** -->

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">GC Wkshps 2024</div><img src='images/paperimg/GC2024.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Blockchain-Enabled Secure Data Interactions for Responsive Cyber-Physical Spaces](https://ieeexplore.ieee.org/abstract/document/11100788)

Kun Huang, Yuwei Le, **Yiheng Jiang**, Jiaheng Wang, Xintong Ling

**Cite**
- K. Huang, Y. Le, Y. Jiang, J. Wang and X. Ling, "[Blockchain-Enabled Secure Data Interactions for Responsive Cyber-Physical Spaces](https://ieeexplore.ieee.org/abstract/document/11100788)," 2024 IEEE Globecom Workshops (GC Wkshps), Cape Town, South Africa, 2024, pp. 1-6, doi: 10.1109/GCWkshp64532.2024.11100788.


</div>
</div>

<!-- - K. Huang, Y. Le, Y. Jiang, J. Wang and X. Ling, "[Blockchain-Enabled Secure Data Interactions for Responsive Cyber-Physical Spaces](https://ieeexplore.ieee.org/abstract/document/11100788)," 2024 IEEE Globecom Workshops (GC Wkshps), Cape Town, South Africa, 2024, pp. 1-6, doi: 10.1109/GCWkshp64532.2024.11100788. -->


<!-- - [Age-of-Information Analysis for Blockchain-Based Mobile Edge Computing](https://ieeexplore.ieee.org/abstract/document/11122470), Yuwei Le, Rui Jiang, Yiheng Jiang, Xintong Ling, Jiaheng Wang, Derrick Wing Kwan Ng, **TCOM** -->

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TCOM</div><img src='images/paperimg/TCOM.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Age-of-Information Analysis for Blockchain-Based Mobile Edge Computing](https://ieeexplore.ieee.org/abstract/document/11122470)

Yuwei Le, Rui Jiang, **Yiheng Jiang**, Xintong Ling, Jiaheng Wang, Derrick Wing Kwan Ng

**Cite**
- Y. Le, R. Jiang, Y. Jiang, et al. "[Age-of-Information Analysis for Blockchain-Based Mobile Edge Computing](https://ieeexplore.ieee.org/abstract/document/11122470)," in IEEE Transactions on Communications, doi: 10.1109/TCOMM.2025.3597823. 


</div>
</div>

<!-- - Y. Le, R. Jiang, Y. Jiang, et al. "[Age-of-Information Analysis for Blockchain-Based Mobile Edge Computing](https://ieeexplore.ieee.org/abstract/document/11122470)," in IEEE Transactions on Communications, doi: 10.1109/TCOMM.2025.3597823. -->

# 📝 Patents

- *2023.2.28* - 王家恒，**江毅恒**，乐煜炜，区块链的共识节点的竞选方法及装置和电子设备，申请公布号CN202211430967
- *2023.9.22* - 王家恒，**江毅恒**，乐煜炜，一种区块链共识方法及装置，专利申请号：202311221309.9
- *2024.10.11* - 王家恒、邓小雪、**江毅恒**、乐煜炜，一种无线网络实体的信任评估方法，**已授权，授权号：CN118764871B**
- *2024.07.19* - 	王家恒、**江毅恒**、江锐、乐煜炜，一种区块链事务并行化执行方法、装置和电子设备, **已授权，授权号：CN117648159B**
- *2024.11.22* - 王家恒、江锐、**江毅恒**、乐煜炜，一种跨域信任管理平台，**已授权，授权号：CN117675217B** 

# 🎖 Honors and Awards
- *2023.11* - "中国光谷.华为杯"第二十届中国研究生数学建模竞赛，三等奖，国家级.
- *2023.01* - "中国光谷.华为杯"第十九届中国研究生数学建模竞赛，二等奖，国家级.
- *2022.11* - WCSP2022 Best Paper Award
- *2022.05* - AntChain Certified Associate, Hash:vc:mychain:fc02faed284c4be997b75a93c78dd61e396aa7197cf60d32113bf2ba9f1ea38e, Certificate ID: ACCA0121ZL612300795



# 📖 Educations
- *2022.09 - Now*, Master of Engineering in Information and Communication Engineering, Southeast University, Nanjing, China.
- *2018.09 - 2022.06*, Bachelor of Engineering in Information Engineering, Experimental Class, Chen-xiong Wu Honors College, Southeast University, Nanjing, China.

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)

# 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->
