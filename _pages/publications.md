---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

<h2 id="chemsyn">Manuscript under review</h2>

**Beyond Reference Matching: Structured-Feedback Training and Evaluation of LLMs for Chemical Procedure Generation**<br>
First author · Submitted to ICASSP 2027

In ChemSyn, I used structural constraints to construct preference pairs for Llama-3-8B. After supervised fine-tuning and direct preference optimization, I sampled multiple candidate procedures and filtered them against the constraints. I built an evaluation set of 400 expert-annotated pairs and combined rules with a language model judge to assess accuracy, plausibility and safety.

## Conference papers

### Where Are Next Facilities: Emergency Planning in Non-Euclidean Space Using Graph-Based Reinforcement Learning

**Xilong Zhao**, Wenxuan Guo, Yaohui Jin, Yanyan Xu · **IJCNN 2026**

We used graph reinforcement learning and attention to decide where to add emergency facilities on a network.

{% include base_path %}

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
