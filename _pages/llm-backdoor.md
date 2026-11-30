---
layout: page
permalink: /research/llm-backdoor/
title: Backdoor Attacks in Large Language Model Reasoning
description: Investigating gradual backdoor attacks that corrupt the reasoning process of large language models.
nav: false
---

<style>
.res-hero {
  border-left: 4px solid #5BA8A0;
  padding: 10px 18px;
  margin-bottom: 28px;
}
.res-hero .affil {
  font-size: 0.95em;
  opacity: 0.8;
}
.res-status-badge {
  display: inline-block;
  background: rgba(212,166,42,0.16);
  color: #D4A62A;
  border: 1px solid rgba(212,166,42,0.4);
  border-radius: 999px;
  padding: 4px 14px;
  font-size: 0.8em;
  font-weight: 600;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  margin-top: 10px;
}
.res-section {
  margin: 32px 0;
}
.res-section h2 {
  font-size: 1.15em;
  letter-spacing: 0.02em;
  border-bottom: 1px solid rgba(128,128,128,0.2);
  padding-bottom: 8px;
  margin-bottom: 16px;
}
.approach-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 14px;
}
.approach-card {
  background: rgba(128,128,128,0.06);
  border-radius: 12px;
  padding: 16px 18px;
  border: 1px solid rgba(128,128,128,0.12);
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}
.approach-card .step-num {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: rgba(91,168,160,0.2);
  color: #5BA8A0;
  font-weight: 700;
  font-size: 0.85em;
  margin-bottom: 8px;
}
.approach-card p {
  margin: 0;
  font-size: 0.95em;
}
.tools-pills {
  line-height: 2.6;
}
.tool-pill {
  display: inline-block;
  background: rgba(91,168,160,0.14);
  border: 1px solid rgba(91,168,160,0.35);
  color: inherit;
  border-radius: 999px;
  padding: 5px 14px;
  font-size: 0.85em;
  margin: 4px 4px 4px 0;
}
.tool-pill.soft {
  background: rgba(212,166,42,0.14);
  border-color: rgba(212,166,42,0.35);
}
.back-link {
  display: inline-block;
  margin-top: 36px;
  font-size: 0.9em;
  opacity: 0.85;
}
.ongoing-divider {
  border: none;
  border-top: 1px dashed rgba(128,128,128,0.3);
  margin: 40px 0 8px;
}
.ongoing-card {
  background: rgba(212,166,42,0.08);
  border: 1px solid rgba(212,166,42,0.3);
  border-radius: 12px;
  padding: 20px 24px;
  position: relative;
}
.ongoing-card .target-tag {
  display: inline-block;
  background: rgba(212,166,42,0.18);
  color: #B8860B;
  border-radius: 8px;
  padding: 3px 10px;
  font-size: 0.8em;
  font-weight: 600;
  margin-top: 12px;
}
</style>

<div class="res-hero" markdown="1">
**Kennesaw State University, USA** · Supervisor: Dr. Honghui Xu · *July 2026 – Present*
</div>

<div class="res-section" markdown="1">
## Overview

Investigating whether a backdoor can corrupt a large language model's chain-of-thought reasoning gradually as more trigger phrases appear, rather than all at once. The work shows that correct final answers can hide flawed reasoning, which answer-only evaluation misses.
</div>

<div class="res-section" markdown="1">
## Approach

<div class="approach-grid" markdown="1">

<div class="approach-card" markdown="1">
<span class="step-num">1</span>

**Poisoned data**

Built poisoned training datasets in which responses degrade from correct reasoning to a wrong answer through intermediate stages.
</div>

<div class="approach-card" markdown="1">
<span class="step-num">2</span>

**Training & ablations**

Fine-tuned three model families and tested trigger variations, stage removal and unseen tasks.
</div>

<div class="approach-card" markdown="1">
<span class="step-num">3</span>

**Evaluation**

Scored reasoning and answers separately; each stage behaved as intended in 76–99% of outputs on average, with at least 91% clean accuracy. Reproduced Chain-of-Scrutiny as a defense baseline.
</div>

<div class="approach-card" markdown="1">
<span class="step-num">4</span>

**Writing & organization**

Helped organize the paper's structure and contributed to writing.
</div>

</div>
</div>

<div class="res-section" markdown="1">
## Status

Released as an arXiv preprint ([arXiv:2610.12644](https://arxiv.org/abs/2610.12644)). Currently evaluating whether the full stage sequence survives existing defenses.
</div>

<div class="res-section" markdown="1">
## Tools

<div class="tools-pills" markdown="1">
<span class="tool-pill">Python</span>
<span class="tool-pill">PyTorch</span>
<span class="tool-pill">Hugging Face Transformers</span>
</div>
</div>

<a class="back-link" href="/research/">← Back to research</a>