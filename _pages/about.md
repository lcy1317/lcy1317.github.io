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
    <div class="proj-title">OpenSMX (guomi-gpu) <span class="proj-ver">v15.0</span></div>
    <div class="proj-actions">
      <a class="proj-btn proj-btn-primary" href="/guomi-gpu/">🚀 Live Interactive Dashboard</a>
      <a class="proj-btn" href="/guomi-gpu/#sec-baseline">⚡ vs SOTA Baselines</a>
      <a class="proj-btn" href="https://github.com/lcy1317/guomi-gpu" target="_blank" rel="noopener">💻 GitHub Repo</a>
      <a class="proj-btn" href="/guomi-gpu/#sec-ascend">🔥 Ascend 910B2 (CANN Branch)</a>
      <a class="proj-btn" href="/guomi-gpu/#sec-maca">⚡ MetaX C550 (MACA Branch)</a>
      <a class="proj-btn" href="/guomi-gpu/guomi_v12_gpu_matrix.csv" target="_blank">📊 408-Row CUDA CSV</a>
    </div>
  </div>

  <p style="margin:0.4em 0 0.6em 0;font-size:0.92em;color:#334155;">
    Modular C++17 / C99 / GPU batch cryptography library for ISO/IEC &amp; GB/T ShangMi standards (<strong>SM2 / SM3 + SM3-HMAC / SM4 + SM4-GCM AEAD / SM9</strong>, aligned with <strong>GB/T 33560-2026</strong> &amp; <strong>GB/T 36624 / RFC 8998</strong>; <code>sm_80..sm_120</code> on <code>main</code>, plus dedicated <code>CANN</code> &amp; <code>MACA</code> branches), featuring independently buildable CMake components, standard <code>find_package(OpenSMX 15.0)</code> / <code>pkg-config</code> packaging, a stable C99 ABI (<code>69</code> exported symbols, <code>SOVERSION 1</code>), multi-stream reusable <code>GpuWorkspace</code> pools (<strong>1.14×–3.10×</strong> 4-stream speedup on CUDA with <strong>2.44×</strong> faster <code>sm4_gcm_1m</code> vs v13.2; <strong>1.33×–5.53×</strong> on MetaX C550; <strong>1.03×–1.70×</strong> on Ascend 910B2), <code>v15.0</code> upgrades (folded Bernstein-Yang <code>mod_inv_divsteps</code> lifting Tier-1 <strong>G1 fixed PM +0.85% to 207.99M</strong> &amp; <strong>IBS KeyGen +0.85% to 184.94M</strong> so <strong>24-op canonical UB hits 96.00%</strong> and <strong>29-op composite reaches 95.97%</strong> under unchanged strict ceilings; pure-GPU Tier-3 4-role <code>k_sm2_sign_messages</code> + 2 MiB context scratch + 8-warp <code>k_miller_small&lt;true&gt;</code> + 96-reg <code>k_small_sq40</code> + 2-lane <code>subgroup_dbl</code> propelling <strong>SM2 Sign 19.68M [1.27×] / Verify 17.80M [1.18×]</strong> &amp; <strong>SM9 Decap 506K [1.17×, N=1 2.03 ms] / Verify 494K [1.10×] / SKeyGen 346K [1.06×]</strong>; opt-out <code>GUOMI_ENABLE_HOST_ASSIST</code> AVX2/GFNI/VPCLMULQDQ split for large pageable Tier-3 SM3/SM4 reaching <strong>SM3-HMAC 208.0 Gbps</strong>, <strong>SM4-ECB 199.4 / CTR 162.5 / GCM 137.2 Gbps</strong> on 265K 20T with pure-CUDA <code>OFF</code> controls disclosed), <code>41</code> compliance checks + <code>24/24</code> GmSSL 3.x &amp; OpenSSL 3.x interop, and a unified <strong>14-Accelerator (RTX 5060 Ti <code>v15.0</code> + 11 NVIDIA / Ascend 910B2 / MetaX C550 <code>v13.2</code> · 470 verified rows across 34 ops)</strong> matrix including an identical <strong>RTX 3080 (68 SMs)</strong> directly compared against GAPS Table 4.
  </p>

  <div class="proj-notice">
    <strong>License &amp; Citation:</strong> Released under the standard <strong>MIT License</strong> (<code>LICENSE</code> / <code>LICENSE.txt</code>). Academic citation is appreciated when referencing benchmark results (<code>OpenSMX</code> / <code>guomi-gpu</code>, release <code>v15.0.0</code>).
  </div>

  <a class="proj-preview" href="/guomi-gpu/" title="Click to open the interactive v15.0 14-accelerator dashboard">
    <img src="images/guomi_gpu_v13_preview.png" alt="OpenSMX (guomi-gpu) v15.0 14-Accelerator Interactive Dashboard Preview" />
  </a>

  <div class="proj-kpis">
    <div class="proj-kpi"><span class="proj-kpi-k">Same-GPU 3080 vs GAPS T4</span><span class="proj-kpi-v">5.65× – 31.36×</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">RTX 5060 Ti v15.0 Strict UB</span><span class="proj-kpi-v">95.97% (24-op 96.00%)</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">14-Accel Matrix</span><span class="proj-kpi-v">470 / 470 Verified</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">Ascend 910B2 (CANN Branch)</span><span class="proj-kpi-v">95.60% (26-op) · 28/28</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">MetaX C550 (MACA Branch)</span><span class="proj-kpi-v">GCM 97.26% UB · 34/34</span></div>
    <div class="proj-kpi"><span class="proj-kpi-k">Peak SM9 Pairing (5090)</span><span class="proj-kpi-v">6.15M op/s</span></div>
  </div>

  <details open style="margin-top:0.6em;">
    <summary style="cursor:pointer;font-size:0.86em;font-weight:700;color:#0f172a;">14-Accelerator Benchmark Highlights — RTX 5060 Ti v15.0 + 11 NVIDIA / Ascend 910B2 / MetaX C550 v13.2 (Click to toggle · <a href="/guomi-gpu/">Open Full 34-Op Interactive Charts →</a>)</summary>
    <div class="proj-tbl-wrap">
      <table class="proj-tbl">
        <thead>
          <tr>
            <th>Accelerator</th>
            <th>Env / Branch</th>
            <th>Arch / Cores</th>
            <th class="num">SM3 Multi (64B Ratio / UB)</th>
            <th class="num">SM3-HMAC (Shared / Multi)</th>
            <th class="num">SM4-GCM (Single / Batch)</th>
            <th class="num">SM2 Sign / Verify</th>
            <th class="num">SM9 Pairing</th>
          </tr>
        </thead>
        <tbody>
          <tr><td><strong>RTX 3080</strong></td><td>Vast.ai (320W)</td><td>sm_86 · 68 SM</td><td class="num">3,056.2 Gbps (10.77×)</td><td class="num">2,705.8 / 2,471.9 Gbps</td><td class="num">1,435.2 / 638.6 Gbps</td><td class="num">289.1M / 11.29M</td><td class="num"><strong>0.90M (5.65× same-GPU)</strong></td></tr>
          <tr><td><strong>RTX 4060 Ti</strong></td><td>Bare-Metal</td><td>sm_89 · 34 SM</td><td class="num">1,321.9 Gbps (5.66×)</td><td class="num">1,184.1 / 1,125.4 Gbps</td><td class="num">693.0 / 509.3 Gbps</td><td class="num">134.1M / 7.14M</td><td class="num">0.93M</td></tr>
          <tr><td><strong>RTX 4070 SUPER</strong></td><td>Bare-Metal</td><td>sm_89 · 56 SM</td><td class="num">3,527.1 Gbps (5.81×)</td><td class="num">3,232.2 / 2,966.7 Gbps</td><td class="num">1,599.6 / 752.0 Gbps</td><td class="num">273.8M / 14.36M</td><td class="num">1.84M</td></tr>
          <tr><td><strong>RTX 4080 SUPER</strong></td><td>Vast.ai (320W)</td><td>sm_89 · 80 SM</td><td class="num">4,800.0 Gbps (6.58×)</td><td class="num">4,417.3 / 4,148.2 Gbps</td><td class="num">2,331.0 / 1,013.4 Gbps</td><td class="num">367.2M / 19.63M</td><td class="num">2.47M</td></tr>
          <tr><td><strong>RTX 4090</strong></td><td>Bare-Metal</td><td>sm_89 · 128 SM</td><td class="num">6,900.3 Gbps (10.23×)</td><td class="num">6,010.2 / 5,712.3 Gbps</td><td class="num">3,300.2 / 1,466.4 Gbps</td><td class="num">531.9M / 29.99M</td><td class="num">3.90M</td></tr>
          <tr><td><strong>RTX 5060</strong></td><td>Bare-Metal</td><td>sm_120 · 30 SM</td><td class="num">2,245.7 Gbps (6.37×)</td><td class="num">1,781.8 / 1,640.4 Gbps</td><td class="num">996.2 / 535.5 Gbps</td><td class="num">224.9M / 9.08M</td><td class="num">1.18M</td></tr>
          <tr><td><strong>RTX 5060 Ti</strong> <em>(v15.0)</em></td><td>Bare-Metal</td><td>sm_120 · 36 SM</td><td class="num">2,870.1 Gbps (6.04×)</td><td class="num"><strong>2,435.8</strong> / 2,169.3 Gbps</td><td class="num"><strong>1,303.1 / 780.0 Gbps</strong></td><td class="num"><strong>279.5M</strong> / 11.32M</td><td class="num"><strong>1.53M</strong></td></tr>
          <tr><td><strong>RTX 5070</strong></td><td>Vast.ai (180W)</td><td>sm_120 · 48 SM</td><td class="num">3,546.1 Gbps (5.10×)</td><td class="num">2,951.6 / 2,710.8 Gbps</td><td class="num">1,559.7 / 797.5 Gbps</td><td class="num">341.8M / 14.32M</td><td class="num">1.86M</td></tr>
          <tr><td><strong>RTX 5070 Ti</strong></td><td>Bare-Metal</td><td>sm_120 · 70 SM</td><td class="num">5,167.1 Gbps (7.92×)</td><td class="num">4,179.0 / 3,875.8 Gbps</td><td class="num">2,200.9 / 1,110.8 Gbps</td><td class="num">479.0M / 20.58M</td><td class="num">2.69M</td></tr>
          <tr><td><strong>RTX 5080</strong></td><td>Bare-Metal</td><td>sm_120 · 84 SM</td><td class="num">5,663.7 Gbps (7.35×)</td><td class="num">4,640.4 / 4,329.6 Gbps</td><td class="num">2,524.3 / 1,119.2 Gbps</td><td class="num">516.4M / 23.13M</td><td class="num">2.99M</td></tr>
          <tr><td><strong>RTX 5090</strong></td><td>Vast.ai (520W)</td><td>sm_120 · 170 SM</td><td class="num"><strong>11,235.4 Gbps</strong> (9.64×)</td><td class="num"><strong>8,945.0 / 8,373.4 Gbps</strong></td><td class="num"><strong>4,888.3 / 2,078.1 Gbps</strong></td><td class="num"><strong>934.9M / 45.97M</strong></td><td class="num"><strong>6.15M</strong></td></tr>
          <tr><td><strong>B200</strong></td><td>Vast.ai (1000W)</td><td>sm_100 · 148 SM</td><td class="num">8,255.6 Gbps (1.95×)</td><td class="num">6,847.5 / 6,084.5 Gbps</td><td class="num">2,724.9 / 1,431.7 Gbps</td><td class="num">753.2M / 24.05M</td><td class="num">3.45M</td></tr>
          <tr style="background:#fff1f2;"><td><strong style="color:#be123c;">Ascend 910B2</strong></td><td><a href="https://github.com/lcy1317/guomi-gpu/tree/CANN" target="_blank" rel="noopener" style="color:#be123c;font-weight:700;">CANN Branch</a></td><td>dav-2201 · 48 AIV</td><td class="num">282.0 Gbps (97.0% UB)</td><td class="num">240.3 / 216.0 Gbps (97.6% / 97.0%)</td><td class="num">125.5 / 32.4 Gbps (2.48× DMA)</td><td class="num">9.39M / 559.0K</td><td class="num"><strong>85.0K (96.9% UB)</strong></td></tr>
          <tr style="background:#f5f3ff;"><td><strong style="color:#6d28d9;">MetaX C550</strong></td><td><a href="https://github.com/lcy1317/guomi-gpu/tree/MACA" target="_blank" rel="noopener" style="color:#6d28d9;font-weight:700;">MACA Branch</a></td><td>xcore1002 · 104 AP</td><td class="num">2,648.3 Gbps (95.1% UB)</td><td class="num">2,148.5 / 1,943.3 Gbps</td><td class="num"><strong>1,054.3 / 397.8 Gbps (96.6% / 97.9%)</strong></td><td class="num">202.7M / 8.55M</td><td class="num"><strong>1.38M (98.6% UB)</strong></td></tr>
        </tbody>
      </table>
    </div>
    <p style="margin:0.45em 0 0 0;font-size:0.76em;color:#64748b;">
      * Strict matched-scope ratios on NVIDIA GPUs: SM3 ratio compares raw 64B vs firefrogliu 64B (Multi-Block, SM3-HMAC, and SM4-GCM shown as verified absolute Gbps without fabricating cross-mode ratios); GAPS Table 4 Pairing baseline (158,991.15 op/s, RTX 3080 68 SMs, <em>Cybersecurity</em> 2024) ratio is shown strictly on RTX 3080. Huawei Ascend 910B2 (<code>CANN</code> branch, 48 AIV @ 1.80 GHz; 26-op measured-UB mean <code>95.60%</code>, 28/28 ops verified) and MetaX C550 (<code>MACA</code> branch, 104 AP @ 1.60 GHz; 26-op mean <code>94.89%</code>, SM4-GCM mean <code>97.26%</code>, 34/34 ops verified) report first-principles silicon <code>% UB</code> without fabricating CUDA-baseline ratios.
    </p>
  </details>

  <details open style="margin-top:0.65em;">
    <summary style="cursor:pointer;font-size:0.86em;font-weight:700;color:#9f1239;">Huawei Ascend 910B2 NPU (Dedicated <a href="https://github.com/lcy1317/guomi-gpu/tree/CANN" target="_blank" rel="noopener"><code>CANN</code> Branch</a> · CANN 9.0.0 · v13.2 · 95.60% 48-AIV UB · <a href="/guomi-gpu/#sec-ascend">Full 28-Op Breakdown →</a>)</summary>
    <p style="margin:0.35em 0 0.45em 0;font-size:0.80em;color:#475569;">
      Maintained on the isolated <code>CANN</code> branch (default <code>main</code> remains zero-CANN CUDA/CPU). Calibrated strictly from standalone Ascend 910B2 (<code>dav-2201</code>, 48 AIV @ 1.80 GHz, 192 MiB L2, 64 GiB HBM2e) silicon ceilings (48 AIV vector cores only; 24 AIC matrix cores unused): <strong>26/26 measured-UB operators ≤97.81% UB</strong>, <strong>95.60%</strong> composite utilization (SM3+HMAC <code>96.77%</code>, SM4 CTR/ECB <code>96.62%</code>, SM2 <code>93.12%</code>, SM9 <code>95.74%</code>), plus <strong>SM4-GCM Single 125.45 Gbps / Batch 32.41 Gbps (2.48× 2D strided DMA)</strong>, <strong>39/39</strong> Tier-3 E2E, <code>GpuWorkspace</code> SM4-GCM <strong>1.70× / 1.61×</strong>, and <strong>6/6 CTest</strong> PASS.
    </p>
    <div class="proj-tbl-wrap">
      <table class="proj-tbl">
        <thead>
          <tr>
            <th>Accelerator / Branch</th>
            <th>Arch / Cores</th>
            <th class="num">SM3 Multi / HMAC</th>
            <th class="num">SM4-CTR / GCM</th>
            <th class="num">SM2 Sign / Verify</th>
            <th class="num">SM9 Pairing / G1 / G2 Fix</th>
            <th class="num">26-Op Hardware UB</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>Ascend 910B2</strong> (<code>CANN</code>)</td>
            <td>dav-2201 · 48 AIV</td>
            <td class="num">282.0 / 240.3 · 216.0 Gbps</td>
            <td class="num">188.9 / 125.5 · 32.4 Gbps</td>
            <td class="num">9.39M / 559.0K op/s</td>
            <td class="num">85.0K / 7.32M / 2.39M</td>
            <td class="num"><strong>95.60%</strong> (HMAC 97.6% / 97.0%)</td>
          </tr>
        </tbody>
      </table>
    </div>
  </details>

  <details open style="margin-top:0.65em;">
    <summary style="cursor:pointer;font-size:0.86em;font-weight:700;color:#6d28d9;">MetaX C550 GPU (Dedicated <a href="https://github.com/lcy1317/guomi-gpu/tree/MACA" target="_blank" rel="noopener"><code>MACA</code> Branch</a> · MACA 3.10.2 · v13.2 · 94.89% 26-Op / 97.26% GCM UB · <a href="/guomi-gpu/#sec-maca">Full 34-Op Breakdown →</a>)</summary>
    <p style="margin:0.35em 0 0.45em 0;font-size:0.80em;color:#475569;">
      Maintained on the isolated <code>MACA</code> branch (default <code>main</code> remains zero-MACA CUDA/CPU). Calibrated strictly from standalone MetaX C550 (<code>xcore1002</code>, 104 APs @ 1.60 GHz, wave64, 8.0 MiB L2, 64 GiB HBM2e) silicon microbenchmarks: <strong>26/26 measured-UB operators ≤98.58% UB</strong>, <strong>94.89%</strong> composite utilization (<strong>SM4-GCM AEAD 97.26%</strong> [OptD <code>96.63%</code>, Shoup4 <code>97.88%</code> / 3.04×], SM4 CTR/ECB <code>94.79%</code>, SM3 T1 <code>93.93%</code>, SM2 <code>92.32%</code>, SM9 Core <code>94.98%</code>, SM9 Schemes <code>95.67%</code>), <strong>34/34</strong> verified 10-run Tier-1/2 + <strong>39/39</strong> Tier-3 E2E, <code>GpuWorkspace</code> <strong>1.33×–5.53×</strong> (SM4-GCM <strong>1.41× / 1.93×</strong>), <strong>6/6 CTest</strong>, and <strong>41/41</strong> compliance (0 SKIP) PASS.
    </p>
    <div class="proj-tbl-wrap">
      <table class="proj-tbl">
        <thead>
          <tr>
            <th>Accelerator / Branch</th>
            <th>Arch / Cores</th>
            <th class="num">SM3 Multi / HMAC</th>
            <th class="num">SM4-CTR / GCM</th>
            <th class="num">SM2 Sign / Verify</th>
            <th class="num">SM9 Pairing / G1 / G2 Fix</th>
            <th class="num">26-Op Hardware UB</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>MetaX C550</strong> (<code>MACA</code>)</td>
            <td>xcore1002 · 104 AP</td>
            <td class="num">2,648.3 / 2,148.5 · 1,943.3 Gbps</td>
            <td class="num">2,108.4 / 1,054.3 · 397.8 Gbps</td>
            <td class="num">202.7M / 8.55M op/s</td>
            <td class="num">1.38M / 200.3M / 76.40M</td>
            <td class="num"><strong>94.89%</strong> (GCM 96.6% / 97.9%)</td>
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
