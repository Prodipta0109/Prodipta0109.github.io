---
layout: page
permalink: /research/fl-sl-security/
title: Security of Collaborative and Self-Adapting Learning Systems
description: Attack and defense transferability between federated and split learning, and backdoor attacks on self-adapting language models.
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
</style>

<div class="res-hero" markdown="1">
**Independent Research Group** · Co-led with [Ahmed Adnan](https://scholar.google.com/citations?user=bZzBXsYAAAAJ&hl=en) (Graduate Research Assistant, Pennsylvania State University) · *April 2026 – Present*
<div class="res-status-badge">SoK in Preparation</div>
</div>

<div class="res-section" markdown="1">
## Overview

An independent research group studying the security of learning systems that train collaboratively or update themselves during use. The group includes three undergraduate researchers whom I mentor, and currently runs two projects.
</div>

<div class="res-section" markdown="1">
## SoK: Attacks and Defenses across Federated and Split Learning

Federated learning and split learning both train models without centralizing raw data, but they distribute computation differently. Federated learning keeps the full model on every client, while split learning cuts the network and shares intermediate activations instead. Attacks and defenses have largely been developed within each paradigm separately, and it is not established which results carry across.

Our analysis of 57 attacks and 54 defenses from 162 papers suggests that direct reuse is rare, and that shared benchmarks can mislead because the same metric can measure different forms of leakage in each setting.

<div class="approach-grid" markdown="1">

<div class="approach-card" markdown="1">
<span class="step-num">1</span>

**Systematize the landscape**

Catalog attack patterns and defense mechanisms across both paradigms, identifying the threat model each was designed against.
</div>

<div class="approach-card" markdown="1">
<span class="step-num">2</span>

**Compare evaluation practices**

Examine whether shared datasets, models and metrics lead to the same security conclusions in both settings.
</div>

<div class="approach-card" markdown="1">
<span class="step-num">3</span>

**Establish transferability criteria**

Define when a mechanism transfers directly, when it needs reformulation, and when it fails.
</div>

</div>

[Read the draft](https://drive.google.com/file/d/1GJTwWHh8xqPLu7N_QHZUAr9mgzB9s3rU/view?usp=sharing)
</div>

<div class="res-section" markdown="1">
## Backdoor Attacks on Self-Adapting Language Models

Self-adapting language models retrain themselves on data they generate during use. We proposed a backdoor attack in which a hidden trigger makes these updates accelerate catastrophic forgetting, and we are designing the experiments and a defense against it.
</div>

<div class="res-section" markdown="1">
## Status

A **Systematization of Knowledge (SoK)** paper is in preparation. The self-adapting language model project is in the experiment design stage.
</div>

<div class="res-section" markdown="1">
## Tools

<div class="tools-pills" markdown="1">
<span class="tool-pill">Python</span>
<span class="tool-pill">PyTorch</span>
<span class="tool-pill">Hugging Face Transformers</span>
<span class="tool-pill">FedAvg</span>
<span class="tool-pill">FedProx</span>
<span class="tool-pill soft">Differential Privacy</span>
<span class="tool-pill soft">Secure Aggregation</span>
</div>
</div>

<a class="back-link" href="/research/">← Back to research</a>