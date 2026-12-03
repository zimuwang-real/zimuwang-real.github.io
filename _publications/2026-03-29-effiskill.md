---
title: Automated Code Efficiency Optimization via Agent Skill Mining
collection: publications
category: conferences
permalink: /publication/effiskill/
excerpt: EffiSkill learns reusable optimization skills from slow and fast program pairs and applies them to rewrite unseen
  code.
date: '2026-03-29'
venue: Accepted to Findings of EACL 2027
link: https://arxiv.org/abs/2603.27850
external_only: false
display_order: 1
authors: <u>Zimu Wang</u><sup title="Equal contribution">*</sup>, Yuling Shi<sup title="Equal contribution">*</sup>, Mengfan
  Li, Zijun Liu, Jie M. Zhang, Chengcheng Wan, Xiaodong Gu
citation: <u>Zimu Wang</u><sup>*</sup>, Yuling Shi<sup>*</sup>, Mengfan Li, Zijun Liu, Jie M. Zhang, Chengcheng Wan, Xiaodong
  Gu. Accepted to Findings of EACL 2027. <sup>*</sup> Equal contribution.
show_year: false
paperurl: /publication/effiskill/arxiv-2603.27850.pdf
bibtexurl: /publication/effiskill/citation.bib
layout: archive
scholar:
  authors:
  - Wang, Zimu
  - Shi, Yuling
  - Li, Mengfan
  - Liu, Zijun
  - Zhang, Jie M.
  - Wan, Chengcheng
  - Gu, Xiaodong
  publication_date: 2026/03/29
  doi: 10.48550/arXiv.2603.27850
  journal: arXiv preprint arXiv:2603.27850
  publisher_url: https://arxiv.org/abs/2603.27850
  pdf_url: https://zimuwang-real.github.io/publication/effiskill/arxiv-2603.27850.pdf
  page_url: https://zimuwang-real.github.io/publication/effiskill/
  arxiv_id: '2603.27850'
  structured_data:
    '@context': https://schema.org
    '@type': ScholarlyArticle
    '@id': https://zimuwang-real.github.io/publication/effiskill/#article
    name: Automated Code Efficiency Optimization via Agent Skill Mining
    url: https://zimuwang-real.github.io/publication/effiskill/
    author:
    - '@type': Person
      name: Zimu Wang
    - '@type': Person
      name: Yuling Shi
    - '@type': Person
      name: Mengfan Li
    - '@type': Person
      name: Zijun Liu
    - '@type': Person
      name: Jie M. Zhang
    - '@type': Person
      name: Chengcheng Wan
    - '@type': Person
      name: Xiaodong Gu
    datePublished: '2026-03-29'
    abstract: 'Code efficiency is a fundamental aspect of software quality, yet how to use large language models (LLMs) to
      optimize correct programs remains challenging. Prior approaches rely on one-shot rewriting, retrieved exemplars or instructions,
      fine-tuning, or candidate search. In this paper, we present EffiSkill, a two-stage framework that models recurring slow-to-fast
      transformations as Operator Skills: persistent cards that record a transformation''s intent, applicability, procedure,
      expected effect, and risks. Stage I distills frozen, language-specific skill libraries from slow/fast program pairs.
      Stage II diagnoses a new program, retrieves relevant skills, composes alternative plans, and generates up to eight candidates.
      These steps finish without candidate-execution feedback; public tests then filter and rank candidates, and held-out
      private tests determine reported correctness and speedup. Across 623 EffiBench-X tasks per language, two backbones,
      and separate Python and C++ evaluations, EffiSkill achieves the highest observed OPT@1 and OPT@8 among the compared
      methods in all four settings. Its OPT@8 margins over the strongest baselines range from 4.98 to 12.52 percentage points.
      These results support broader successful optimization coverage for the complete skill-guided pipeline under a shared
      output budget.'
    sameAs:
    - https://arxiv.org/abs/2603.27850
    - https://doi.org/10.48550/arXiv.2603.27850
    identifier:
      '@type': PropertyValue
      propertyID: DOI
      value: 10.48550/arXiv.2603.27850
    encoding:
      '@type': MediaObject
      encodingFormat: application/pdf
      contentUrl: https://zimuwang-real.github.io/publication/effiskill/arxiv-2603.27850.pdf
    alternateName: 'EffiSkill: Agent Skill Based Automated Code Efficiency Optimization'
---

<u>Zimu Wang</u><sup title="Equal contribution">*</sup>, Yuling Shi<sup title="Equal contribution">*</sup>, Mengfan Li, Zijun Liu, Jie M. Zhang, Chengcheng Wan, Xiaodong Gu

<sup>*</sup> Equal contribution.

[Publisher record](https://arxiv.org/abs/2603.27850) · [PDF](/publication/effiskill/arxiv-2603.27850.pdf) · [DOI](https://doi.org/10.48550/arXiv.2603.27850) · [BibTeX](/publication/effiskill/citation.bib)

First published 2026-03-29. Accepted to Findings of EACL 2027.

Earlier arXiv title: *EffiSkill: Agent Skill Based Automated Code Efficiency Optimization*. Both titles identify arXiv:2603.27850.

## Abstract

Code efficiency is a fundamental aspect of software quality, yet how to use large language models (LLMs) to optimize correct programs remains challenging. Prior approaches rely on one-shot rewriting, retrieved exemplars or instructions, fine-tuning, or candidate search. In this paper, we present EffiSkill, a two-stage framework that models recurring slow-to-fast transformations as Operator Skills: persistent cards that record a transformation's intent, applicability, procedure, expected effect, and risks. Stage I distills frozen, language-specific skill libraries from slow/fast program pairs. Stage II diagnoses a new program, retrieves relevant skills, composes alternative plans, and generates up to eight candidates. These steps finish without candidate-execution feedback; public tests then filter and rank candidates, and held-out private tests determine reported correctness and speedup. Across 623 EffiBench-X tasks per language, two backbones, and separate Python and C++ evaluations, EffiSkill achieves the highest observed OPT@1 and OPT@8 among the compared methods in all four settings. Its OPT@8 margins over the strongest baselines range from 4.98 to 12.52 percentage points. These results support broader successful optimization coverage for the complete skill-guided pipeline under a shared output budget.

## Citation

{% raw %}
```bibtex
@article{wang2026automatedcodeefficiencyoptimization,
  title         = {{Automated Code Efficiency Optimization via Agent Skill Mining}},
  author        = {Wang, Zimu and Shi, Yuling and Li, Mengfan and Liu, Zijun and Zhang, Jie M. and Wan, Chengcheng and Gu, Xiaodong},
  year          = {2026},
  journal       = {arXiv preprint arXiv:2603.27850},
  doi           = {10.48550/arXiv.2603.27850},
  url           = {https://arxiv.org/abs/2603.27850},
  eprint        = {2603.27850},
  archivePrefix = {arXiv},
  note          = {Preprint; accepted to Findings of EACL 2027}
}
```
{% endraw %}

[Code and skills](https://github.com/zimuwang-real/EffiSkill).
