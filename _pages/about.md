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
    <div class="proj-title">OpenSMX (guomi-gpu) <span class="proj-ver">v13.1</span></div>
    <div class="proj-actions">
      <a class="proj-btn proj-btn-primary" href="/guomi-gpu/">🚀 Live Interactive Dashboard</a>
      <a class="proj-btn" href="/guomi-gpu/#sec-baseline">⚡ vs SOTA Baselines</a>
      <a class="proj-btn" href="https://github.com/lcy1317/guomi-gpu" target="_blank" rel="noopener">💻 GitHub Repo</a>
      <a class="proj-btn" href="/guomi-gpu/#sec-ascend">🔥 Ascend 910B2 (CANN Branch)</a>
      <a class="proj-btn" href="/guomi-gpu/#sec-maca">⚡ MetaX C550 (MACA Branch)</a>
      <a class="proj-btn" href="/guomi-gpu/guomi_v12_gpu_matrix.csv" target="_blank">📊 360-Row CUDA CSV</a>
    </div>
  </div>

  <p style="margin:0.4em 0 0.6em 0;font-size:0.92em;color:#334155;">
    Modular C++17 / C99 / GPU batch cryptography library for ShangMi algorithms (<strong>SM2 / SM3 / SM4 / SM9</strong>, <code>sm_80..sm_120</code> on <code>main</code>, plus dedicated <code>CANN</code> &amp; <code>MACA</code> branches), featuring independently buildable CMake components, standard <code>find_package</code> / <code>pkg-config</code> packaging, a stable C99 ABI (<code>54</code> exported symbols), multi-stream reusable <code>GpuWorkspace</code> pools (<strong>1.49×–8.45×</strong> paired speedup on CUDA; <strong>1.46×–7.61×</strong> on MetaX C550), per-machine calibrated CPU/GPU routing, <code>37</code> compliance checks + <code>20/20</code> GmSSL 3.x interop, and a unified <strong>14-Accelerator (12 NVIDIA GPUs + Ascend 910B2 + MetaX C550 · 414 rows)</strong> <code>v13.1</code> matrix including an identical <strong>RTX 3080 (68 SMs)</strong> directly compared against GAPS Table 4.
  </p>

  <div class="proj-notice">
    <strong>License &amp; Citation:</strong> Released under the standard <strong>MIT License</strong> (<code>LICENSE</code> / <code>LICENSE.txt</code>). Academic citation is appreciated when referencing benchmark results (<code>OpenSMX</code> / <code>guomi-gpu</code>, release <code>v13.1</code>).
  </div>

  <a class="proj-preview" href="/guomi-gpu/" title="Click to open the interactive v13.1 12-GPU dashboard">
    <img src="images/guomi_gpu_v13_preview.png" alt="OpenSMX (guomi-gpu) v13.1 12-GPU Interactive Dashboard Preview" />
  </a>

  <div class="proj-kpis">
    <div class="proj-kpi"><span class="proj-kpi-k">Same-GPU 3080 vs GAPS T4</span><span class="proj-kpi-v">5.93× – 31.87×</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">RTX 5060 Ti v13.1 Roofline</span><span class="proj-kpi-v">95.32% (24-op Mean)</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">14-Accel v13.1 Matrix</span><span class="proj-kpi-v">414 / 414 Verified</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">Ascend 910B2 (CANN Branch)</span><span class="proj-kpi-v">95.49% Roofline · 24/24</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">MetaX C550 (MACA Branch)</span><span class="proj-kpi-v">95.02% Roofline · 30/30</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">Peak SM9 Pairing (5090)</span><span class="proj-kpi-v">5.74M op/s</span></div>
  </div>

  <details open style="margin-top:0.6em;">
    <summary style="cursor:pointer;font-size:0.86em;font-weight:700;color:#0f172a;">v13.1 14-Accelerator Benchmark Highlights — 12 NVIDIA + Ascend 910B2 + MetaX C550 (Click to toggle · <a href="/guomi-gpu/">Open Full 30-Op Interactive Charts →</a>)</summary>
    <div class="proj-tbl-wrap">
      <table class="proj-tbl">
        <thead>
          <tr>
            <th>Accelerator</th>
            <th>Env / Branch</th>
            <th>Arch / Cores</th>
            <th class="num">SM3 Multi (64B Ratio / UB)</th>
            <th class="num">SM4-CTR Best (Same GPU / UB)</th>
            <th class="num">SM2 Sign (Same GPU / UB)</th>
            <th class="num">SM2 Verify</th>
            <th class="num">SM9 Pairing</th>
          </tr>
        </thead>
        <tbody>
          <tr><td><strong>RTX 3080</strong></td><td>Vast.ai (320W)</td><td>sm_86 · 68 SM</td><td class="num">3,186.5 Gbps (10.91×)</td><td class="num">1,765.9 Gbps (1.47×)</td><td class="num">294.9M (35.9×)</td><td class="num">11.52M (3.74×)</td><td class="num"><strong>0.94M (5.93× same-GPU)</strong></td></tr>
          <tr><td><strong>RTX 4060 Ti</strong></td><td>Bare-Metal</td><td>sm_89 · 34 SM</td><td class="num">2,062.8 Gbps (4.94×)</td><td class="num">1,007.6 Gbps (1.18×)</td><td class="num">169.0M (33.2×)</td><td class="num">8.47M (4.72×)</td><td class="num">1.09M</td></tr>
          <tr><td><strong>RTX 4070 SUPER</strong></td><td>Bare-Metal</td><td>sm_89 · 56 SM</td><td class="num">3,220.2 Gbps (5.78×)</td><td class="num">1,741.0 Gbps (1.19×)</td><td class="num">274.3M (27.1×)</td><td class="num">14.34M (4.27×)</td><td class="num">1.84M</td></tr>
          <tr><td><strong>RTX 4080 SUPER</strong></td><td>Vast.ai (320W)</td><td>sm_89 · 80 SM</td><td class="num">4,823.2 Gbps (6.40×)</td><td class="num">2,527.8 Gbps (1.27×)</td><td class="num">359.5M (25.9×)</td><td class="num">20.65M (4.52×)</td><td class="num">2.61M</td></tr>
          <tr><td><strong>RTX 4090</strong></td><td>Bare-Metal</td><td>sm_89 · 128 SM</td><td class="num">6,897.8 Gbps (10.99×)</td><td class="num">3,701.4 Gbps (1.20×)</td><td class="num">531.9M (31.8×)</td><td class="num">29.95M (4.47×)</td><td class="num">3.92M</td></tr>
          <tr><td><strong>RTX 5060</strong></td><td>Bare-Metal</td><td>sm_120 · 30 SM</td><td class="num">2,155.4 Gbps (6.22×)</td><td class="num">1,237.1 Gbps (1.61×)</td><td class="num">223.4M (39.8×)</td><td class="num">9.07M (4.34×)</td><td class="num">1.18M</td></tr>
          <tr><td><strong>RTX 5060 Ti</strong></td><td>Bare-Metal</td><td>sm_120 · 36 SM</td><td class="num">2,837.7 Gbps (6.06×)</td><td class="num">1,495.0 Gbps (1.60×)</td><td class="num">264.9M (35.7×)</td><td class="num">11.28M (4.46×)</td><td class="num">1.47M</td></tr>
          <tr><td><strong>RTX 5070</strong></td><td>Vast.ai (180W)</td><td>sm_120 · 48 SM</td><td class="num">3,451.7 Gbps (4.99×)</td><td class="num">1,950.4 Gbps (1.55×)</td><td class="num">335.6M (35.9×)</td><td class="num">14.07M (4.12×)</td><td class="num">1.85M</td></tr>
          <tr><td><strong>RTX 5070 Ti</strong></td><td>Bare-Metal</td><td>sm_120 · 70 SM</td><td class="num">5,150.9 Gbps (7.97×)</td><td class="num">2,825.9 Gbps (1.62×)</td><td class="num">481.7M (38.5×)</td><td class="num">20.61M (4.62×)</td><td class="num">2.71M</td></tr>
          <tr><td><strong>RTX 5080</strong></td><td>Bare-Metal</td><td>sm_120 · 84 SM</td><td class="num">5,692.1 Gbps (7.38×)</td><td class="num">3,205.9 Gbps (1.55×)</td><td class="num">519.1M (36.7×)</td><td class="num">23.23M (4.77×)</td><td class="num">3.03M</td></tr>
          <tr><td><strong>RTX 5090</strong></td><td>Vast.ai (500W)</td><td>sm_120 · 170 SM</td><td class="num">10,596.3 Gbps (9.73×)</td><td class="num">5,890.8 Gbps (1.39×)</td><td class="num">868.5M (36.4×)</td><td class="num">42.57M (4.83×)</td><td class="num"><strong>5.74M</strong></td></tr>
          <tr><td><strong>B200</strong></td><td>Vast.ai (1000W)</td><td>sm_100 · 148 SM</td><td class="num">8,251.9 Gbps (1.96×)</td><td class="num">4,531.6 Gbps (1.77×)</td><td class="num">752.9M (28.2×)</td><td class="num">24.02M (2.99×)</td><td class="num">3.45M</td></tr>
          <tr style="background:#fff1f2;"><td><strong style="color:#be123c;">Ascend 910B2</strong></td><td><a href="https://github.com/lcy1317/guomi-gpu/tree/CANN" target="_blank" rel="noopener" style="color:#be123c;font-weight:700;">CANN Branch</a></td><td>dav-2201 · 48 AIV</td><td class="num">282.3 Gbps (97.1% UB)</td><td class="num">189.1 Gbps (97.5% UB)</td><td class="num">9.39M (90.4% UB)</td><td class="num">559.3K (96.3% UB)</td><td class="num"><strong>85.0K (97.0% UB)</strong></td></tr>
          <tr style="background:#f5f3ff;"><td><strong style="color:#6d28d9;">MetaX C550</strong></td><td><a href="https://github.com/lcy1317/guomi-gpu/tree/MACA" target="_blank" rel="noopener" style="color:#6d28d9;font-weight:700;">MACA Branch</a></td><td>xcore1002 · 104 AP</td><td class="num">2,659.0 Gbps (95.4% UB)</td><td class="num">2,125.6 Gbps (95.5% UB)</td><td class="num">203.2M (90.3% UB)</td><td class="num">8.57M (95.2% UB)</td><td class="num"><strong>1.38M (98.7% UB)</strong></td></tr>
        </tbody>
      </table>
    </div>
    <p style="margin:0.45em 0 0 0;font-size:0.76em;color:#64748b;">
      * Strict matched-scope ratios on NVIDIA GPUs: SM3 ratio compares raw 64B vs firefrogliu 64B (Multi-Block shown as absolute Gbps); SM4 compares CTR vs caixianzhang CTR; GAPS Table 4 Pairing baseline (158,991.15 op/s, RTX 3080 68 SMs, <em>Cybersecurity</em> 2024) ratio is shown strictly on RTX 3080. Huawei Ascend 910B2 (<code>CANN</code> branch, 48 AIV @ 1.80 GHz; 24-op mean <code>95.49%</code>) and MetaX C550 (<code>MACA</code> branch, 104 AP @ 1.60 GHz; 24-op mean <code>95.02%</code>, 30/30 ops verified) report first-principles silicon <code>% UB</code> without fabricating CUDA-baseline ratios.
    </p>
  </details>

  <details open style="margin-top:0.65em;">
    <summary style="cursor:pointer;font-size:0.86em;font-weight:700;color:#9f1239;">Huawei Ascend 910B2 NPU (Dedicated <a href="https://github.com/lcy1317/guomi-gpu/tree/CANN" target="_blank" rel="noopener"><code>CANN</code> Branch</a> · CANN 9.0.0 · 95.49% Empirical Hardware UB · <a href="/guomi-gpu/#sec-ascend">Full 24-Op Breakdown →</a>)</summary>
    <p style="margin:0.35em 0 0.45em 0;font-size:0.80em;color:#475569;">
      Maintained on the isolated <code>CANN</code> branch (default <code>main</code> remains zero-CANN CUDA/CPU). Calibrated strictly from standalone Ascend 910B2 (<code>dav-2201</code>, 48 AIV @ 1.80 GHz, 192 MiB L2, 64 GiB HBM2e) silicon ceilings (48 AIV vector cores only; 24 AIC matrix cores unused): <strong>24/24 operators ≤97.75% UB</strong>, <strong>95.49%</strong> composite utilization (SM4 <code>96.70%</code>, SM3 <code>96.77%</code>, SM2 <code>93.13%</code>, SM9 <code>95.71%</code>), <strong>6/6 CTest</strong> &amp; <strong>33/33</strong> compliance PASS.
    </p>
    <div class="proj-tbl-wrap">
      <table class="proj-tbl">
        <thead>
          <tr>
            <th>Accelerator / Branch</th>
            <th>Arch / Cores</th>
            <th class="num">SM3 Multi / 1K</th>
            <th class="num">SM4-CTR / ECB</th>
            <th class="num">SM2 Sign / Verify</th>
            <th class="num">SM9 Pairing / G1 / G2 Fix</th>
            <th class="num">24-Op Hardware UB</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>Ascend 910B2</strong> (<code>CANN</code>)</td>
            <td>dav-2201 · 48 AIV</td>
            <td class="num">282.3 / 253.3 Gbps</td>
            <td class="num">189.1 / 185.4 Gbps</td>
            <td class="num">9.39M / 559.3K op/s</td>
            <td class="num">85.0K / 7.32M / 2.39M</td>
            <td class="num"><strong>95.49%</strong> (up to 3.33×)</td>
          </tr>
        </tbody>
      </table>
    </div>
  </details>

  <details open style="margin-top:0.65em;">
    <summary style="cursor:pointer;font-size:0.86em;font-weight:700;color:#6d28d9;">MetaX C550 GPU (Dedicated <a href="https://github.com/lcy1317/guomi-gpu/tree/MACA" target="_blank" rel="noopener"><code>MACA</code> Branch</a> · MACA 3.10.2 · 95.02% First-Principles Silicon UB · <a href="/guomi-gpu/#sec-maca">Full 30-Op Breakdown →</a>)</summary>
    <p style="margin:0.35em 0 0.45em 0;font-size:0.80em;color:#475569;">
      Maintained on the isolated <code>MACA</code> branch (default <code>main</code> remains zero-MACA CUDA/CPU). Calibrated strictly from standalone MetaX C550 (<code>xcore1002</code>, 104 APs @ 1.60 GHz, wave64, 8.0 MiB L2, 64 GiB HBM2e) silicon microbenchmarks: <strong>24/24 canonical operators ≤98.66% UB</strong>, <strong>95.02%</strong> composite utilization (SM4 <code>95.48%</code>, SM3 <code>95.47%</code>, SM2 <code>92.55%</code>, SM9 Core <code>95.12%</code>, SM9 Schemes <code>95.83%</code>), <strong>30/30</strong> verified 10-run Tier-1/2 + <strong>30/30</strong> Tier-3 E2E, <code>GpuWorkspace</code> <strong>1.46×–7.61×</strong>, <strong>6/6 CTest</strong>, <strong>37/37</strong> compliance (0 SKIP), and 15s 4-stream soak PASS.
    </p>
    <div class="proj-tbl-wrap">
      <table class="proj-tbl">
        <thead>
          <tr>
            <th>Accelerator / Branch</th>
            <th>Arch / Cores</th>
            <th class="num">SM3 Multi / 1K</th>
            <th class="num">SM4-CTR / ECB</th>
            <th class="num">SM2 Sign / Verify</th>
            <th class="num">SM9 Pairing / G1 / G2 Fix</th>
            <th class="num">24-Op Hardware UB</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>MetaX C550</strong> (<code>MACA</code>)</td>
            <td>xcore1002 · 104 AP</td>
            <td class="num">2,659.0 / 2,378.9 Gbps</td>
            <td class="num">2,125.6 / 2,124.7 Gbps</td>
            <td class="num">203.2M / 8.57M op/s</td>
            <td class="num">1.38M / 200.7M / 76.53M</td>
            <td class="num"><strong>95.02%</strong> (GT Exp 1.82×, Pairing 1.19×)</td>
          </tr>
        </tbody>
      </table>
    </div>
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
