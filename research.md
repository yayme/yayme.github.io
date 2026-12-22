---
layout: page
title: Research
author: Adnan Sadik
meta_description: "Research - Adnan Sadik | Marked temporal point processes, deep learning for physiological time series, stochastic modeling of birth-death processes, and LLM evaluation"
keywords: "Adnan Sadik research, marked temporal point process, online event processing, applied AI, mathematical modeling, deep learning, KAIST, IBS, stochastic modeling"
---

<div class="rp">

<p class="rp-interests"><span class="rp-interests-label">Research interests</span> AI safety, agentic AI, mathematical biology, applied AI, statistical modeling</p>

<h2>Education</h2>

<div class="rp-entry">
  <div class="rp-head"><span class="rp-org">Korea Advanced Institute of Science and Technology (KAIST)</span><span class="rp-date">2023 – Dec 2027 (expected)</span></div>
  <div class="rp-meta">B.S. Mathematics and Computer Science, double major · South Korea</div>
  <p class="rp-text">Relevant coursework: probability theory, mathematical statistics, algorithms, machine learning, deep learning, reinforcement learning, statistical decision making, economics and dynamic programming.</p>
</div>

<h2>Publications</h2>

<div class="rp-entry">
  <div class="rp-head"><span class="rp-org">BLUCK: A Benchmark Dataset for Bengali Linguistic Understanding and Cultural Knowledge</span><span class="rp-date">AACL-IJCNLP 2025</span></div>
  <div class="rp-meta">Daeen Kabir, Minhajur Rahman Chowdhury Mahim, Sheikh Shafayat, <strong>Adnan Sadik</strong>, Arian Ahmed, Eunsu Kim, Alice Oh</div>
  <div class="rp-meta">AACL-IJCNLP 2025 Workshop · <a href="https://aclanthology.org/2025.banglalp-1.14/">ACL Anthology</a></div>
</div>

<div class="rp-entry">
  <div class="rp-head"><span class="rp-org">Generalizable digital screening for sleep disorders across diverse populations</span><span class="rp-date">under review</span></div>
  <div class="rp-meta">Olive R. Cawiding<sup>†</sup>, Su Jung Choi<sup>†</sup>, <strong>Adnan Sadik</strong>, Yun Min Song, Darren Mansfield, Garun S. Hamilton, Shantha Rajaratnam, Sinh Lu, Flora Le, Bei Bei, Eun Yeon Joo<sup>*</sup>, Jae Kyoung Kim<sup>*</sup></div>
  <div class="rp-meta">Under review, <em>npj Digital Medicine</em></div>
</div>

<p class="rp-footnote"><sup>†</sup> equal contribution · <sup>*</sup> corresponding author</p>

<h2>Research Experience</h2>

<div class="rp-entry">
  <div class="rp-head"><span class="rp-org">Institute for Basic Science</span><span class="rp-date">Dec 2024 – Dec 2025</span></div>
  <div class="rp-meta">Research Intern, <a href="https://www.ibs.re.kr/bimag/">Biomedical Mathematics Group</a> · Supervisor: <strong>Professor Jae Kyoung Kim</strong></div>
  <p class="rp-thread-title">Multimodal deep learning for sleep disease prediction</p>
  <p class="rp-text"><span class="rp-label">Problem.</span> Sleep disorder labels require clinical scoring and are scarce, while the recordings are long multimodal series. At that label budget the inductive bias must come from the architecture and unlabelled data rather than supervision.</p>
  <p class="rp-text"><span class="rp-label">Contribution.</span> Developed end to end CNN, LSTM and ResNet based models for multimodal time series classification from heart rate and oxygen saturation recordings, and supplied the missing bias through self supervised pre-training and hybrid architectures, improving AUROC from 0.60 to 0.80.</p>

  <p class="rp-thread-title">Stochastic modeling in cell dynamics</p>
  <p class="rp-text"><span class="rp-label">Problem.</span> Birth death models assume Markovian dynamics, but biological problems often have non Markovian delays. How do you infer a delay distribution that the trajectories do not reveal directly?</p>
  <p class="rp-text"><span class="rp-label">Contribution.</span> Inferred stochastic (non Markovian) delays in birth death processes from observed dynamics using likelihood based methods and physics informed neural networks.</p>
</div>

<div class="rp-entry">
  <div class="rp-head"><span class="rp-org"><a href="https://uilab.kr/">Users &amp; Information Lab</a>, KAIST</span><span class="rp-date">Aug 2024 – Dec 2024</span></div>
  <div class="rp-meta">Supervisor: <strong>Professor Alice Oh</strong></div>
  <p class="rp-text"><span class="rp-label">Problem.</span> LLM datasets are concentrated in high resource languages. Can an LLM answer cultural and linguistic questions in a low resource language under zero shot and few shot settings?</p>
  <p class="rp-text"><span class="rp-label">Contribution.</span> Helped build the dataset using a blind review process, ran benchmarking experiments across multiple proprietary and open-source LLMs, and studied cases where the models fail to understand language specific nuances.</p>
</div>

<h2>Industry Experience</h2>

<div class="rp-entry">
  <div class="rp-head"><span class="rp-org">Huawei, Hong Kong SAR</span><span class="rp-date">Jan 2026 – Mar 2026</span></div>
  <div class="rp-meta">Research and Development Intern, Systems Lab · Supervisor: <strong>Dr. Wang Peng</strong></div>
  <p class="rp-text"><span class="rp-label">Problem.</span> Serving stacks are tuned for uniform transformer architectures. Hybrid models interleave attention and state space (Mamba) layers with different memory profiles. How should KV cache management and the caching policy be modified for them?</p>
  <p class="rp-text"><span class="rp-label">Contribution.</span> Investigated prefix caching for hybrid Mamba&ndash;Transformer serving: vLLM paged KV allocation against SGLang's MambaRadixCache, where recurrent state updates in place and is reusable only at checkpoints. Evaluated Marconi style FLOP aware eviction, pricing a cache entry by recomputation saved per byte rather than by recency. Implemented and optimized inference throughput, latency and memory operations in C++ and CUDA, including sparse attention kernels, and owned benchmarking and profiling of the serving path.</p>
</div>

<div class="rp-entry">
  <div class="rp-head"><span class="rp-org">HayanMind, Seoul</span><span class="rp-date">Jun 2026 – present</span></div>
  <div class="rp-meta">Machine Learning Engineer Intern, R&amp;D Team · Supervisor: <strong>Dr. Mujin Cheon</strong></div>
  <p class="rp-text"><span class="rp-label">Problem.</span> Real world event processes can be modeled as marked temporal point processes. A deployed model in such a setting decays as the data distribution shifts, and the decay is confounded by model staleness and by the evaluation window being harder. Can we separate the two, and how do we get a retraining signal from that?</p>
  <p class="rp-text"><span class="rp-label">Contribution.</span> Built causal transformer models for event time processing, tying the event embedding to the next event head and adding a low rank residual over a frozen semantic basis to concentrate gradient on rare event types. Developed a measurement protocol separating model staleness from window difficulty, and proposed a retraining policy with canary deployment triggered on the separated staleness signal rather than on raw decay.</p>
</div>

<div class="rp-entry">
  <div class="rp-head"><span class="rp-org">Samsung Lifenology Lab — Causal Agentic System for Wellness</span><span class="rp-date">Apr 2026 – Sep 2026</span></div>
  <div class="rp-meta">Samsung Life Insurance, industry–academia collaboration programme with KAIST · Student entrepreneur, technical lead · Supervisor: <strong>Professor Hyunwoo J. Kim</strong></div>
  <p class="rp-text"><span class="rp-label">Problem.</span> Population evidence says what works on average and cannot size an effect for one person, while mining that person's own history is confounded: a stressful day causes both the extra coffee and the bad sleep. Can an agent run a genuine within-person experiment instead of coaching on correlations?</p>
  <p class="rp-text"><span class="rp-label">Contribution.</span> Led a three person team over six months in a funded industry&ndash;academia programme hosted by Samsung Life Insurance, owning the trial design and the agent architecture. Built an agentic loop that mines wearable history for a candidate relationship, designs a randomised N-of-1 trial with length set by a power analysis on that person's own residual variability, estimates the effect with an interval, and acts only on conclusive results. Designed a hybrid system of LLM agents over a deterministic computation and verification core, where an output guard discards any sentence whose numerals do not trace to a computed value, separating maker from checker by construction.</p>
  <p class="rp-text rp-links"><a href="https://lifenologylab.co.kr/project/project3_Connection_9.php">Project page</a> · <a href="{{ '/2026-11-11-loop-on-a-person/' | relative_url }}">Build notes</a></p>
</div>

</div>

<style>
/* Plain academic layout: no cards, borders around entries, or hover effects */
.rp {
  max-width: 740px;
  margin: 0 auto;
  color: #3A2C29;
  font-size: 0.98rem;
  line-height: 1.7;
}

.rp-interests { margin: 0 0 0.5rem; color: #4A3A33; }

.rp-interests-label {
  display: block;
  font-size: 0.72rem;
  letter-spacing: 0.13em;
  text-transform: uppercase;
  color: #8A7566;
  margin-bottom: 0.2rem;
}

.rp h2 {
  font-size: 0.76rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: #8A7566;
  margin: 2.6rem 0 1.1rem;
  padding-bottom: 0.35rem;
  border-bottom: 1px solid #E3D6BC;
}

.rp-entry { margin-bottom: 1.9rem; }
.rp-entry:last-child { margin-bottom: 0; }

.rp-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 1rem;
}

.rp-org { font-weight: 700; }

.rp-date {
  color: #8A7566;
  font-size: 0.86rem;
  white-space: nowrap;
}

.rp-meta {
  color: #6D5A4D;
  font-size: 0.9rem;
  margin-top: 0.1rem;
}

.rp-text { margin: 0.55rem 0 0; }

.rp-thread { font-style: italic; color: #5C4A3F; }

.rp-thread-title {
  font-style: italic;
  color: #5C4A3F;
  margin: 0.9rem 0 0.1rem;
}

.rp-label { font-weight: 700; color: #8A7566; }

.rp-links {
  font-size: 0.9rem;
}

.rp-footnote {
  margin: 0.4rem 0 0;
  font-size: 0.84rem;
  color: #8A7566;
}

.rp a { color: #C4470D; text-decoration: none; border-bottom: 1px solid rgba(196, 71, 13, 0.3); }
.rp a:hover { color: #D95F18; border-bottom-color: #D95F18; }

[data-theme="dark"] .rp { color: #F5E8C7; }
[data-theme="dark"] .rp h2,
[data-theme="dark"] .rp-date,
[data-theme="dark"] .rp-interests-label { color: #C4B59A; }
[data-theme="dark"] .rp h2 { border-bottom-color: #5A3825; }
[data-theme="dark"] .rp-meta { color: #D6C6A9; }
[data-theme="dark"] .rp-interests,
[data-theme="dark"] .rp-text { color: #F5E8C7; }
[data-theme="dark"] .rp-thread,
[data-theme="dark"] .rp-thread-title,
[data-theme="dark"] .rp-label,
[data-theme="dark"] .rp-footnote { color: #D6C6A9; }
[data-theme="dark"] .rp a { color: #FF8A4C; }

@media (max-width: 600px) {
  .rp-head { flex-direction: column; gap: 0; }
  .rp-date { font-size: 0.82rem; }
}
</style>
