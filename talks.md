---
layout: page
title: Invited Talks & Presentations
permalink: /talks/
---

Here is a selected list of my invited talks, community seminars, and recorded presentations.

<div style="display: flex; flex-direction: column; gap: 2.5rem; margin-top: 2rem;">

  <!-- ================= TALK 1: Universal HWP Ansatz (Bilibili) ================= -->
  <div style="display: flex; gap: 1.8rem; background: var(--card-bg); border: 1px solid var(--border-color); padding: 1.5rem; border-radius: 8px; align-items: flex-start; flex-wrap: wrap;">
    <a href="https://www.bilibili.com/video/BV1PWNGeyEt6/?spm_id_from=333.337.search-card.all.click&vd_source=7e350405d839f6d81e2fed75f97d50e6" target="_blank" style="flex: 1; min-width: 220px; max-width: 260px; position: relative; display: block;">
      <img src="/assets/talks/talk1_cover.png" style="width: 100%; border-radius: 6px; border: 1px solid var(--border-color); object-fit: cover;" alt="Talk 1 Cover">
      <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: rgba(11, 114, 133, 0.9); width: 45px; height: 45px; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 1.1rem; font-weight: bold; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);">▶</div>
    </a>
    <div style="flex: 2; min-width: 280px;">
      <span style="font-size: 0.8rem; color: var(--link-color); font-weight: bold; text-transform: uppercase; letter-spacing: 0.05em;">[Invited Community Seminar]</span>
      <h3 style="margin: 0.4rem 0 0.6rem 0; color: var(--heading-color); line-height: 1.3;">Universal Hamming Weight Preserving Variational Quantum Ansatz</h3>
      <p style="margin: 0 0 0.8rem 0; font-size: 0.9rem; opacity: 0.85; font-style: italic;">
        Presented at <strong>MindSpore Quantum Community</strong>.
      </p>
      <p style="font-size: 0.88rem; line-height: 1.6; text-align: justify; opacity: 0.75; margin-bottom: 1rem;">
        <strong>Abstract:</strong> Hamming Weight Preserving (HWP) quantum circuits are vital for particle number conservation and early-stage fault-tolerant error tracking. Via Lie algebra dimensionality analysis, we provide the necessary and sufficient conditions for two-qubit universal HWP operators under fully-connected and adjacent topologies. We verify that only a fraction of universal operators can precisely approximate arbitrary unitaries within sub-spaces. Applied to electronic structures and Fermi-Hubbard models under over-parameterization, our ansatz solves ground-state energies with errors under $10^{-10}\text{ Ha}$ without structural modifications, offering a theoretically rigorous quantum circuit realization for Full Configuration Interaction (FCI).
      </p>
      <a href="https://www.bilibili.com/video/BV1PWNGeyEt6/?spm_id_from=333.337.search-card.all.click&vd_source=7e350405d839f6d81e2fed75f97d50e6" target="_blank" style="display: inline-block; font-size: 0.85rem; color: var(--link-color); border: 1px solid var(--link-color); padding: 0.25rem 0.75rem; border-radius: 4px; text-decoration: none; font-weight: 500;">📺 Watch on Bilibili</a>
      <a href="https://arxiv.org/pdf/2412.04825" target="_blank" style="display: inline-block; font-size: 0.85rem; color: var(--body-color); background: var(--card-bg); border: 1px solid var(--border-color); padding: 0.25rem 0.75rem; border-radius: 4px; text-decoration: none; margin-left: 0.5rem;">📄 Related Paper</a>
    </div>
  </div>

  <!-- ================= TALK 2: AI and Quantum for Electronic Structures (SJTU) ================= -->
  <div style="display: flex; gap: 1.8rem; background: var(--card-bg); border: 1px solid var(--border-color); padding: 1.5rem; border-radius: 8px; align-items: flex-start; flex-wrap: wrap;">
    <a href="https://www.bilibili.com/video/BV1qSR3Y6ENE/?spm_id_from=333.337.search-card.all.click&vd_source=7e350405d839f6d81e2fed75f97d50e6" target="_blank" style="flex: 1; min-width: 220px; max-width: 260px; position: relative; display: block;">
      <img src="/assets/talks/talk2_cover.png" style="width: 100%; border-radius: 6px; border: 1px solid var(--border-color); object-fit: cover;" alt="Talk 2 Cover">
      <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: rgba(11, 114, 133, 0.9); width: 45px; height: 45px; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 1.1rem; font-weight: bold; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);">▶</div>
    </a>
    <div style="flex: 2; min-width: 280px;">
      <span style="font-size: 0.8rem; color: #bc47ff; font-weight: bold; text-transform: uppercase; letter-spacing: 0.05em;">[Invited Institutional Talk]</span>
      <h3 style="margin: 0.4rem 0 0.6rem 0; color: var(--heading-color); line-height: 1.3;">Artificial Intelligence and Quantum Computing for Electronic Structures</h3>
      <p style="margin: 0 0 0.8rem 0; font-size: 0.9rem; opacity: 0.85; font-style: italic;">
        Presented at the <strong>School of Computer Science, Shanghai Jiao Tong University</strong>.
      </p>
      <p style="font-size: 0.88rem; line-height: 1.6; text-align: justify; opacity: 0.75; margin-bottom: 1rem;">
        <strong>Abstract:</strong> Driven by the AI4Science paradigm, this talk introduces foundational quantum chemistry concepts alongside our recent breakthroughs at the intersection of machine learning and electronic structures. Moving beyond atom-level predictions, we explore electron wavefunctions via two distinct paradigms: (1) a first-quantized Neural Network Variational Monte Carlo (NN-VMC) algorithm that utilizes Graph Neural Networks (GNNs) for ab initio calculations on unseen chemical structures, and (2) a second-quantized Hamming Weight Preserving (HWP) variational quantum algorithm. The latter achieves ground-state energy computation errors below $$10^{-10}\text{ Ha}$$ for electronic structures and Fermi-Hubbard models, delivering the first theoretically rigorous quantum circuit implementation for Full Configuration Interaction (FCI).
      </p>
      <a href="https://www.bilibili.com/video/BV1qSR3Y6ENE/?spm_id_from=333.337.search-card.all.click&vd_source=7e350405d839f6d81e2fed75f97d50e6" target="_blank" style="display: inline-block; font-size: 0.85rem; color: var(--link-color); border: 1px solid var(--link-color); padding: 0.25rem 0.75rem; border-radius: 4px; text-decoration: none; font-weight: 500;">📺 Watch on Bilibili</a>
    </div>
  </div>

  <!-- ================= TALK 3: Synthesis and Compilation (Bilibili) ================= -->
  <div style="display: flex; gap: 1.8rem; background: var(--card-bg); border: 1px solid var(--border-color); padding: 1.5rem; border-radius: 8px; align-items: flex-start; flex-wrap: wrap;">
    <a href="https://www.bilibili.com/video/BV1BPUmYxEqh/?spm_id_from=333.337.search-card.all.click&vd_source=7e350405d839f6d81e2fed75f97d50e6" target="_blank" style="flex: 1; min-width: 220px; max-width: 260px; position: relative; display: block;">
      <img src="/assets/talks/talk3_cover.png" style="width: 100%; border-radius: 6px; border: 1px solid var(--border-color); object-fit: cover;" alt="Talk 3 Cover">
      <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: rgba(11, 114, 133, 0.9); width: 45px; height: 45px; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 1.1rem; font-weight: bold; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);">▶</div>
    </a>
    <div style="flex: 2; min-width: 280px;">
      <span style="font-size: 0.8rem; color: var(--link-color); font-weight: bold; text-transform: uppercase; letter-spacing: 0.05em;">[Invited Community Seminar]</span>
      <h3 style="margin: 0.4rem 0 0.6rem 0; color: var(--heading-color); line-height: 1.3;">Quantum Circuit Synthesis and Compilation Optimization: Overview and Prospects</h3>
      <p style="margin: 0 0 0.8rem 0; font-size: 0.9rem; opacity: 0.85; font-style: italic;">
        Presented at <strong>MindSpore Quantum Community</strong>.
      </p>
      <p style="font-size: 0.88rem; line-height: 1.6; text-align: justify; opacity: 0.75; margin-bottom: 1rem;">
        <strong>Abstract:</strong> This talk reviews the critical milestones in quantum circuit logic design and compilation adaptation (e.g., qubit mapping and routing). Recent literature indicates that integrating Artificial Intelligence (AI) significantly scales up optimization precision and efficiency. Building upon this trend, we explore the feasibility of an all-in-one co-design paradigm that merges logical circuit synthesis with hardware-level compilation optimization. By capitalizing on the cognitive capabilities of machine learning, this framework diminishes manual design overhead, enhances execution fidelity, and accelerates the validation of quantum supremacy on physical hardware.
      </p>
      <a href="https://www.bilibili.com/video/BV1BPUmYxEqh/?spm_id_from=333.337.search-card.all.click&vd_source=7e350405d839f6d81e2fed75f97d50e6" target="_blank" style="display: inline-block; font-size: 0.85rem; color: var(--link-color); border: 1px solid var(--link-color); padding: 0.25rem 0.75rem; border-radius: 4px; text-decoration: none; font-weight: 500;">📺 Watch on Bilibili</a>
      <a href="https://arxiv.org/pdf/2407.00736?" target="_blank" style="display: inline-block; font-size: 0.85rem; color: var(--body-color); background: var(--card-bg); border: 1px solid var(--border-color); padding: 0.25rem 0.75rem; border-radius: 4px; text-decoration: none; margin-left: 0.5rem;">📄 Related Paper</a>
    </div>
  </div>

  <!-- ================= TALK 4: Preliminary Exploration of QML (SJTU - 2023) ================= -->
  <div style="display: flex; gap: 1.8rem; background: var(--card-bg); border: 1px solid var(--border-color); padding: 1.5rem; border-radius: 8px; align-items: flex-start; flex-wrap: wrap;">
  <a href="https://www.bilibili.com/video/BV18Q4y1s7Bt/?spm_id_from=333.337.search-card.all.click&vd_source=7e350405d839f6d81e2fed75f97d50e6" target="_blank" style="flex: 1; min-width: 220px; max-width: 260px; position: relative; display: block;">
    <img src="/assets/talks/talk4_cover.png" style="width: 100%; border-radius: 6px; border: 1px solid var(--border-color); object-fit: cover;" alt="Talk 4 Cover">
    <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: rgba(11, 114, 133, 0.9); width: 45px; height: 45px; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 1.1rem; font-weight: bold; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);">▶</div>
  </a>
  <div style="flex: 2; min-width: 280px;">
    <span style="font-size: 0.8rem; color: #bc47ff; font-weight: bold; text-transform: uppercase; letter-spacing: 0.05em;">[Invited Institutional Talk]</span>
    <h3 style="margin: 0.4rem 0 0.6rem 0; color: var(--heading-color); line-height: 1.3;">A Preliminary Exploration of Quantum Machine Learning</h3>
    <p style="margin: 0 0 0.8rem 0; font-size: 0.9rem; opacity: 0.85; font-style: italic;">
      Presented at the <strong>School of Computer Science, Shanghai Jiao Tong University</strong>, 2023.
    </p>
    <p style="font-size: 0.88rem; line-height: 1.6; text-align: justify; opacity: 0.75; margin-bottom: 1rem;">
      <strong>Abstract:</strong> With the steady evolution of NISQ-era quantum hardware, verifying the empirical advantages of Quantum Machine Learning (QML) has emerged as a frontline research frontier. This seminar provides an introductory overview of QML paradigms alongside our early developments tailored for quantum chemistry and combinatorial optimization problems. Furthermore, within the AI4Quantum domain, we discuss our proposed deformable Quantum Architecture Search (QAS) algorithm, which substantially curtails quantum circuit depth to enhance algorithmic execution fidelity on real-world noisy quantum processors.
    </p>
    <a href="https://www.bilibili.com/video/BV18Q4y1s7Bt/?spm_id_from=333.337.search-card.all.click&vd_source=7e350405d839f6d81e2fed75f97d50e6" target="_blank" style="display: inline-block; font-size: 0.85rem; color: var(--link-color); border: 1px solid var(--link-color); padding: 0.25rem 0.75rem; border-radius: 4px; text-decoration: none; font-weight: 500;">📺 Watch on Bilibili</a>
  </div>
</div>
